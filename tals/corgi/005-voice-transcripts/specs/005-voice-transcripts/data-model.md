# Data Model: Voice Transcript Recording

In-memory state of `corgi voice` plus one file format. Nothing is persisted besides transcript files and the existing `voice.json`.

## Segment (extended, `src/voice/segmenter.ts`)

| Field | Type | Meaning |
|---|---|---|
| `pcm` | Int16Array | Audio, as today |
| `started_at` | number (ms) | Start including pre-roll, as today |
| `duration` | number (s) | As today |
| `speech_start` | number (ms) | First loud frame of this segment (no pre-roll); for a segment cut at the cap, the first frame after the cut |
| `speech_end` | number (ms) | End of the last loud frame (no trailing quiet) |
| `capped` | boolean | Cut at the cap; the next segment continues the same speech |
| `cut_at` | number (ms) \| null | Where the cap cut it; equals the next segment's `speech_start` |
| `continues` | boolean | Starts at such a cut, carrying on the previous segment of the same utterance |

## Utterance (extended, `src/voice/session.ts`)

New fields:

| Field | Type | Meaning |
|---|---|---|
| `record` | `Recording \| null` | The recording this passage is written to, decided when its segment ended (recorder `running` at that moment); `null` otherwise |
| `untyped` | `"muted" \| "no_viewer" \| "backlog" \| null` | Why it is no longer typed; null while it may be. Set when speech that begins while muted or without a viewer starts (only a recording was listening), when a recorded passage ends muted or without a viewer, at a typing backlog, or by a later mute or viewer loss while it is being transcribed. The first cause stays. One table gives the history label (`muted`, `no viewer attached`, `backlog`) |
| `maybe_typed` | boolean | Sent to be typed but no answer came in time, so it may have been typed |
| `speech_start`, `speech_end`, `cut_at`, `continues` | number, boolean | Copied from the segment |

New status `recorded`: terminal; written to the file. `reason` says why it was not typed (`muted`, `no viewer attached`, `not connected` when the link is down at typing time, `backlog`, or a delivery failure reason). A recorded passage whose typing got no answer in time has `maybe_typed` set and the reason `no answer in time; may have been typed`; its history label drops "not typed". A passage written *and* typed ends `delivered` as today.

Validation: `record` non-null utterances are never failed for `backlog` before transcription (FR-015a).

## Recording (`src/voice/recorder.ts`)

| Field | Type | Meaning |
|---|---|---|
| `path` | string | Resolved absolute file path |
| `state` | `"running" \| "paused" \| "stopping" \| "closed"` | Lifecycle |
| `paused_at` | number (ms) | When it was last paused; passed to `turns.breakAt` on resume |
| `turns` | Turns | Contribution breaks and the contributions the reading view shows (written passages only) |
| `pending` | Set<Utterance> | Passages assigned to this recording, not yet written or given up |
| `drained` | (() => void)[] | Waiters woken when `pending` empties (a stop waiting for it) |
| `file` | TranscriptFile | Open descriptor and blank-line state |
| `stopped_at` | number (ms) | When the stop began, for the logged wait time |
| `done` | Promise \| null | Once stopping: settles with `{ path, late }` when the file is closed |
| `late` | number | Passages still pending when it closed (left out of the file) |

State transitions:

```text
(none) --r, Enter--> running --r--> paused --r--> running
running|paused --R or quit--> stopping --pending done or 10 s--> closed
stopping --second quit or signal--> closed (pending counted as late)
running|paused|stopping --write error--> closed (error shown)
```

A paused recording can still take a write error from a passage it claimed before the pause. A failed close on stop is reported in the history and does not keep the stop from settling.

The recorder holds at most one recording in `running`/`paused`; recordings in `stopping` may coexist with a new one (FR-004b).

## Contribution and Turns (`src/voice/turns.ts`)

| Field | Type | Meaning |
|---|---|---|
| `started_at` | number (ms) | `speech_start` of its first passage (FR-031) |
| `texts` | string[] | Passage texts in order, dash stripped |

`Turns` keeps `contributions`, `last_end` (`speech_end` of the last written passage), `last_cut` (where the cap cut the last written passage, or null) and `breaks`, a list of speech times. A new recording starts with one break at minus infinity; `breakAt(paused_at)` adds one on resume.

A written passage starts a new contribution when any holds:
- a pending break is due: its `speech_start` is at or after a break time; all breaks up to it are used up (FR-018). A passage spoken before the pause and written after the resume therefore does not take the resume break;
- `speech_start - last_end > pause_break` (FR-016), unless it `continues` a cut and starts exactly at `last_cut` (the same speech; a continuation of some other, unwritten cut is measured normally);
- its text starts with a speaker dash (FR-017).

## TranscriptFile (`src/voice/transcript.ts`)

| Field | Type | Meaning |
|---|---|---|
| `fd` | number | Open append descriptor; a new file is created with mode 0600, an existing one keeps its permissions (FR-025) |
| `lines` | boolean | Whether the file already has text (decides FR-010 blank lines) |
| `needs_newline` | boolean | Existing file lacks a final line break |
| `blank_tail` | boolean | Existing file already ends with a blank line |

Write rule for a passage `p` with `starts_contribution`:
1. If `needs_newline`: write `\n` first (once).
2. If `lines` and `starts_contribution` and not `blank_tail`: write `\n`.
3. Write `p.text + "\n"`; `fsync`; set `lines = true`, `blank_tail = false`.

The first written passage of every recording counts as starting a contribution, so an appended recording gets exactly one blank line (FR-010, FR-020).

## Tuning (`src/voice/tuning.ts`)

| Field | Type | Meaning |
|---|---|---|
| `dictation` | `{ threshold, silence }` | Values outside recordings |
| `recording` | `{ threshold: number \| null, silence, max_chunk, pause_break }` | `threshold` null follows the dictation threshold until adjusted during a recording (FR-029a) |
| `shared` | `{ burst, pre_roll, min_speech }` | Same in both modes |
| `active` | `"dictation" \| "recording"` | Which set is applied to the segmenter |
| `warn` | (text) => void | Where the in-window FR-026 notice goes (the recorder's history) |

Operations: `begin()` applies the recording set (resolving a null threshold to the current dictation one); `end()` re-applies the dictation set and the 30 s cap; `setThreshold(pct)` and `setSilence(s)` write to the active set and apply; a recording `silence` that reaches `pause_break` from below calls `warn` (FR-026); getters return the values in effect for the UI.

## VoiceSettings (extended, `src/voice/settings.ts`)

| Field | Type | Default | Validation |
|---|---|---|---|
| `transcripts` | string \| null | null (XDG default) | absolute or starting with `~/`; otherwise notice + default |
| `recording.threshold` | integer \| null | null | 0..100 |
| `recording.silence` | number | 1.0 | 0.5..10 |
| `recording.max_chunk` | number | 10 | 5..30 |
| `recording.pause_break` | number | 2.0 | 0.5..30 |

`recording` that is not an object yields one notice and defaults. A `pause_break` not greater than `recording.silence` yields a notice and keeps both (FR-026). `home(env)` is the one place `~/` is resolved; main.ts builds the single `resolveName` used by both the prompt preview and the start of a recording.
