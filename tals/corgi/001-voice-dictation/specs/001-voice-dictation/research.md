# Research: Voice Dictation

**Feature**: `001-voice-dictation` | **Date**: 2026-10-26 | **Spec**: [spec.md](spec.md)

Sources: the Corgi codebase (file references are relative to the repo root), the cc-deck voice relay (behavioral reference only; no code, file, binary or protocol is reused, per FR-032), and a local run of whisper.cpp `whisper-server` 1.9.5 from Homebrew.

## R1. Audio capture

- **Decision**: Capture through an `ffmpeg` subprocess that writes raw 16 kHz mono signed 16-bit PCM to stdout.
  - macOS: `ffmpeg -hide_banner -loglevel error -f avfoundation -i ":<device>" -f s16le -ac 1 -ar 16000 -`, where `<device>` is `default` or the index chosen in the picker.
  - Linux: `ffmpeg -hide_banner -loglevel error -f pulse -i <source> -f s16le -ac 1 -ar 16000 -`, where `<source>` is `default` or a PulseAudio source name (PipeWire serves this through pipewire-pulse).
  - Switching devices kills the capture process and starts a new one; the segmenter, server and link keep running (FR-026).
- **Device list**:
  - macOS: parse the stderr of `ffmpeg -f avfoundation -list_devices true -i ""` (the lines under "AVFoundation audio devices:"). Mark the default from `system_profiler SPAudioDataType -json` (`coreaudio_default_audio_input_device`), queried when the picker opens.
  - Linux: `pactl list short sources` (tab-separated, skip `.monitor` sources), default from `pactl get-default-source`.
- **Rationale**:
  - One tool on both platforms, one argument shape, one parser for the PCM stream.
  - The native layer stays untouched (AGENTS.md: keep the native boundary small).
  - Use `:default`, not `:0`: in cc-deck, avfoundation `:0` turned out to be the first device (a virtual Zoom device), not the system default.
- **Errors**:
  - A missing `ffmpeg` binary maps to `FileNotFound` (`src/subprocess.ts`).
  - Permission denial on macOS shows up as an ffmpeg exit with an authorization message on stderr. Voice mode classifies it and shows the fix: System Settings, Privacy and Security, Microphone, for the terminal app.
- **Alternatives considered**:
  - miniaudio through the native layer (what cc-deck used through cgo): a new C dependency, crosses the native boundary, needs Zig build changes. Rejected.
  - sox `rec`: cannot list devices.
  - `arecord`, `parecord`, `pw-record`: Linux only, so macOS would still need a second tool.

## R2. Level, threshold and segmentation

- **Decision** (matches cc-deck behavior):
  - Frames of 20 ms (320 samples). Level is the frame RMS of the samples divided by 32768.
  - Threshold scale: logarithmic over RMS 0.001 to 0.5.
    - `pct = (ln(rms) - ln 0.001) / ln 500 * 100`
    - `rms = exp(ln 0.001 + pct / 100 * ln 500)`
  - Default threshold is 44 (RMS about 0.015, about -36.5 dBFS). `+`/`-` and wheel notches move it by 2, clamped to 0..100 (FR-025).
  - A frame is speech when its RMS is at or above the threshold.
  - Pre-roll 0.3 s. The trailing hangover is trimmed to the post-roll (default 1 s; was a fixed 0.3 s until 2026-11-11, see R15).
  - The utterance ends after the silence window (default 2.5 s).
  - Cap at 30 s: the segment is emitted and capture continues straight into a new segment (US1.5).
  - Segments with less than 0.2 s of speech frames are dropped.
  - Meter refresh 20 Hz.
- **Rationale**: feature parity, and the defaults are proven in daily use. The log scale makes `+`/`-` steps feel even across quiet and loud rooms.
- **Alternatives considered**: a linear dBFS scale (fine, but changes the feel of the defaults), WebRTC VAD (a native dependency).

## R3. Transcription server

- **Decision**: voice mode spawns `whisper-server -m <model> --host 127.0.0.1 --port <port> [--vad --vad-model <silero>]`.
  - Default port 8234.
  - Wait for `GET /health` returning `{"status":"ok"}`: poll every 250 ms, give up after 60 s.
  - Transcribe with `POST /inference`, multipart with:
    - `file` (an in-memory 16 kHz mono WAV)
    - `temperature=0.0`, `beam_size=1`
    - `no_speech_thold=0.6`, `entropy_thold=2.4`, `logprob_thold=-1.0`
    - `response_format=json`
  - Read `.text` and trim it; the server returns a leading space and a trailing newline.
  - Client timeout 30 s.
  - Stop: SIGTERM, then SIGKILL after 3 s.
- **Port taken**: voice mode probes the port before spawning. If anything answers there, it refuses with "port 8234 is in use; set `port` in voice.json or pass `--port`" (edge case). Unlike cc-deck, it never adopts a server it did not start, because FR-003 and FR-027 require voice mode to own its server's lifetime.
- **Crash**: an unexpected exit of the server process marks the in-flight utterance failed, stops listening (reported as unavailable, R7), and tells the user to restart voice mode. No restart (clarification Q3).
- **Version**: the VAD flags need a whisper-server that knows `--vad`. Setup runs `whisper-server --help` and checks that `--vad` appears; otherwise it reports the server as too old, with the upgrade hint.
- **Install hints**:

  | Platform | Hint |
  | --- | --- |
  | macOS | `brew install whisper-cpp` |
  | Arch | `pacman -S whisper-cpp` |
  | Debian sid | `apt install whisper.cpp-tools` |
  | Other Linux | build whisper.cpp from source with CMake (`build/bin/whisper-server`) |

- **Verified locally**:
  - The flags and defaults: `--host` 127.0.0.1, `--port` 8080, `--inference-path` `/inference`.
  - `/health` returns `{"status":"ok"}`.
  - With VAD on, 2 s of silence returns `{"text":""}`.
  - Speech returns `{"text":" Send it.\n"}`.

## R4. Speech filter

- **Decision**: use whisper-server's built-in Silero VAD (`--vad --vad-model ggml-silero-v6.2.0.bin`). On by default; `speech_filter: false` turns it off.
  - When the model file is missing, voice mode starts without `--vad` and shows a reminder naming `corgi voice setup` (FR-029).
- **Rationale**: no ONNX runtime or second model loader in Corgi. The server skips non-speech audio before decoding, which satisfies FR-005 and SC-004.
- **Alternative**: running Silero in-process. Rejected because it needs a native inference runtime.

## R5. Models and cache

- **Decision**:
  - Cache directory: `${XDG_CACHE_HOME:-$HOME/.cache}/corgi/voice/`. This is a new convention for Corgi, because nothing in `src/` uses the cache directory yet; it gets documented in the `docs/reference.md` state table.
  - Catalog (name, file, size in bytes):

    | Name | File | Size |
    | --- | --- | --- |
    | `tiny.en` | `ggml-tiny.en.bin` | 77,704,715 |
    | `base.en` (default) | `ggml-base.en.bin` | 147,964,211 |
    | `small.en` | `ggml-small.en.bin` | 487,614,201 |
    | `medium` | `ggml-medium.bin` | 1,533,763,059 |
    | `large-v3-turbo` | `ggml-large-v3-turbo.bin` | 1,624,555,275 |
    | filter | `ggml-silero-v6.2.0.bin` | 885,098 |

  - Whisper models come from `https://huggingface.co/ggerganov/whisper.cpp/resolve/main/<file>`; the filter comes from `https://huggingface.co/ggml-org/whisper-vad/resolve/main/<file>`.
  - Each catalog entry pins the file's SHA-256, taken from the HF tree API `lfs.oid` when the catalog is written.
  - Download to `<file>.part`, verify size and SHA-256, then rename into place.
  - A file that is already present with the right size counts as installed (US2.2), with no network call.
- **Rationale**:
  - Pinned hashes make setup deterministic, testable offline, and safe against a swapped upstream file.
  - cc-deck queried the API at download time and skipped verification when the API failed; that is weaker.
- **Alternatives**:
  - Querying the HF API at runtime: adds a network dependency and an unverified fallback.
  - The state directory, which Corgi uses for its own data: models are re-downloadable caches, so `XDG_CACHE_HOME` is the honest home.

## R6. Text processing

- **Decision**: a pure pipeline in `src/voice/text.ts`, applied in this order:
  1. Remove escape sequences and control characters (FR-007). Collapse whitespace and trim.
  2. Drop the utterance when the whole result is a non-speech marker: wrapped in `[]`, `()` or `**`, or containing ♪/♫.
  3. Drop it when the whole result, normalized to lowercase without punctuation, is a known Whisper hallucination. The list is short and whole-utterance only: "thank you", "thanks for watching", "thank you for watching", "you", "bye", "subtitles by the amara org community". This addresses the brainstorm's anti-goal of phantom text.
  4. Remove standalone filler words (um, uh, hmm, ah, er) from the delivered text, plus the punctuation left behind by them (FR-006). This deliberately differs from cc-deck, which only stripped fillers for command matching.
  5. Drop the utterance if nothing remains.
  6. Command matching (FR-010): lowercase, strip trailing `.,!?;:`, compare the whole remainder with each action's trigger list.
- **Rationale**: pure functions are covered by unit tests (SC-008), and whole-utterance matching keeps the false-positive rate at 0% for words inside sentences (SC-005).
- **Alternatives**: substring matching for hallucinations; it would delete real text such as "thank you for the fix".

## R7. Runtime integration (daemon)

**Findings**:
- The daemon tracks per-viewer `active_seq` and `view_focus` (`src/peer.ts`, `src/viewer_protocol.ts`), but no request resolves "focused pane of the last-active viewer". `targetViewer(null)` returns the oldest viewer.
- `pane.send` writes raw text inside paste markers without sanitizing it (`src/session.ts`).
- `attention` runs in the viewer. The `action` request can queue it for a given viewer (`viewer_protocol.ts`).
- Old daemons answer unknown ops with `UnknownOperation`. Versioned runtime ops are listed in `hello.capabilities`.

**Decision**: add versioned runtime ops, so `hello.capabilities` advertises them. The runtime protocol stays at 3, following the precedent of `smart_links.configure` and `snapshot.smart_links` (commit e07c9cb).

Ops (detail in [contracts/daemon-protocol.md](contracts/daemon-protocol.md)):

| Op | Purpose |
| --- | --- |
| `voice.watch` | Long-lived stream; creates the presence and pushes mute changes. Refuses a second voice with `VoiceAttached` (FR-018). |
| `voice.set` | Mute and availability, plus the lease renewal. |
| `voice.type` | Type text into the target pane. |
| `voice.key` | `submit` sends Enter. |
| `voice.attend` | Queue `attention` for the target viewer. |
| `voice.toggle` | Sent by viewers for the shortcut and the indicator click. |

**Targeting**:
- The target viewer is the live viewer with the highest `active_seq`; the pane is its `view_focus`.
- Errors: `NoViewer`, `NoFocusedPane`, `VoicePane`. `VoicePane` applies when the voice client registered its own `CORGI_PANE` and that pane is focused.
- `active_seq` survives live reload; `input_at` does not.

**Typing**:
- Text goes through `viewerNative.encodePaste(text, bracketed)`, the same encoder the viewer uses for pastes; it turns control characters into spaces.
- The daemon calls the pane's typed-input hooks (`p.typed()`, `detection.observeInput`) as `pane.input` does, so dictation counts as user input.
- Enter goes through `viewerNative.encodeKey(handle, logicalKey("enter"))`, honoring each pane's keyboard protocol (commit 2ff6e18).

**Presence**:
- Ephemeral daemon state `{ muted, available, voice_id, pane, lease_until }`.
- The snapshot gains an optional `voice: { state: "listening" | "muted" }` field, absent when no voice is attached. `state` is `muted` when `muted || !available` (clarification Q5).
- Bumped with `runtime.refreshed()`, so no recovery save is triggered.
- Removed on watch-connection EOF, or when the lease (3 s, renewed by `voice.set` every 1 s) runs out. That keeps removal within 5 s (FR-022) even when a client hangs without closing its socket.

**Toggle while unavailable**: `voice.toggle` on an unavailable voice leaves it muted (FR-022).

**Live reload**: voice presence is not carried across `corgi reload`. The handoff closes voice connections, and voice mode reconnects through its 5 s retry. That keeps `src/fixtures/handoff.schema` unchanged.

**Rationale**: this is the smallest daemon surface that meets FR-009, FR-018, FR-020 and FR-022. Old viewers ignore the new snapshot field, and no new control kind or viewer action is pushed to viewers, so no "UnknownAction" notices appear after a reload.

**Alternatives**:
- Reusing `pane.send` and `action` from the CLI (the "sidecar" approach): no presence, no mute sync, wrong target viewer, no sanitization.
- A daemon-held mute only, with voice mode polling it: up to a full poll interval of lag. cc-deck's 5 s poll lost toggles.

## R8. Remote runtimes over SSH

**Findings**: no stdio bridge exists, and `ssh -t host corgi` runs both the daemon and the viewer on the remote host.

**Decision**: add a hidden `corgi __voice-bridge` command. Voice mode runs:

```sh
ssh -T -o ServerAliveInterval=2 -o ServerAliveCountMax=2 <host> \
  "sh -c 'exec \"\$(command -v corgi || echo \$HOME/.local/bin/corgi)\" __voice-bridge'"
```

- The `sh -c` wrapper works under any login shell, including fish. The fallback covers non-login PATHs, using the install location from `scripts/install.sh.in`.
- The first connection runs in the normal terminal, before the full-screen UI, so host-key and password prompts work. Reconnects add `-o BatchMode=yes`, so a prompt can never corrupt the UI.
- The bridge speaks JSON lines on stdio ([contracts/bridge-protocol.md](contracts/bridge-protocol.md)). On the remote host it runs the same `VoiceLink` code that local mode uses against the socket.
- Liveness: the local side pings every 1 s. The bridge exits after 3 s without a ping, which closes its daemon connections (presence goes away). The local side marks the link lost after 3 s without a pong, then reconnects every 5 s (FR-016).
- Only text, commands and state cross the link; audio never leaves the microphone machine (FR-015, US4.4).

**Version mismatch** (FR-017):
- An old remote binary exits with status 2 and `corgi: unknown command` before sending `ready`. That maps to "remote Corgi at <host> lacks voice support; install Corgi <version> or newer there".
- A new binary whose daemon has not been reloaded reports `daemon_lacks_voice` (from `hello.capabilities`), shown as "reload Corgi's daemon on <host>".
- Local mode makes the same capability check.

**Alternative**: OpenSSH Unix-socket forwarding (`-L local.sock:/tmp/corgi-UID/control.sock`).
- It needs the remote UID in the path and a stale-socket cleanup.
- It cannot report a version mismatch before the first request.
- One stalled forwarded connection can still block the daemon's per-client queue.
- Rejected.

## R9. Bounded delivery (FR-013, SC-007)

- **Decision**:
  - Deliveries run in a serial queue in voice mode, each with a 2 s deadline.
  - On timeout, the request is marked failed, and the connection carrying it is discarded and replaced: a new socket locally, or the bridge's per-request connection remotely. A stuck request therefore cannot block the next one behind the daemon's one-request-per-client rule (`src/peer.ts`).
  - Segmentation and transcription run independently of the delivery queue.
  - Utterances that finish while disconnected are marked failed, not queued (FR-016).
- **Rationale**: the daemon handles one request at a time per client, so isolating each delivery's connection is what keeps later ones unaffected.

## R10. Viewer: shortcut, indicator, action

- **Action**: `voice-mute` (void), titled "Mute / unmute voice". `mute` already means sounds (`src/action.ts`). The controller sends `voice.toggle`. With no voice attached, it shows the notice "Voice is not running" (US5.4).
- **Binding**: `prefix M` (Shift+m) in every preset.
  - Verified free in corgi/cmux (shared `corgiPrefix`), tmux and herdr.
  - It sits next to `prefix m` (sounds), and `bindings.test.ts` guards against collisions (FR-023).
  - Rejected: `prefix V`/`prefix y` (less memorable); a cmux Cmd key (it would be written into the user's Ghostty config).
- **Indicator**:
  - Placed in the sidebar title row, before `[ + ]`, with a new `Hit` tag `voice`, so row geometry does not change.
  - Listening: `♫` in `accent`, bold. Muted: `♪` in `faint` (changed from `● mic` / `○ mic` during the walkthrough). Glyph and label pair with the color, as `docs/ui_styleguide.md` requires.
  - Absent: nothing drawn. It is also absent while the sidebar is collapsed; the shortcut still works there.
  - A click runs `voice-mute`, so keyboard and mouse share one action.
  - Hand pointer in `render.ts`.
- **Help**: a row after "Mute / unmute" in `src/shortcut_help.ts`, a row in the `docs/reference.md` shortcut table, and a note in `docs/workspaces.md`.

## R11. Voice UI

- **Decision**: a standalone full-screen UI modeled on `inTerminal` in `src/signin.ts`:
  - alternate screen, raw mode, SGR mouse;
  - frames painted through the native `Differ` (`src/frame_diff.ts`), at 20 Hz (meter rate);
  - palette `Style` tokens only;
  - the scrollbar from `src/scroll_thumb.ts`;
  - terminal restore on SIGHUP and SIGTERM.
- The `keys()` decoder gains wheel events (SGR buttons 64 and 65). The wheel changes the threshold anywhere in the voice window (revised after the walkthrough; first only over the meter row).
- Keys:

  | Key | Action |
  | --- | --- |
  | `m` | mute |
  | `+`/`-` | threshold |
  | `d` | device picker |
  | `PgUp`/`PgDn` | history scroll |
  | `q` | quit |
  | Ctrl+C | quit |

- **Rationale**: this is the only existing standalone full-screen pattern in Corgi. pi-tui's TUI framework is unused here, so it is not introduced.

## R12. Settings

**Findings**: `viewer.json` is a fixed class (`src/preferences.ts`). A known field of the wrong type rejects the whole file, and writes keep only known fields, so older viewers would silently delete a `voice` key. `settings.json` belongs to a runtime and can be per environment.

**Decision**: a dedicated `${XDG_STATE_HOME:-$HOME/.local/state}/corgi/voice.json` on the machine where voice mode runs (clarification Q4).
- Validation is lenient per field: an invalid value falls back to its default and shows a notice. It never fails the whole file.
- Flags override fields for one run (FR-030).
- The remote bridge never reads settings.
- Live `+`/`-` changes are not written back (FR-025).

**Alternatives**: a `voice` key in `viewer.json` (the deletion and rejection risks above); `settings.json` (per runtime, so the wrong scope for a microphone).

## R13. Logging

- **Decision**: `--verbose` writes per-utterance diagnostics (capture, segment, transcription and delivery timings, outcome, server health and stderr tail) to `${XDG_STATE_HOME:-$HOME/.local/state}/corgi/voice.log`, through `src/log.ts` configured for the `voice` command. Nothing is written to the UI (FR-031).
- **Note**: AGENTS.md says only `serve` and `__handoff` log. Voice mode is a third logger, scoped to its own file and only active with `--verbose`; this needs a sentence in AGENTS.md.

## R14. Testing strategy (SC-008)

**Unit tests** (`bun test src`):
- text pipeline
- command matching and trigger overrides
- threshold math
- segmenter, on synthetic PCM
- WAV encoding
- settings validation and flag merge
- model catalog, paths and verification
- voice UI rendering and key/wheel decoding
- daemon presence, lease and targeting
- sidebar indicator drawing and hit-testing
- binding collisions

**Integration** (`bun integration.ts voice voice_bridge`):
- A fake voice client against a test `Runtime`:
  - typing into the last-active viewer's focused pane
  - submit
  - attend, including the nothing-to-jump case
  - refusal of a second voice
  - mute sync both ways within 1 s
  - presence removal on close and on lease expiry
  - capability detection
  - sanitization of escape sequences
- The bridge through a fake `ssh` (`CORGI_VOICE_SSH` points at a script that runs the remote command locally), covering ping loss, reconnect and an old remote binary.
- An end-to-end voice mode run under a `Pty`, using fake `ffmpeg` (streams a PCM fixture) and fake `whisper-server` (a Bun HTTP stub answering `/health` and `/inference` from a script). Covers delivery, a server crash and `q` cleanup.
- Fakes live under `tests/fixtures/voice/` and are put first on `PATH`.

**Manual**: real microphone and Whisper checks in [quickstart.md](quickstart.md) (SC-001 to SC-005).

## R15. Post-roll (added 2026-11-11, User Story 7)

- **Cause of lost endings**: `segmenter.ts` kept a fixed 0.3 s after the last burst. The tail counter equals the quiet counter, so the silence window decides only when the cut happens, never how much is kept. Under music the threshold sits high, soft final words never form a burst, and they fall outside the 0.3 s. The speech filter then pads only 30 ms (whisper-server default) around what Silero rates at probability 0.5 or more.
- **Decision: post-roll is a fourth timing.** `Timing` gains `post_roll` (seconds, default 1). "Whole pause" is `Infinity` inside voice mode, so every timing stays a number: menus sort it last, `Set` dedup and `indexOf` work unchanged, and `min(post_roll, tail)` keeps the whole pause without a special case. voice.json writes it as `"pause"`; the settings parser maps it to `Infinity`.
  - The cut keeps `min(post_roll_frames, tail)` frames after the last burst. Post-roll frames use `Math.round(s * 1000 / 20)` like pre-roll, not `frames()`, so 0 is allowed.
  - The cap path stays untrimmed (FR-034, edge case).
  - Each `Segment` carries what the cut did: `post_roll` (effective seconds, `min(post_roll, silence window)` at the moment the utterance ended), `kept` and `dropped` (seconds after the last loud stretch). The value travels with the segment, so a queued utterance keeps its own post-roll (edge case).
- **Decision: filter padding per request.** whisper-server parses `vad_speech_pad_ms` (and the other `vad_*` fields) from each multipart request into a request-local copy of its parameters (`examples/server/server.cpp`, verified on whisper.cpp 1.9.5 via Homebrew). `Server.transcribe(wav, { padMs })` appends `vad_speech_pad_ms = max(30, round(post_roll * 1000))`. With the filter off the field is harmless. Older builds ignore unknown fields, so they keep 30 ms (edge case). No restart and no setup check.
- **Decision: speech end from subtitles, only with `--verbose`** *(revised in code review, commit 53814d1a)*. `verbose_json` adds a language-detection pass (+30 ms on base.en, +420 ms on large-v3-turbo), and whisper.cpp 1.9.5 segfaults on it when a fresh server's first request with the filter on holds no speech. With `--verbose`, voice mode asks for `response_format=srt` and reads the last cue's end time as `speech_end`; the cue text joins to the same text `json` gives. Normal runs keep `json`. The log also shows the padding (`pad=`), because the last cue includes it.
- **Diagnostics**: the per-utterance log line gains `post_roll=1s kept=0.62s dropped=1.88s speech_end=2.41s`. Comparing `speech_end` with `duration` shows whether transcription stopped short of the audio voice mode kept (FR-031).
- **Alternatives considered**: a lower "still speaking" level for the cut (keeps the whole pause under music anyway, adds a hidden level), Silero on voice mode's side (new runtime dependency, belongs to the model follow-up), separate knobs for cut and padding (the user chose one), `null` or a large number for whole pause in voice.json (`"pause"` reads clearly and matches the UI).
- **Options line**: `ui.ts` drew a fixed three columns. The column loop runs to the longest line instead. Line one becomes silence, burst, post-roll, filter; filter stays last because its value can be long. Column x positions are 10, 28, 48, 67, so the filter value starts at cell 74: "on" and "off" fit 80 columns; "not installed" and "switching…" clip below 87 and 84 columns. That matches today's behavior, where narrow terminals already clip the options lines, and the notice line spells out a missing filter. The cost: the filter column now needs about 77 columns to show at all (about 58 before), and post-roll shows fully only from 80. On the line, whole pause reads `pause`; in its menu, `whole pause`.

## R16. Threshold gauge (added 2026-11-11, User Story 8)

- **Decision: a pure `gauge.ts` replays the recording through fresh segmenters.** The gauge keeps the 500 frames (10 s at 20 ms, counted in frames like the segmenter, so tests run faster than real time) and, for each whole threshold from 100 down to 0, pushes them through a new `Segmenter` with the session's current timings. "Starts an utterance" means a returned segment, or a segmenter still recording at the end with at least `min_speech` of speech (FR-037: music that never pauses keeps an utterance open, so counting returned segments alone would pick a far too low threshold). The scan stops at the first threshold from the top that starts one; the answer is one above it. Result: `clamp(answer + 2, floor, 100)` with `floor = min(44, old)`. If even 100 starts one, the outcome is `too_loud` and the threshold stays.
  - Cost: 101 replays of 500 frames, about 50,000 RMS computations over 320 samples; well under the 1 s SC-013 leaves after the 10 s of listening. Frame RMS can be computed once and fed through a level-based push if profiling asks for it; not planned.
  - `Segmenter` gains read access to its threshold and timings (for the replay) and a `counts` getter (recording with at least `min_speech` of speech), so the gauge needs no copy of the segmenting rules.
- **Decision: speech peaks for the warning (FR-040, user decision).** Each segment carries `peak`, its 90th-percentile frame level on the 0 to 100 scale over the frames up to the end of the last loud stretch (pre-roll in, post-roll tail out), computed when the segment is taken. The session keeps it on delivered utterances. The warning fires when more than half of the last delivered utterances (up to 10) have `peak` below the gauged threshold; with none, the outcome notes "no speech to compare". Using peaks instead of all loud frames keeps music in earlier utterances from triggering it.
- **Decision: the session owns the gauge, the UI animates it.** `VoiceSession.startGauge()` refuses with the microphone problem when the microphone is unavailable, aborts an utterance being recorded (no history row, as with mute), and from then on `frame()` collects frames instead of feeding the segmenter, keeping the loudest level. Mute changes do not stop it (FR-038). After 500 frames it computes the result, applies it through `segmenter.setThreshold`, appends a gauge row and logs one line; `cancelGauge()` and a microphone failure end it without a threshold change (failure leaves a row, cancel none). The UI reads `session.gauge` (progress, loudest, seconds left) and `session.gauges` (finished rows), and on a new result glides its displayed threshold from old to new.
- **Decision: gauge rows live beside the utterance history**, in `session.gauges`, and the UI merges both by time. Keeping `history: Utterance[]` unchanged leaves every count of recording, transcribing and pending utterances as it is.
- **Decision: the animation is a pure scene in `corgi_animation.ts`.** `gaugeScene(cells, progress, ms)` gives the corgi's column along the meter and its sniff frame (`frames.sniff`, 200 ms per frame like the sidebar's routine); `writeGauge(width, ms, seed)` draws a standalone row for `tools/anim.ts` from seeded, generated music levels, counting down and gliding the marker at the end. It keeps the module's browser and QML constraints (no BigInt literals, no `Intl`). In the voice UI the corgi walks on the pause row under the meter (unused while gauging), a high-water tick marks the loudest cell, the `T:` cell shows the seconds left, and the glide moves the marker one cell per frame of the UI's 50 ms paint with `T:` counting. At the minimum size (37 columns) the meter row and `T:` still fit, so countdown and result stay visible.
- **Keys** (FR-037, FR-038, FR-027): `t` starts it; while it runs only Esc, `q`, Ctrl+C (cancel), `?` and `m` act; with the help overlay open, Esc, `q` and `?` close the help first. The footer gains `t gauge` after `+ - threshold`, and shows `esc cancel` during a gauge.
- **Alternatives considered**: counting only returned segments (wrong for music without pauses, see above); a fixed statistic such as the 99th-percentile level plus a margin (drifts from the burst and min-speech rules); a `kind` field on `Utterance` for gauge rows (touches every utterance count); a wall-clock timer for the 10 s (frames keep tests deterministic and match the segmenter).
