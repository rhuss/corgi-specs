# Implementation Plan: Voice Dictation

**Branch**: `001-voice-dictation` | **Date**: 2026-10-26 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-voice-dictation/spec.md`

> **Changed during the walkthrough (2026-10-27).** Spoken command words (User Story 3) were removed: `src/voice/commands.ts`, the `commands` setting and the daemon ops `voice.key` and `voice.attend` are gone, and every utterance is typed. Mentions of them below are history. Also added: a short-peak hangover in the segmenter, a space between consecutive dictated utterances (daemon side), live silence and speech filter controls, vi keys for the history, a braille level meter, timestamped history rows, and a `♫`/`♪` sidebar indicator.

## Summary

`corgi voice` is a new standalone mode of the `corgi` binary. It runs on the machine with the microphone and handles the whole audio side:
- captures audio through an `ffmpeg` subprocess;
- segments speech by level against a log-scaled threshold;
- transcribes through a `whisper-server` it starts and stops, with whisper.cpp's built-in Silero VAD as the speech filter;
- cleans the text (sanitize, drop non-speech and hallucinations, strip fillers);
- matches whole-utterance command words.

It then talks to the runtime through six new versioned daemon ops:

| Op | Purpose |
| --- | --- |
| `voice.watch` | Presence stream and mute pushes |
| `voice.set` | State and lease |
| `voice.type` | Type text |
| `voice.key` | Submit |
| `voice.attend` | Jump to attention |
| `voice.toggle` | Mute toggle from viewers |

**Remote**: the same ops travel over a hidden `corgi __voice-bridge` that runs on the remote host through `ssh -T`, so only JSON lines cross SSH.

**Daemon**:
- Targets the focused pane of the viewer with the highest `active_seq`.
- Types through the viewer's paste encoder.
- Publishes an optional `snapshot.voice` field.

**Viewer**: a `voice-mute` action, bound to `prefix M` in every preset, and a clickable `♫` / `♪` indicator in the sidebar title row (changed from `● mic` / `○ mic` during the walkthrough).

Settings live in a dedicated `voice.json` on the voice machine. Models are cached in `${XDG_CACHE_HOME}/corgi/voice/` with pinned SHA-256 hashes.

Research and every decision: [research.md](research.md).

## Technical Context

**Language/Version**: TypeScript on Bun (repo-pinned). The native Zig layer is unchanged.

**Primary Dependencies**:
- No new package dependencies.
- External tools found at run time:
  - whisper.cpp `whisper-server`, with `--vad` support;
  - `ffmpeg` (avfoundation on macOS, pulse on Linux);
  - OpenSSH `ssh` (remote only);
  - `system_profiler` and `pactl` for the default-device mark in the picker.
- Existing internals reused:
  - `viewerNative.encodePaste`/`encodeKey`
  - `frame_diff.Differ`, `scroll_thumb`, `palette`
  - `subprocess.run`, `log.ts`

**Storage**:
- `voice.json` (state dir, read only).
- Model cache `${XDG_CACHE_HOME:-~/.cache}/corgi/voice/`.
- Optional `voice.log`.
- No checkpoint or handoff changes.

**Testing**:
- `bun test src` for unit tests beside the code.
- Integration suites `tests/voice.test.ts` and `tests/voice_bridge.test.ts`, on the `Runtime` harness with fake `ffmpeg`, `whisper-server` and `ssh` under `tests/fixtures/voice/`.
- Manual checks in [quickstart.md](quickstart.md).

**Target Platform**: macOS on Apple Silicon and Linux amd64, the platforms Corgi supports.

**Project Type**: CLI/TUI application with a daemon (single project, `src/`).

**Performance Goals**:

| Item | Target |
| --- | --- |
| Text in pane after the silence window (base.en, Apple Silicon, at most 10 s utterance) | ≤ 2 s (SC-002) |
| Added latency over SSH at < 100 ms RTT | < 0.5 s (SC-003) |
| Mute sync | ≤ 1 s (SC-006) |
| Indicator removal | ≤ 5 s (FR-022) |
| Meter refresh | 20 Hz |

**Constraints**:
- Every delivery is bounded at 2 s and isolated per connection (FR-013, SC-007).
- No audio over the link (FR-015).
- No cc-deck dependency (FR-032).
- A small native boundary (no native change).
- Palette tokens only.
- Every viewer command is an `action.Action`.
- Strings are parsed to unions at the boundary (AGENTS.md).

**Scale/Scope**: one voice session per runtime and one microphone per voice session. The history is kept in memory for the session.

## Global Constraints

Copied from [spec.md](spec.md). Every task inherits them.

| Constraint | Value | Source |
| --- | --- | --- |
| Platforms | macOS on Apple Silicon and Linux amd64 | Assumptions |
| Whisper models | `tiny.en`, `base.en` (default), `small.en`, `medium`, `large-v3-turbo` | FR-004 |
| Threshold scale | 0 to 100; steps of 2 per key press or wheel notch; clamped to 0 to 100 | FR-002, FR-025 |
| Silence window | configurable, default 2.5 seconds | FR-002 |
| Utterance cap | 30 seconds; deliver and keep listening | FR-002, US1.5 |
| Filler words | um, uh, hmm, ah, er | FR-006 |
| Default triggers | `submit`: "send"; `attend`: "next"; a configured list replaces that action's defaults | FR-011, FR-012 |
| Delivery bound | every delivery and command completes or is abandoned within 2 seconds | FR-013 |
| Reconnect | retry every 5 seconds; no queueing while disconnected | FR-016 |
| Mute sync | visible on the other side within 1 second | FR-020, SC-006 |
| Indicator removal | within 5 seconds after voice mode disconnects or stops responding | FR-022 |
| Voice sources | at most one voice connection per runtime | FR-018 |
| Audio | never crosses the connection to the runtime | FR-015 |
| Separation | no cc-deck file, binary, configuration, model cache or protocol | FR-032 |
| Utterance joining | one space before an utterance that directly follows another dictated one in the same pane, nothing otherwise (daemon-side, per pane) | Clarification Q1 (revised), FR-008 |
| Mute mid-utterance | discard, history shows "discarded (muted)" | Clarification Q2 |
| Server crash | never restart; mark failed, stop listening, tell the user | Clarification Q3 |
| Settings source | the machine where voice mode runs; remote settings ignored | Clarification Q4 |
| Cannot listen | indicator shows muted; unmute leaves it muted | Clarification Q5 |

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is the unfilled template, so it defines no project principles and there are no gates to evaluate. The project's binding conventions come from `AGENTS.md` and `HACKING.md` instead. They are checked here as the effective gate.

| Convention | Plan | Status |
| --- | --- | --- |
| Native boundary stays small | Capture through `ffmpeg` and VAD in whisper-server; no Zig change | Pass |
| Every viewer command is an `action.Action` | `voice-mute` covers key, click, help row and `corgi action` | Pass |
| Closed name sets are string unions, parsed once | `ModelName`, `VoiceKey`, `Utterance.status`, bridge `reason`, and errors through `errors.ts` | Pass |
| Wire changes follow HACKING.md | New versioned ops plus an optional snapshot field, no version bump, schema fixtures and pinned hash updated, `protocol-requests.json` samples | Pass |
| Saved formats unchanged or migrated | No checkpoint or handoff fields; voice connections are closed at handoff | Pass |
| UI colors from `palette.ts`; status paired with glyph or label | `accent` `♫`, `faint` `♪` | Pass |
| Logging only in `serve` and `__handoff` | Voice mode adds a third, opt-in logger (`--verbose`, own file) | **Justified deviation** (see Complexity Tracking); AGENTS.md gets one sentence |
| Tests beside code; integration through the `Runtime` harness | See Testing | Pass |
| Site stand-ins for sidebar imports | The indicator adds no Node or native import to `sidebar.ts` | Pass |

Post-design re-check: the Phase 1 artifacts keep every row above. No new violations.

## Project Structure

### Documentation (this feature)

```text
specs/001-voice-dictation/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── cli.md
│   ├── daemon-protocol.md
│   ├── bridge-protocol.md
│   ├── settings.md
│   └── viewer.md
├── checklists/requirements.md
└── tasks.md             # /speckit-tasks
```

### Source Code (repository root)

```text
src/voice/                       # new: voice mode (microphone side) + daemon presence
├── main.ts                      # `corgi voice` entry: settings, startup checks, wiring, exit cleanup
├── setup.ts                     # `corgi voice setup`: readiness report, downloads
├── settings.ts                  # voice.json read + lenient validation + flag merge
├── models.ts                    # catalog (pinned sha256/bytes), cache paths, download+verify
├── capture.ts                   # ffmpeg capture process, device listing per platform, error classification
├── level.ts                     # RMS, threshold <-> percent mapping
├── segmenter.ts                 # frame VAD: pre-roll, post-roll, silence window, 30 s cap, min speech
├── gauge.ts                     # threshold gauge: replay the recording, pick the threshold, warn
├── wav.ts                       # PCM -> WAV
├── whisper.ts                   # whisper-server lifecycle (port probe, health, crash) + /inference client
├── text.ts                      # sanitize, non-speech/hallucination drop, filler strip
├── commands.ts                  # CommandMap + whole-utterance matching
├── session.ts                   # orchestration: utterance pipeline, delivery queue (2 s), mute, reconnect
├── link.ts                      # VoiceLink interface; local socket implementation
├── bridge.ts                    # `__voice-bridge` (remote side) + SSH link (local side)
├── ui.ts                        # full-screen voice UI: header, meter, history, picker, keys/wheel
├── presence.ts                  # daemon side: presence, lease, targeting, op handlers
└── *.test.ts                    # unit tests beside each module

src/ (existing, edited)
├── main.ts                      # `voice` and `__voice-bridge` commands
├── protocol.ts                  # voice ops, snapshot.voice type
├── server.ts                    # route voice ops; watch stream; close voice clients at handoff
├── session.ts                   # snapshot.voice projection
├── mirror.ts                    # read snapshot.voice
├── attention.ts                 # new: pure attention-target selection shared by controller and presence
├── controller.ts                # voice-mute action → voice.toggle; attention() uses attention.ts
├── action.ts                    # voice-mute spec + title
├── bindings.ts                  # prefix M in corgiPrefix, tmux, herdr
├── sidebar.ts                   # indicator draw + Hit "voice"
├── render.ts                    # Ui.voice, hand pointer
├── shortcut_help.ts             # help row
├── signin.ts                    # keys(): wheel events (or move keys() to a shared module)
├── errors.ts                    # VoiceAttached, VoiceGone, NoVoice, NoViewer, NoFocusedPane, VoicePane
└── fixtures/protocol.schema, fixtures/protocol-requests.json, core_schema.test.ts (hash)

tests/
├── voice.test.ts                # fake voice client + end-to-end voice mode under Pty
├── voice_bridge.test.ts         # bridge over fake ssh
└── fixtures/voice/              # fake ffmpeg, fake whisper-server, fake ssh, PCM fixtures

assets/help.txt                  # corgi voice, corgi voice setup
docs/voice.md                    # new user guide (setup, local, remote, settings, troubleshooting)
docs/reference.md                # shortcut row, state table (voice.json, cache, log), command overview
docs/workspaces.md               # prefix m vs prefix M
AGENTS.md                        # logging note for `voice --verbose`
```

**Structure Decision**:
- Single project. The microphone-side code and the daemon presence live together in `src/voice/`, like `src/review/` and `src/inference/` group a concern.
- Daemon, viewer and protocol hooks are small edits to the existing modules that own those vocabularies (AGENTS.md: each vocabulary has one home).
- `keys()` from `signin.ts` moves to a shared `src/terminal_keys.ts` if both UIs need it. Otherwise it is extended in place.

## Implementation Phases (for /speckit-tasks)

1. **Foundation (pure, unit-tested)**: `level`, `segmenter`, `wav`, `text`, `commands`, `settings`, `models` (catalog with pinned hashes fetched once from the HF tree API).
2. **Daemon**:
   - `presence.ts`, the protocol ops and the snapshot field.
   - `attention.ts` extraction.
   - Closing voice clients at handoff.
   - Schema fixtures.
   - Integration suite with a fake voice client: P1 delivery and targeting, US3, US5 sync and lease, FR-018.
3. **Viewer**: the action, bindings, the sidebar indicator and hit, the help row, and their tests.
4. **Voice mode (local)**: `whisper.ts`, `capture.ts`, `link.ts`, `session.ts`, `ui.ts`, `main.ts`; an end-to-end Pty test with the fakes.
5. **Setup**: `setup.ts` (downloads, readiness, exit codes); unit tests with a local HTTP stub.
6. **Remote**: `bridge.ts` (both sides) and the bridge suite with fake ssh: version refusal, ping loss, reconnect, no queueing.
7. **Docs and polish**: help, reference, `voice.md`, AGENTS.md note, the manual quickstart pass.

**Review split** (advisory, from the plan review): the work spans the daemon, the viewer, the voice app and the bridge. They share interfaces, so it stays one plan, but upstream review is easier as stacked PRs:
1. daemon ops and the snapshot field, with a fake-client integration suite;
2. the viewer action, binding and indicator;
3. voice mode and setup;
4. the remote bridge.

Run `/speckit-spex-collab-phase-split` before implementation to settle the PR boundaries.

US1 and US2 (P1) are complete after phases 1, 2, 4 and 5. US3, US5 and US6 land with phases 2 to 4, and US4 with phase 6.

## Post-roll extension (2026-11-11, User Story 7)

Keeps quiet sentence endings that the fixed 0.3 s trim cut off (FR-002, FR-025, FR-030, FR-031, FR-034 to FR-036, SC-009 to SC-011). Design and alternatives: [research.md R15](research.md#r15-post-roll-added-2026-11-11-user-story-7); fields: [data-model.md](data-model.md#segment-cut-added-2026-11-11).

| Module | Change |
| --- | --- |
| `segmenter.ts` | `Timing.post_roll` (default 1, `Infinity` = whole pause) replaces `trail_frames`. The cut keeps `min(post_roll_frames, tail)`; `setTiming("post_roll", s)` converts without `frames()`'s one-frame floor. `Segment` gains `post_roll`, `kept`, `dropped`; capped segments report `dropped: 0`. |
| `settings.ts` | `post_roll`: number 0..10 or `"pause"` (→ `Infinity`), with the usual fallback notice. |
| `whisper.ts` | `transcribe(wav, { timeoutMs?, padMs?, segments? })` sends `vad_speech_pad_ms`; asks for `srt` subtitles only when `segments` (with `--verbose`), for the last cue's end time (verbose_json was dropped in code review: an extra language pass and a whisper-server crash); returns `{ text, speech_end? }`. |
| `session.ts` | The transcriber dependency takes the segment's pad (`max(30, round(post_roll * 1000))`) and returns `{ text, speech_end? }`. `Utterance` keeps `cut` and `speech_end`; `finish()` logs `post_roll= kept= dropped= speech_end=` (effective seconds, two decimals). |
| `main.ts` | Passes `post_roll` into the segmenter timing, and the pad and `segments: --verbose` through to `Server.transcribe`. |
| `ui.ts` | `post_roll` option ("post-roll") on line one before filter; the column loop covers every column instead of three; menu choices 0.3, 0.5, 0.75, 1, 1.5, 2 s and `Infinity`, labelled `whole pause` in the menu and `pause` on the line; a help overlay entry. |
| `docs/voice.md` | Options row, voice.json example and settings table gain `post_roll`; troubleshooting notes lengthening post-roll when endings are lost. |

**Tests (SC-011)**: segmenter tests replay generated frames (loud speech, a quiet tail under the threshold, then silence) for 0.3 s, 1 s, whole pause, post-roll above the silence window, post-roll 0, a short peak inside the tail, and the cap. Settings tests cover numbers, `"pause"` and invalid values. Whisper tests check the form fields and `speech_end` parsing against a stub. Session tests check the pad passed per segment, a queued utterance keeping its own post-roll, and the log line. UI tests snapshot the four-column line and the menu labels.

**Values**: default 1 s; menu 0.3, 0.5, 0.75, 1, 1.5, 2 s and whole pause; voice.json 0..10 or `"pause"`; filter padding `max(30 ms, post-roll)`; SC-010 bound 2.3 s.

**Compatibility**: voice.json gains an optional field; older files use the default. The default changes visible behavior from 0.3 s to 1 s of kept tail. No protocol, viewer, checkpoint or handoff change.

## Threshold gauge (2026-11-11, User Story 8)

Finds the threshold just above the background music in one step (FR-024, FR-027 amended; FR-037 to FR-042; SC-012 to SC-014). Design and alternatives: [research.md R16](research.md#r16-threshold-gauge-added-2026-11-11-user-story-8); fields: [data-model.md](data-model.md#gauge-added-2026-11-11-user-story-8).

| Module | Change |
| --- | --- |
| `src/voice/gauge.ts` (new) | Pure: `choose(frames, timing, old) → { threshold, outcome, loudest }` replays the recording through fresh segmenters for each threshold 100..0; `warn(peaks, threshold)` for FR-040. `gauge.test.ts` beside it. |
| `segmenter.ts` | Read access to threshold and timings; `counts` (recording with at least `min_speech`); `Segment.peak` (90th-percentile frame level). |
| `session.ts` | `startGauge()` / `cancelGauge()`, `gauge` state while running, `gauges: GaugeRow[]`; `frame()` collects instead of segmenting during a gauge; a microphone failure ends it with a row; delivered utterances keep `peak`; one `gauge:` log line. |
| `ui.ts` | `t` key and footer entry; key filter while gauging; help overlay closes first; footer `esc cancel`; the corgi on the pause row, the high-water tick, `T:` as countdown, the glide; gauge rows merged into the history. |
| `src/corgi_animation.ts`, `tools/anim.ts` | `gaugeScene` and `writeGauge` (browser and QML safe); a `gauge` clip. |
| `docs/voice.md` | Keys table (`t`), a "Gauge the threshold" paragraph, troubleshooting row. |

**Tests (SC-014)**: `gauge.test.ts` with generated audio (steady tone, music without pauses, quiet room, too loud, old threshold below 44, warning and no-speech cases); segmenter tests for `counts` and `peak`; session tests for start, cancel, microphone failure, dropping the utterance being recorded, mute during a gauge, rows and the log line; UI tests for keys, footer, help-overlay order, glide end value and the minimum size; an animation test for `gaugeScene` positions and frames.

**Values**: 10 s (500 frames); result = lowest no-utterance threshold + 2, clamped to `[min(44, old), 100]`; warning when more than half of the last up to 10 delivered utterances peak below it (90th percentile over the speech part); SC-013 bound 11 s, measured by `took_ms`.

**Compatibility**: no protocol, settings, checkpoint or handoff change; the gauge is session-only.

## Compatibility

- **Runtime protocol**: stays at version 3. It gains new versioned ops (advertised in `hello.capabilities`) and an optional `snapshot.voice` field.
  - Old viewers ignore the field.
  - New viewers treat its absence (old daemons) as "no voice".
  - New voice clients detect old daemons through capabilities.
- **Viewer protocol and saved formats**: unchanged. Voice presence is ephemeral and not part of checkpoints or handoffs.
- **Remote compatibility**: a remote Corgi without `__voice-bridge` is detected and reported (FR-017).

## Risks

| Risk | Mitigation |
| --- | --- |
| `ffmpeg` avfoundation output for device listing changes across versions | The parser tolerates extra lines; the picker falls back to "default only" with a notice |
| `system_profiler` is slow (about 1 s) | Called only when the picker opens, asynchronously; the list shows first and the default mark arrives after |
| Linux without PulseAudio or pipewire-pulse | Setup reports `ffmpeg -f pulse` failing with a hint; ALSA support is a follow-up |
| macOS microphone permission belongs to the terminal app | The UI message names the app (`TERM_PROGRAM`) and the settings path |
| whisper-server VAD flag availability on older distro packages (for example Fedora 1.7.x) | Setup checks `--help` for `--vad`; without it, voice mode can still run with `speech_filter: false`, and the reminder explains |
| Segment times cost time or stability (`verbose_json`: extra language pass, crash on a fresh server's speechless first request) | `srt` only with `--verbose`; normal runs keep `json` |
| A whisper-server build that ignores per-request `vad_*` fields | Voice mode's own cut still applies and the filter keeps 30 ms padding; `speech_end` in the log shows the effect |
| Daemon-wide request queue stalls | The 2 s bound with connection replacement keeps voice mode responsive; deliveries fail visibly |

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
| --- | --- | --- |
| A third process that logs (`corgi voice --verbose` → `voice.log`) | FR-031 requires per-utterance diagnostics outside the UI; the voice process runs on another machine than `server.log` in remote mode | Logging through the daemon would send diagnostics over SSH and lose them when the link is down; stderr is the full-screen UI |
| A hidden `__voice-bridge` command and a stdio protocol | FR-014 and FR-017 need remote reach through plain SSH, with a version check before dictation | OpenSSH socket forwarding cannot report a version mismatch up front, needs the remote UID path, and shares one daemon client queue across deliveries |
