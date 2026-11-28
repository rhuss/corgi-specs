# Research: Voice Transcript Recording

All technical context is known from the existing voice dictation code (`src/voice/`); there were no open NEEDS CLARIFICATION items. These are the design decisions the plan rests on.

## R1: Where recording hooks into the pipeline

- **Decision**: Keep the single pipeline (capture → `Segmenter` → `VoiceSession` → Whisper → delivery). A new `Recorder` is a second consumer of each transcribed passage inside `VoiceSession`, decided per utterance at the moment its segment ends (FR-004a).
- **Rationale**: Approach A from the brainstorm; one Whisper pass per passage; the dictation path is untouched when no recording exists (SC-007).
- **Alternatives**: a second segmenter (double transcription, rejected in brainstorm); a separate process (cannot share the microphone).

## R2: Lifting the mute and viewer gates

- **Decision**: `VoiceSession.frame()` keeps dropping audio while voice cannot listen (`!available`). The mute and no-viewer gates apply only when no recording is *running*; a paused recording behaves like no recording (FR-013). `applyMuted`/`applyViewer` stop calling `segmenter.abort()` while a recording runs; utterances in flight lose their delivery but keep their place in the transcript.
- **Rationale**: FR-012, FR-015 and the "mute toggled during a passage" edge case. Leaving the segmenter running is the only way a passage that straddles the mute can be written.
- **Alternatives**: a second gate path for recording-only audio (duplicates segmenting).

## R3: Separating typing from writing per utterance

- **Decision**: Each `Utterance` gets `record: boolean` (set when its segment ends: recorder state was `running`) and `type: boolean` (set at the same moment: not muted and a viewer is attached; cleared later by a mute, a lost viewer or link, or the backlog). A new terminal status `recorded` means "written, not typed", with `reason`. Utterances with `record` true are exempt from `max_backlog` for transcription; when the typing queue is full they are written and marked `recorded` with reason "backlog" (FR-015a).
- **Rationale**: Keeps the existing statuses and history rendering for dictation, adds one row kind (FR-014).
- **Alternatives**: a parallel list of passages in the recorder only (history and file would disagree on what was said).

## R4: Contribution boundaries from loud-audio times

- **Decision**: `Segment` gains `speech_start` (time of the first loud frame, excluding pre-roll) and `speech_end` (time of the last loud frame, excluding the trailing quiet). The gap for FR-016 is `speech_start(this) - speech_end(previous written passage)`. A passage cut at `max_chunk` continues its contribution (gap 0). A passage whose cleaned text starts with `-`, `–` or `—` followed by whitespace also starts a contribution (FR-017), and the dash is stripped from file and reading view only.
- **Rationale**: Pre-roll and the 0.3 s trail would otherwise distort gaps; frame-counted times stay correct when frames arrive faster than real time (the segmenter already counts frames).
- **Alternatives**: wall-clock arrival times of segments (include transcription latency).

## R5: Recording timing and the threshold

- **Decision**: A small `Tuning` object owns the values in effect: dictation `{threshold, silence}`, recording `{threshold | follow, silence, max_chunk}`, plus the shared `burst`, `pre_roll`, `min_speech`. Starting a recording snapshots the dictation values and applies the recording values to the segmenter; stopping restores the snapshot. UI threshold/silence changes go through `Tuning`, which writes to whichever set is active (FR-028, FR-029, FR-029a). The segmenter gains `setCap(seconds)` replacing the fixed 30 s `cap_frames`.
- **Rationale**: One place decides which set a change belongs to; the UI only displays `Tuning`'s values in effect.
- **Alternatives**: the UI tracking both sets itself (spreads the rule across UI and main).

## R6: Writing the file safely

- **Decision**: Synchronous `node:fs` calls on one open descriptor: `mkdirSync(..., { recursive: true, mode: 0o700 })`, `openSync(path, "a", 0o600)`, and for each passage `writeSync` then `fsyncSync` (FR-010a, FR-025). On open, the last bytes of an existing file are read to decide whether a newline and a blank line are needed (FR-010, FR-020). A write error stops the recording and is reported (FR-023).
- **Rationale**: Passages arrive at most a few per second; a sync write plus fsync costs well under a millisecond to a few milliseconds and keeps ordering trivial. Bun supports these `node:fs` calls.
- **Alternatives**: `Bun.file().writer()` (buffered; needs explicit flush and has no fsync); async `fs/promises` (ordering needs a queue anyway).

## R7: Name resolution and defaults

- **Decision**: Default name `transcript-YYYY-MM-DDTHH-MM-SS.txt` in local time. Resolution: trim; empty is refused; `~/` expands to `$HOME`; absolute paths are used as given; relative names join the transcript folder and are refused when the normalized result is outside it (FR-021). Folder precedence: `--transcripts` (relative to the start directory) → `voice.json` `transcripts` (absolute or `~/`) → `$XDG_DATA_HOME/corgi/transcripts` → `~/.local/share/corgi/transcripts` (FR-022, FR-038, FR-039).
- **Rationale**: Matches cc-deck naming (SC-005) and Corgi's XDG layout (`voice.json` already honours `XDG_STATE_HOME`).

## R8: Waiting on stop and quit

- **Decision**: The recorder keeps the set of utterances with `record` true that have not finished transcription. `stop()` marks the state stopped at once (indicator disappears), then awaits those utterances with a 10 s bound before closing the file; late ones are reported in the history (stop) or returned to `main.ts` to print after the terminal is restored (quit). A second `q`/`Ctrl+C` during the quit wait ends it immediately. A new recording may start during the wait; pending passages keep their file reference (FR-004b).
- **Rationale**: FR-004, FR-004b; mirrors the existing bounded-delivery pattern (`bounded()` in `link.ts`).

## R9: Reading view rendering

- **Decision**: A pure module renders contributions into screen lines (time, then wrapped text, gutter bar alternating `accent` and `warm` theme tokens), and the UI keeps a scroll offset from the bottom like the history. Following is `scroll === 0`; the count of blocks added while `scroll > 0` shows in the footer (FR-031..FR-035). Rendering is cached per contribution and width, so 500+ passages redraw within a frame (SC-008).
- **Rationale**: Same scroll model and keys as the history (FR-035); theme tokens keep light and dark readable (FR-032).

## R10: Logging

- **Decision**: Use the existing `voice` logger (only active with `--verbose`): `recording: started <path>`, `paused`, `resumed`, `stopped <path> waited_ms=N late=N`, `recording: write failed <error>`. No transcribed text (FR-039a).
