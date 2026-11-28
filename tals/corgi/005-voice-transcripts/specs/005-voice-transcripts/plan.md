# Implementation Plan: Voice Transcript Recording

**Branch**: `005-voice-transcripts` | **Date**: 2026-11-02 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/005-voice-transcripts/spec.md`

## Summary

Add transcript recording to `corgi voice`: `r`/`R` record, pause, resume and stop into a plain text file on the microphone machine; passages are written as they are transcribed, separated into contributions by pause or a leading speaker dash; recording keeps going while dictation is muted or no viewer is attached; `v` shows a reading view of the recording in the voice window. The single existing audio pipeline gains a second destination per passage (research R1), recording-specific timing applied through a new `Tuning` object (R5), and a synced append-only file writer (R6). No viewer, daemon, protocol or bridge change.

## Technical Context

**Language/Version**: TypeScript on Bun (as the rest of Corgi)

**Primary Dependencies**: none new; `node:fs`/`node:path`/`node:os` via Bun, existing `src/voice/*`, `src/palette.ts`, `src/terminal_keys.ts`, `src/frame_diff.ts`, `src/log.ts`

**Storage**: plain text transcript files on the microphone machine; `voice.json` gains `transcripts` and `recording`

**Testing**: `bun test src` (unit tests beside the code, `foo.test.ts`), `bun typecheck.ts` (types + formatting)

**Target Platform**: macOS Apple Silicon and Linux amd64, wherever `corgi voice` runs

**Project Type**: CLI/TUI feature inside an existing application

**Performance Goals**: passage on disk within 1 s of its text (SC-002); reading view redraw within one 50 ms frame at 500+ passages (SC-008)

**Constraints**: dictation without a recording unchanged (SC-007); no change outside voice mode and docs/help (FR-040), except the additive `End`/`Home` key kinds in `src/terminal_keys.ts`, which only sign-in and voice mode use; no cc-deck dependency (FR-041)

**Scale/Scope**: recordings of hours (thousands of passages); one active recording at a time

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is the unfilled template, so the gates come from the repository's `AGENTS.md`:

| Gate | Status |
|---|---|
| TypeScript style: snake/camel names as in `src/voice`, tests beside code | Planned: every new module has a `.test.ts` |
| `bun typecheck.ts` passes (includes Prettier formatting) | Planned as final task |
| UI uses palette tokens per `docs/ui_styleguide.md` | Planned: `hot` REC, `warm` paused, `accent`/`warm` gutters, keycaps in footer |
| Small native boundary, no new dependencies | Pass: none added |
| Docs updated for user-visible behavior (`docs/voice.md`, `docs/reference.md`, `assets/help.txt` + locales) | Planned |
| One logical change per commit, conventional scope (`voice`) | Planned |

Post-design re-check: pass; no violations, Complexity Tracking empty.

## Project Structure

### Documentation (this feature)

```text
specs/005-voice-transcripts/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── user-interface.md
└── tasks.md             # /speckit-tasks
```

### Source Code (repository root)

```text
src/voice/
├── segmenter.ts        # + speech_start/speech_end/capped on Segment, setCap()
├── segmenter.test.ts
├── settings.ts         # + transcripts, recording group, validation and notices
├── settings.test.ts
├── tuning.ts           # NEW: dictation vs recording values in effect, applied to the segmenter
├── tuning.test.ts      # NEW
├── transcript.ts       # NEW: folder/name resolution, default name, append-safe synced file writer
├── transcript.test.ts  # NEW
├── turns.ts            # NEW: speaker dash, contribution boundaries, Contribution list
├── turns.test.ts       # NEW
├── recorder.ts         # NEW: Recording lifecycle (start/pause/resume/stop with 10 s wait), writes, log lines
├── recorder.test.ts    # NEW
├── session.ts          # gates while recording, record/type per utterance, "recorded" status, backlog exemption
├── session.test.ts
├── reading.ts          # NEW: contributions → wrapped, gutter-styled lines; follow/new-below logic
├── reading.test.ts     # NEW
├── ui.ts               # filename prompt, REC/paused in Mode row, history rows, footer, reading view, quit wait
├── ui.test.ts
├── main.ts             # --transcripts flag, wiring Tuning/Recorder, quit wait, stderr note
└── main.test.ts
src/terminal_keys.ts     # + "end"/"home" key kinds for the reading view's End key (used only by sign-in and voice mode)
src/terminal_keys.test.ts
docs/voice.md           # recording, reading view, settings
docs/reference.md       # voice.json fields, transcript folder in the file table
assets/help.txt         # usage line gains [--transcripts DIR]
locales/*.json, src/i18n.generated.ts  # usage line updated, regenerated with `bun scripts/translations.ts`
```

**Structure Decision**: Everything stays in `src/voice/`. New logic goes into small single-purpose modules (`tuning`, `transcript`, `turns`, `recorder`, `reading`) so `session.ts` and `ui.ts` only gain wiring and rendering, keeping the stacked PR reviewable.

## Design

### Pipeline changes (session.ts)

- `frame()`: if `!available` return as today. If a recording is `running`, always segment; otherwise keep today's mute/viewer gate (FR-012, FR-013, FR-015).
- When a segment ends (`segmented`), decide `record = recorder.current if running` (a `Recording | null` reference per data-model.md, not a boolean as research R3 words it) and `type = !muted && viewer && connected` (FR-004a). If `!record` and `!type`, behave as today (drop). Backlog: if `record`, never fail for backlog; if typing queue is full, set `type = false` with reason "backlog" (FR-015a).
- `applyMuted(true)` / `applyViewer(lost)`: when a recording is running, do not `abort()` the segmenter; set `type = false` (with reason) on in-flight utterances that have `record`; utterances without `record` are discarded as today.
- After transcription and `text.clean()`: if `record`, hand `(utterance, cleaned text)` to the recorder (which strips a speaker dash, decides the contribution, writes and syncs). Then deliver if `type` and connected; else finish `recorded` with the reason. A delivery failure of a recorded passage ends `recorded` with the failure reason.
- The utterance in progress that is captured while muted-and-recording shows in the title note as today.

### Recorder (recorder.ts)

- `start(path)` → opens `TranscriptFile` (creating folders), sets `running`, calls `tuning.begin()`, logs, pushes a history notice. Errors are returned to the UI (FR-023).
- `pause()`/`resume()`: state only; `resume` sets `resumed` so the next written passage starts a contribution (FR-018). Tuning stays in recording mode while paused (FR-028).
- `stop()`: state `stopping`, `tuning.end()`, await pending passages ≤ 10 s, close file, report late count (FR-004). Returns `{ path, late }`.
- `write(u, text)`: uses `turns` to decide `starts_contribution`, writes the line, appends to `contributions`. A write error closes the recording, sets an error the UI shows, and leaves dictation running.
- Holds a reference per `Utterance` to its `Recording`, so passages of a stopping recording land in that file even after a new one starts (FR-004b).

### Tuning (tuning.ts)

As in data-model.md. The UI's `+`/`-`, wheel and `silence` menu call `tuning.setThreshold/setSilence`; the UI reads `tuning.threshold`/`tuning.timing` when drawing, replacing its own copies (FR-029). `begin()` also calls `segmenter.setCap(max_chunk)`; `end()` resets the cap to 30 s.

### UI (ui.ts, reading.ts)

- Filename prompt overlay drawn with the existing `box()`; resolution and "appends" text come from `transcript.resolve()` on every keystroke.
- Mode row gets ` ● REC` / ` ⏸ paused`.
- History: new row kinds per contract; recorder notices live in the recorder's own `notices` list and are merged into the history rows by time (no new utterance kind).
- Reading view replaces the history area: `reading.lines(contributions, width)` cached per contribution; scroll model mirrors the history's (`scroll` from the bottom; `G`/`End` reset; new blocks while scrolled increment a counter shown in the footer).
- Quit: if a recording exists, `q` sets a "Finishing transcript…" status and calls `recorder.stop()`; a second `q`/`Ctrl+C` resolves immediately; then `main.ts` prints the late-passages line to stderr after the terminal is restored.

### Settings and flags (settings.ts, main.ts)

Per contract: `transcripts`, `recording.{threshold,silence,max_chunk,pause_break}` with per-field notices; `--transcripts DIR` (resolved against `process.cwd()`); folder precedence per R7.

### Docs

`docs/voice.md`: a "Record a transcript" section (keys, file location and format, muted recording, pause), "Reading view", settings table rows, troubleshooting (cannot write, every passage a new block). `docs/reference.md`: `voice.json` description and transcript folder row. `assets/help.txt`: usage line. Run `bun scripts/translations.ts` after changing help text.

## Testing Strategy

- Pure modules (`transcript`, `turns`, `tuning`, `reading`, settings parsing) get table-style unit tests, using temporary folders for files.
- `session.test.ts` extends the existing fake link/transcriber/segmenter setup to cover FR-004a, FR-012..FR-015a, and that sessions without a recorder behave exactly as before (SC-007).
- `recorder.test.ts` uses a fake clock for the 10 s wait and covers FR-004b.
- `ui.test.ts` extends the existing frame-snapshot style tests: prompt, Mode row, footer, history rows, reading view follow and counter.
- Final: `bun test src` and `bun typecheck.ts`.

## Complexity Tracking

None.
