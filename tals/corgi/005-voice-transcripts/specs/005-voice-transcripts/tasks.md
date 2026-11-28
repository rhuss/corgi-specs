# Tasks: Voice Transcript Recording

**Input**: Design documents from `specs/005-voice-transcripts/` (plan.md, spec.md, research.md, data-model.md, contracts/user-interface.md, quickstart.md)

**Tests**: The repository keeps unit tests beside the code (`foo.ts` / `foo.test.ts`, run with `bun test src`), and the plan's Testing Strategy requires them, so each implementation task includes its tests in the matching `.test.ts` file.

**Conventions for every task**: follow `AGENTS.md` TypeScript style and the surrounding code in `src/voice/` (terse `//!` module comments, `/** */` doc comments, snake_case locals as used there); colors only through palette tokens (`docs/ui_styleguide.md`); never log transcribed text; run `bun test src/voice` after each task. Name clash to keep apart: the existing `Segmenter.recording`, `VoiceSession.recording` and the `"recording"` utterance status mean "speech is being captured right now"; transcript recording uses the new `Recorder`/`Recording` names and the `recorded` status. Do not rename the existing ones (SC-007).

## Interfaces (shared names; every task uses exactly these)

- `src/voice/segmenter.ts`: `Segment = { pcm: Int16Array; started_at: number; duration: number; speech_start: number; speech_end: number; capped: boolean }` (times in ms on the same `now()` clock as `started_at`); `Segmenter.setCap(seconds: number): void`.
- `src/voice/settings.ts`: `RecordingSettings = { threshold: number | null; silence: number; max_chunk: number; pause_break: number }`; `VoiceSettings` gains `transcripts: string | null` and `recording: RecordingSettings`; `transcriptsFolder(settings: VoiceSettings, env: NodeJS.ProcessEnv, cwd: string): string`.
- `src/voice/tuning.ts`: `new Tuning(target: Pick<Segmenter, "setThreshold" | "setTiming" | "setCap">, init: { dictation: { threshold: number; silence: number }; recording: RecordingSettings; shared: { burst: number; pre_roll: number; min_speech: number } })`; `begin(): void`, `end(): void`, `setThreshold(pct: number): void`, `setSilence(seconds: number): void`, `setTiming(name: keyof Timing, seconds: number): void` (`"silence"` routes to `setSilence`); getters `threshold: number`, `timing: Timing`, `pause_break: number`, `active: "dictation" | "recording"`.
- `src/voice/transcript.ts`: `defaultName(now: Date): string`; `resolve(name: string, folder: string, home: string): { path: string } | { error: string }`; `exists(path: string): boolean`; `class TranscriptFile { static open(path: string): TranscriptFile; write(text: string, starts_contribution: boolean): void; close(): void }`.
- `src/voice/turns.ts`: `speakerDash(text: string): { text: string; dash: boolean }`; `type Contribution = { started_at: number; texts: string[] }`; `class Turns { constructor(pause_break: number); contributions: Contribution[]; reset(): void; next(p: { text: string; speech_start: number; speech_end: number; capped: boolean; dash: boolean }): boolean }` (returns `starts_contribution`; `capped` is this passage's segment flag, remembered so the next passage skips the gap rule).
- `src/voice/recorder.ts`: `new Recorder({ tuning: Tuning; now: () => number; log?: (line: string) => void })`; `Recording = { path: string; state: "running" | "paused" | "stopping" | "closed"; turns: Turns; ... }` (contributions are `recording.turns.contributions`); `Recorder.current: Recording | null`; `start(path: string): { path: string } | { error: string }`; `pause(): void`; `resume(): void`; `stop(timeoutMs?: number): Promise<{ path: string; late: number }>`; `claim(u: Utterance): void`; `write(u: Utterance, text: string): void`; `release(u: Utterance): void`; `error: string | null`; `notices: { at: number; kind: "info" | "error"; text: string }[]`; `on(event: "change", fn: () => void): void`.
- `src/voice/session.ts`: `Utterance` gains `record: Recording | null`, `type: boolean`, `speech_start: number`, `speech_end: number`, `capped: boolean`; `UtteranceStatus` gains `"recorded"`; constructor deps gain `recorder?: Recorder`.
- `src/voice/ui.ts` `Options` gains optional (so existing test fixtures compile unchanged, SC-007) `recorder?: Recorder`, `tuning?: Tuning`, `folder?: string`, `home?: string`, `startRecording?: (name: string) => { path: string } | { error: string }`, `stopRecording?: () => void`; `VoiceUi` gains `finishing: boolean` (quit wait in progress).

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [X] T001 Confirm the baseline: run `bun test src/voice` and `bun typecheck.ts` in the worktree root and note any pre-existing failures in specs/005-voice-transcripts/tasks.md under "Notes" (no code change).

---

## Phase 2: Foundational (blocking prerequisites)

**Purpose**: pure building blocks every story uses. No user-visible change yet; dictation behavior stays identical (SC-007).

- [X] T002 [P] Extend `Segment` in src/voice/segmenter.ts with `speech_start` (ms of the first loud frame, excluding pre-roll; for a segment that follows a cap cut, the first frame after the cut), `speech_end` (ms at the end of the last loud frame, excluding the trailing quiet) and `capped: boolean` (cut at the cap); replace the fixed `cap_frames` with a settable cap via a new `setCap(seconds)` method (default 30 s, "may not exceed the 30-second transcription window"); compute times from frame counts so faster-than-real-time feeding stays correct. Add cases to src/voice/segmenter.test.ts for speech_start/speech_end with pre-roll and trail, capped continuation, and `setCap(10)`.
- [X] T003 [P] Add to src/voice/settings.ts: `transcripts: string | null` ("absolute or starting with `~/`; otherwise notice + default", notice text per contracts/user-interface.md) and `recording: { threshold: number | null; silence: number; max_chunk: number; pause_break: number }` with defaults `threshold null` (follows dictation), `silence 1.0` ("0.5..10"), `max_chunk 10` ("5..30"), `pause_break 2.0` ("0.5..30"), `threshold` "integer 0..100"; each field validated on its own with a notice naming `recording.<field>`; `recording` that is not an object gives one notice and defaults; when `pause_break <= silence` push the notice from the contract and keep both values. Add `transcripts` to `VoiceFlags`/`merge`. Add a `transcriptsFolder(settings, env, cwd)` helper implementing the precedence `--transcripts` (relative to cwd) → `voice.json` (expand `~/`) → `$XDG_DATA_HOME/corgi/transcripts` → `~/.local/share/corgi/transcripts`. Cover every rule in src/voice/settings.test.ts.
- [X] T004 [P] Create src/voice/tuning.ts with class `Tuning` per data-model.md: holds `dictation {threshold, silence}`, `recording {threshold: number | null, silence, max_chunk, pause_break}`, shared `{burst, pre_roll, min_speech}`, `active: "dictation" | "recording"`, and a `Segmenter`-like target (`setThreshold`, `setTiming`, `setCap`). `begin()` resolves a null recording threshold to the current dictation threshold (only until adjusted during a recording, FR-029a), applies recording threshold/silence/cap; `end()` re-applies dictation threshold/silence and cap 30; `setThreshold(pct)`/`setSilence(s)` write to the active set and apply; `setTiming(name, s)` for burst/pre_roll/min_speech applies to shared; getters `threshold`, `timing` (values in effect), `pause_break`. Tests in src/voice/tuning.test.ts with a fake target: begin/end round trip, adjust during recording sticks for the next recording, follow-dictation until adjusted, shared timings not restored.
- [X] T005 [P] Create src/voice/transcript.ts: `defaultName(now)` → `transcript-YYYY-MM-DDTHH-MM-SS.txt` in local time; `resolve(name, folder, home)` → `{ path } | { error }` (trim; empty → "name is empty"; `~/` → home; absolute as given; relative joins folder and is refused with "stays inside the transcript folder: remove .." when the normalized path leaves it; no extension added); `exists(path)`; class `TranscriptFile` with `static open(path)` (mkdir -p parents mode 0o700, open append mode 0o600, read the existing tail to set `lines`, `needs_newline`, `blank_tail`), `write(text, starts_contribution)` implementing the data-model write rule (newline fix once, one blank line before a contribution except at the start of a new file, reuse an existing trailing blank line, `writeSync` + `fsyncSync`), `close()`. Errors propagate as thrown errors with the OS message. Tests in src/voice/transcript.test.ts using a temp folder: new file layout, append to file without final newline, append to file ending in a blank line, mode 0600, `..` refusal (`../x.txt`) while `a/../b.txt` (stays inside) is accepted, `~/` and absolute names, sub-folder names create missing folders, `open` on a path that is a directory throws, default name format.
- [X] T006 [P] Create src/voice/turns.ts: `speakerDash(text)` → `{ text, dash }` where a leading hyphen, en dash or em dash followed by whitespace is removed and `dash` is true; text that is only a dash yields empty text (caller drops it); class `Turns` with `pause_break`, `reset()` (marks that the next passage starts a contribution; used on start and resume), and `next({ text, speech_start, speech_end, capped, dash })` → `starts_contribution` per FR-016..FR-018 (gap = speech_start - last speech_end > pause_break; never by gap when the previous passage was `capped`; dash always starts one), appending `text` to `contributions: Contribution[]` (a new `{ started_at: speech_start, texts: [text] }` when it starts one). One `Turns` instance belongs to one recording (see T007). Tests in src/voice/turns.test.ts covering every rule and mid-passage dashes staying text.
- [X] T007 Create src/voice/recorder.ts (depends on T004-T006): class `Recorder` with `current` (the `Recording` that is running or paused, or null), `start(path)` → `{ path } | { error }` (opens `TranscriptFile`; on an open error returns `{ error }` with the OS message and changes nothing; else creates the recording with its own `new Turns(tuning.pause_break)` (a stopping recording keeps its own Turns, FR-004b), `turns.reset()`, state `running`, `tuning.begin()`, log `recording: started <path>`, notice `recording started: PATH`, emit change), `pause()`/`resume()` (resume calls `turns.reset()`; tuning stays in recording mode while paused; log `recording: paused <path>` / `recording: resumed <path>` and push the `paused`/`resumed` notices, FR-039a), `stop(timeoutMs = 10_000)` → `Promise<{ path; late: number }>` (state `stopping` immediately, `tuning.end()`, await that recording's pending utterances up to the timeout, close the file, log `recording: stopped <path> waited_ms=N late=N`, notice `stopped: PATH`, plus an error notice `N passages did not finish in time` when late > 0, FR-004/FR-006), `claim(utterance)` (assigns the running recording to an utterance at segment end and tracks it as pending), `write(utterance, text)` (speakerDash → drop if empty, Turns.next, TranscriptFile.write, record in the recording's contributions, release pending), `release(utterance)` (pending done without text), and `error` (set when open/write fails: the recording closes, `tuning.end()`, log `recording: write failed <message>`, dictation continues). A stopping recording keeps receiving its own claimed utterances after a new one starts (FR-004b). Recorder events are exposed through `on("change")` and a `notices` list `{ at, kind: "info" | "error", text }` for the history. Tests in src/voice/recorder.test.ts with a fake clock and temp folder: lifecycle, 10 s bound with a late passage, stop resolves at once when every pending passage is released, open failure leaves no recording and tuning in dictation mode, write failure, FR-004b (a pending passage of the stopping recording lands in the old file and not the new one), pause/resume contribution start, log lines contain the path but never passage text.

**Checkpoint**: building blocks are tested; nothing is wired into voice mode yet.

---

## Phase 3: User Story 1 - Record speech to a transcript file (Priority: P1) 🎯 MVP

**Goal**: `r` → prompt → Enter starts a recording; every transcribed passage is appended and synced; `R` or quit closes the file.

**Independent Test**: start `corgi voice`, `r`, Enter, say three sentences with pauses, `R`; the file has three lines with blank lines at contribution breaks.

- [X] T008 [US1] Wire the recorder into src/voice/session.ts: add optional `recorder` dependency; add `record`, `type`, `speech_start`, `speech_end` fields to `Utterance` and the `recorded` status (terminal, "written to the file but not typed", with reason); in `segmented()` call `recorder.claim(u)` when a recording is running (FR-004a, decided when the segment ends) and copy `speech_start`, `speech_end` and `capped` from the segment; after `text.clean()`, call `recorder.write(u, cleaned)` when `u.record` is set, then deliver as today when typing is allowed. Call `recorder.release(u)` on every path where a claimed utterance ends without a write (cleaning returns null, transcription throws, `crashed()` fails it, the `u.status !== "transcribing"` early returns in `transcribe()`), so `stop()` never waits 10 s for a passage that cannot come. Add a `recorded` case to `describe()` in src/voice/ui.ts so its status switch stays exhaustive for `bun typecheck.ts` (final styling in T012). Without a recorder or recording, behavior must be byte-for-byte the same as before (existing tests unchanged). Extend src/voice/session.test.ts: recording + unmuted writes and types; passage whose speech started before `r` but ended after it is written; a claimed passage that cleans to nothing or fails transcription is released.
- [X] T009 [US1] Add the filename prompt and recording keys to src/voice/ui.ts per contracts/user-interface.md: `r` with no recording opens a prompt overlay (existing `box()` style) prefilled with `transcript.defaultName(now)`, first typed character replaces it, Backspace, Ctrl+U clears, Enter starts via an `opts.startRecording(name)` callback that returns `{ path } | { error }`, Esc cancels; the line under the field shows the resolved path, "appends to the existing file", or the refusal reason; `R` stops via `opts.stopRecording()`; Mode row shows ` ● REC` (bold `hot` token) while running; history shows recorder notices as `○` (quiet) rows and errors as `✗` (warm) rows interleaved by time; footer adds `r record` / `R stop` with the existing drop-from-the-right rule; `q` while the prompt is open cancels it. The prompt resolves names with `transcript.resolve(name, opts.folder, opts.home)`. When `opts.tuning` is given, read threshold and timing for drawing from it (values in effect) instead of the UI's own copies; keep the existing `threshold`, `timing`, `setThreshold` and `setTiming` options working (main.ts routes them to `Tuning`) so the existing ui.test.ts fixtures pass unchanged (SC-007). Extend src/voice/ui.test.ts with frame checks for the prompt, REC, footer and notice rows.
- [X] T010 [US1] Wire everything in src/voice/main.ts (and the quit-wait drawing in src/voice/ui.ts): parse `--transcripts DIR` (missing value → `Usage`), compute the folder with `settings.transcriptsFolder(...)`, build `Tuning` (from settings + flags) and `Recorder`, pass them to `VoiceSession` and `VoiceUi`; `startRecording(name)` resolves with `transcript.resolve` and calls `recorder.start`; quit flow (the UI's `q` and Ctrl+C both call `opts.quit()`): when a recording exists, the first call sets `view.finishing = true` (ui.ts draws "Finishing transcript…" in the status line while set), calls `recorder.stop()` and resolves `stopped` when it settles; a second call resolves `stopped` at once; after `ui.run` returns and the terminal is restored, print `corgi: N passages of PATH did not finish in time and are not in the transcript` to stderr when late > 0. Extend src/voice/main.test.ts for `--transcripts` parsing.

**Checkpoint**: MVP: recording to a file works end to end while unmuted.

---

## Phase 4: User Story 2 - Record while dictation is muted (Priority: P1)

**Goal**: muted (or no viewer) + running recording still captures, transcribes and writes; nothing is typed.

**Independent Test**: start a recording, mute, speak: the file grows, no pane receives text, the history shows `●` rows.

- [X] T011 [US2] In src/voice/session.ts lift the gates while a recording is running: `frame()` keeps returning early only for `!available`, and for `muted || !viewer` only when no recording is running (a paused recording behaves like none, FR-013); `segmented()` sets `u.type = !muted && viewer && link connected`; `applyMuted(true)` and `applyViewer(lost)` do not call `segmenter.abort()` while a recording runs and instead set `type = false` with reason (`muted`, `no viewer attached`) on in-flight utterances that have `record`, keep the utterance in progress (`current`, not yet claimed; it is claimed at segment end with `type = false`, per the "mute toggled during a passage" edge case), and discard only finished-segment utterances without `record` as today; `deliver()` skips typing when `!u.type` and finishes `recorded` with the reason; a failed delivery of a recorded passage finishes `recorded` with the failure reason; utterances with `record` are never failed for `backlog` (FR-015a) and instead lose `type` with reason "backlog" when the typing queue is full. Extend src/voice/session.test.ts: muted + recording writes but never calls `link.type`; muted + paused drops audio; viewer loss mid-passage; link down; backlog with recording still writes; dictation-only tests unchanged.
- [X] T012 [US2] In src/voice/ui.ts render the `recorded` status as `●` in the `muted` style with label `text · recorded, not typed (REASON)`; while muted and recording, keep `mode()` unchanged: the title note stays the grey muted note and the meter stays grey (capture activity is not shown in the title while muted; the REC indicator in the Mode row is the signal that speech is still being recorded); replace the "nothing is recorded until one is" status wording so it does not claim recording stops (e.g. "No Corgi window is attached; nothing is typed until one is"). Extend src/voice/ui.test.ts.

**Checkpoint**: recording a call while muted is safe.

---

## Phase 5: User Story 3 - Pause and resume a recording (Priority: P2)

**Goal**: `r` toggles pause/resume; paused passages show in the history but are not written.

**Independent Test**: record, pause, speak, resume, speak, stop: only unpaused speech is in the file.

- [X] T013 [US3] In src/voice/ui.ts and src/voice/main.ts: `r` while running calls `recorder.pause()`, while paused `recorder.resume()` (no prompt); Mode row shows ` ⏸ paused` in `warm` while paused; footer label for `r` reads `pause` / `resume`; `R` works from paused. In src/voice/session.ts ensure `claim()` only happens for `running` (paused passages get no `record`). Extend src/voice/ui.test.ts and src/voice/session.test.ts (paused passage typed but not written; first passage after resume starts a contribution).

---

## Phase 6: User Story 4 - Follow the conversation in the reading view (Priority: P2)

**Goal**: `v` shows the current recording as contribution blocks with alternating gutters, following new speech.

**Independent Test**: record an exchange, `v`, check blocks and colors, scroll up, speak, see the counter, `G` follows.

- [X] T014 [P] [US4] Create src/voice/reading.ts: `lines(contributions, width)` → screen lines, each block = `HH:MM:SS` start time (use `clock()` from ui.ts or move it to a shared spot) then its texts joined with spaces and wrapped to `width - 2`, with a gutter bar `▌` whose color alternates per block between the `accent` and `warm` tokens; cache rendered blocks by contribution index, text count and width so redraws at 500+ contributions stay within a frame (SC-008). Tests in src/voice/reading.test.ts: wrapping, alternation, cache invalidation when a block grows, and (SC-008, deterministic instead of timed) with 500 contributions a redraw after one passage is added to the last block re-renders only that block (the earlier blocks' cached line arrays are reused by identity).
- [X] T015 [US4] Add the reading view to src/voice/ui.ts: `v` opens it while a recording is running or paused (replacing the history area; header rows with level meter and `T:` unchanged); without a recording show "The reading view needs a recording: press r"; `v`/Esc close it; it closes when the recording stops; scroll keys exactly as the history (`j`/`k`, `↓`/`↑`, `Ctrl+D`/`Ctrl+U`, `Ctrl+F`/`Ctrl+B`, `PgDn`/`PgUp`, `g`, `G`, plus `End`); following when scroll is 0; while scrolled up count blocks added and show `N new below · G` in the footer; the footer gains `v read` (`v back` inside the view) after `R stop`, only while a recording exists (FR-007); `m`, `+`/`-`, wheel, `r`, `R`, `q` keep working; shows only written passages of the current recording (FR-036). `End` is not a key kind today: add `"end"` (and `"home"` for symmetry) to `Key` in src/terminal_keys.ts, parsing `\x1b[F`, `\x1bOF`, `\x1b[4~`, `\x1b[8~` (and `\x1b[H`, `\x1bOH`, `\x1b[1~`, `\x1b[7~` for home), with cases in src/terminal_keys.test.ts; this file serves only sign-in and voice mode, not the viewer (FR-040). Extend src/voice/ui.test.ts.

---

## Phase 7: User Story 5 - Choose where transcripts go and tune recording timing (Priority: P3)

**Goal**: folder from flag or `voice.json`, recording timing from `voice.json`, everything local even with `--ssh`.

**Independent Test**: set `transcripts` in `voice.json`, record, file lands there; `--transcripts` overrides; with `--ssh` nothing is written remotely.

- [X] T016 [US5] In src/voice/main.ts and src/voice/settings.ts make sure `recording` settings feed `Tuning` (including `max_chunk` → `setCap`) and `pause_break` feeds `Turns`, settings notices for the new fields appear in the UI notices like the existing ones, and nothing in src/voice/bridge.ts or src/voice/link.ts changes (FR-024, FR-040): add a test in src/voice/main.test.ts or src/voice/settings.test.ts asserting the folder is computed locally regardless of `--ssh`.
- [X] T017 [US5] Update the in-window help (`help_entries` in src/voice/ui.ts) with entries for recording (`r`, `R`, `v`), and say that `silence` and the threshold changed during a recording adjust the recording values, and that recordings cut passages at `max_chunk`.

---

## Phase 8: Polish & Cross-Cutting

- [X] T018 [P] Document the feature in docs/voice.md: a "Record a transcript" section (keys, prompt, file location and format with an example, appending, muted recording, pause/resume, quit wait), "Reading view" (keys, follow, colors), settings table rows for `transcripts` and the `recording` group with defaults and ranges, `--transcripts` flag, and troubleshooting rows ("cannot write the transcript", "every passage is its own block" → pause_break vs silence). No em dashes.
- [X] T019 [P] Update docs/reference.md: the "Dictate by voice" paragraph mentions recording with `r` and the reading view; the `voice.json` row of the file table mentions the `transcripts` setting and the `recording` group; a new file-table row explains that transcripts live in `$XDG_DATA_HOME/corgi/transcripts/` (default `~/.local/share/corgi/transcripts/`) on the machine running `corgi voice`.
- [X] T020 Update the usage line in assets/help.txt to `corgi voice [--ssh HOST] [--model NAME] [--device ID] [--threshold N] [--silence SECONDS] [--port PORT] [--no-filter] [--transcripts DIR] [--verbose]`, apply the same change to the voice usage line in each locales/*.json, then run `bun scripts/translations.ts` to regenerate src/i18n.generated.ts; if the script needs network or model access and fails, edit the generated entries consistently by hand and note it.
- [X] T021 Run `bun format.ts`, `bun typecheck.ts` and `bun test src`; fix all failures introduced by this feature.
- [X] T022 Walk through specs/005-voice-transcripts/quickstart.md "Automated checks" and confirm each listed unit scenario has a test; add any missing one.

---

## Dependencies & Execution Order

- Phase 1 → Phase 2 → stories.
- T002-T006 are independent of each other ([P]); T007 needs T004-T006.
- US1 (T008-T010) needs Phase 2. US2 (T011-T012) needs T008. US3 (T013) needs T009/T010. US4 (T014 can start after T006; T015 needs T009 and T010). US5 (T016-T017) needs T010.
- Polish after all stories; T018/T019 are parallel.

## Parallel Examples

- Phase 2: T002, T003, T004, T005, T006 in parallel (different files).
- US4: T014 in parallel with US2/US3 work.
- Polish: T018 and T019 together.

## Implementation Strategy

MVP is Phase 2 + US1 (record to a file, unmuted). US2 makes the main use case (calls while muted) safe and should ship in the same PR. US3 to US5 complete cc-deck parity. Each phase ends with `bun test src/voice` green.

## Notes

- T001 baseline (2026-11-02): `bun typecheck.ts` passes. `bun test src/voice`: 115 pass, 0 fail. `bun test src`: 2568 pass, 13 fail, all outside `src/voice` and unrelated to this feature (`src/pane/surface.test.ts` picks and plain links, `src/pane/terminal.test.ts`, `src/discovery.test.ts` "an install too old for Corgi...", and "the reported PR URL survives wrapping..."). The worktree had no native build, so `native/zig-out` (gitignored) is a symlink to the main checkout's build of the same `native/` commit; these 13 failures are pre-existing and are not counted as regressions.

- Implementation run (2026-11-02): T002-T022 done. `bun typecheck.ts` passes; `bun test src` has only the 13 pre-existing failures from T001.
- Deviations from the Interfaces section: `Recorder.stop()` returns `null` when nothing records (not a Promise of a result); `Recorder.write()` returns whether the passage was written; `Recorder` also has `stopping` and `finish()` (quit without waiting longer) and refuses to start on a file that a stopping recording still holds. `VoiceFlags.transcripts` is the flag as typed; `transcriptsFolder` resolves it against cwd.
- In the filename prompt, `q` is text (names may contain it); Ctrl+C cancels the prompt and quits, which covers the "quit while the prompt is open" edge case.
- The ui.test.ts `said()` fixture gained the new `Utterance` fields (no assertion changed) so it still typechecks.
- docs/reference.md states the transcript folder in a sentence under the state-directory table (beside the voice model cache), since transcripts do not live in the state directory.
- Checkpoint 1: 4 findings, 3 fixed (left: after a cap cut, `speech_start` is the cut frame as T002 defines it, even if quiet). Checkpoint 2: 6 findings, 5 fixed (left: the `stopped: PATH` notice appears when the file closes, up to 10 s after `R`; REC disappears at once).
