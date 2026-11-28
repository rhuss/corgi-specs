# Data Model: Voice Dictation

All entities are in memory, except `VoiceSettings` (`voice.json`) and the model files in the cache. Nothing here enters checkpoints or the handoff format.

## VoiceSettings (voice side, `voice.json`)

| Field | Type | Default | Validation |
| --- | --- | --- | --- |
| `threshold` | integer | 44 | 0..100 |
| `silence` | number (seconds) | 2.5 | 0.5..10 |
| `pre_roll` | number (seconds) | 0.3 | 0..2 |
| `post_roll` | number (seconds) or `"pause"` | 1 | 0..10, or `"pause"` (whole pause; `Infinity` in memory) |
| `min_speech` | number (seconds) | 0.2 | 0.02..2 |
| `burst` | number (seconds) | 0.1 | 0.02..1 |
| `model` | `ModelName` | `base.en` | in the catalog |
| `port` | integer | 8234 | 1024..65535 |
| `speech_filter` | boolean | true | |
| `device` | string or null | null (system default) | non-empty when present |

- **Fallback**: an invalid field falls back to its default and produces one notice. Unknown keys are ignored and kept on write.
- **Overrides**: flags override fields for one run (`EffectiveSettings` = settings + flags).
- **Live changes**: threshold, the five timings and speech filter changes in the UI change `EffectiveSettings` only (FR-025).

## ModelCatalog (static)

`ModelName = "tiny.en" | "base.en" | "small.en" | "medium" | "large-v3-turbo"`

Entry: `{ name, file, url, bytes, sha256 }`, plus a `filter` entry for `ggml-silero-v6.2.0.bin`. Values are in [research.md R5](research.md#r5-models-and-cache).

- **Installed**: `<cache>/<file>` exists with exactly `bytes`.
- **Download**: write `<file>.part`, verify size and SHA-256, rename, delete `.part` on failure.

## VoiceSession (voice side)

| Field | Type | Notes |
| --- | --- | --- |
| `target` | `{ kind: "local" } \| { kind: "ssh", host: string }` | Shown in the header |
| `device` | `{ id: string, label: string }` | Changes through the picker without a restart |
| `model` | `ModelName` | |
| `threshold` | integer 0..100 | Live value |
| `muted` | boolean | Authoritative copy synced with the daemon |
| `available` | boolean | False when the microphone fails or the server is down |
| `unavailable_reason` | `"mic_missing" \| "mic_denied" \| "mic_busy" \| "server_down" \| null` | Drives the UI message |
| `link` | `LinkState` | See the state machine below |
| `server` | `"starting" \| "ready" \| "crashed"` | `crashed` is terminal (Q3) |
| `filter` | `"on" \| "off" \| "missing"` | `missing` shows the setup reminder |
| `history` | `Utterance[]` | Newest last; scroll offset kept in the UI |
| `voice_id` | string or null | Issued by `voice.watch` |

### LinkState

```text
connecting --ok--> connected --EOF/ping timeout--> lost --5 s--> connecting
connecting --refused(VoiceAttached | old version | daemon_lacks_voice)--> refused (terminal, shown, no dictation)
any --q--> closed
```

- While `lost` or `connecting` after a loss, finished utterances become `failed("not connected")`.
- On reconnect, voice mode sends its current `muted` and `available` with `voice.set`.

### Listening state

```text
listening <--m / voice.toggle--> muted
listening|muted --mic or server failure--> unavailable (indicator shows muted; unmute is refused)
unavailable --mic recovers--> previous muted value   (server_down never recovers: Q3)
```

## Utterance (voice side)

| Field | Type | Notes |
| --- | --- | --- |
| `id` | integer | Monotonic per session |
| `captured_at` | time | Start of speech, including pre-roll |
| `duration` | seconds | Up to 30 |
| `status` | `"recording" \| "transcribing" \| "delivering" \| "delivered" \| "failed" \| "discarded" \| "dropped"` | UI groups `recording`, `transcribing` and `delivering` as "in progress" |
| `text` | string or null | After the text pipeline |
| `reason` | string or null | For example "no viewer attached", "focused pane is the voice pane", "timed out", "not connected", "server crashed" |
| `timings` | `{ transcribe_ms, deliver_ms }` | Verbose log only |

### Transitions

```text
recording -> transcribing -> delivering -> delivered | failed
recording | transcribing -> discarded            (mute took effect: Q2, FR-021)
transcribing -> dropped                          (empty, non-speech marker, hallucination, filler only; hidden by default)
transcribing -> failed                           (server error, timeout, crash)
```

- `dropped` rows are not shown. They are counted in the verbose log, so phantom suppression can be audited (SC-004).

## VoicePresence (daemon side, ephemeral)

| Field | Type | Notes |
| --- | --- | --- |
| `voice_id` | string | Random per `voice.watch` |
| `client` | client reference | The watch connection |
| `muted` | boolean | |
| `available` | boolean | |
| `pane` | pane ID or null | The voice process's own pane, when it runs inside this runtime |
| `lease_until` | monotonic time | `now + 3 s` on every `voice.set` |

- At most one per runtime (FR-018).
- Removed on watch EOF, on lease expiry, or at handoff.
- Snapshot projection: `voice?: { state: "listening" | "muted" }`. It is `muted` when `muted || !available` and absent when there is no presence.

## Target resolution (daemon, derived)

```text
viewer = live viewers, max active_seq          -> none: NoViewer
pane   = viewer.view_focus, still exists       -> none: NoFocusedPane
pane == presence.pane                          -> VoicePane
```

## Segment cut (added 2026-11-11)

A finished `Segment` carries what the post-roll cut did, for the filter padding and the verbose log:

| Field | Meaning |
| --- | --- |
| `post_roll` | Effective post-roll in seconds: the setting, capped at the silence window in effect when the utterance ended |
| `kept` | Seconds of audio kept after the last loud stretch |
| `dropped` | Seconds of audio dropped after it (0 for a capped utterance) |

`Utterance` gains the same three values plus `speech_end` (seconds, from the server's last segment, optional) for the log line. None of this is saved.

## Gauge (added 2026-11-11, User Story 8)

In memory only, on the session:

| Field | Meaning |
| --- | --- |
| `frames` | The recorded 20 ms frames, up to 500 (10 s) |
| `loudest` | The loudest frame level so far, 0 to 100 |
| `progress` | Frames recorded / 500, for the countdown and the corgi's position |

`GaugeRow` (in `session.gauges`, shown in the history by time): `at` (ms), `old` and `threshold` (0 to 100), `loudest`, `took_ms`, and `outcome`, a union: `"applied" | "applied_quiet_speech" | "no_speech_to_compare" | "too_loud" | "mic_failed"`. Cancelled gauges leave no row.

`Segment` gains `peak`: its 90th-percentile frame level, 0 to 100, over the frames up to the end of the last loud stretch (pre-roll in, post-roll tail out). `Utterance` keeps it for delivered utterances (FR-040).

Rules: result `= clamp(lowest no-utterance threshold + 2, min(44, old), 100)`; `too_loud` when threshold 100 still starts an utterance; the warning when more than half of the last delivered utterances (up to 10) have `peak` below the result.
