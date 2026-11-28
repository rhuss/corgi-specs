# Feature Specification: Voice Transcript Recording

**Feature Branch**: `005-voice-transcripts`

**Created**: 2026-11-02

**Status**: Draft

**Input**: User description: "Voice transcript recording and reading view for `corgi voice`, stacked on the voice dictation feature (PR #36, branch 001-voice-dictation). Port the rest of cc-deck's transcription feature: recording to a text file, the reading view, recording-specific timing, and separating contributions by pause. The transcript folder is a setting on the microphone machine, and the UI lives in the `corgi voice` window."

## Context

Voice mode (`corgi voice`, from the voice dictation feature) listens on the machine with the microphone, cuts speech into utterances, transcribes each one locally, and types the text into the focused Corgi pane. This feature adds a second destination for the same transcribed speech: a plain text transcript file on the microphone machine, plus a reading view that shows the recording as a conversation while it happens.

The behaviour follows the voice relay of cc-deck closely, with two deliberate differences: the transcript folder is configurable, and separating speakers by voice model (tinydiarize) is left out. Contributions are separated by pause only.

Terms used below:

- **Passage**: one stretch of speech that voice mode cut out and transcribed (an utterance in dictation terms).
- **Contribution**: one or more consecutive passages by the same speaker, as far as pauses can tell. The reading view shows one block per contribution, and the transcript file separates contributions with a blank line.
- **Recording session**: the time from starting a recording to stopping it, including any paused stretches. It writes to exactly one transcript file.

## Clarifications

### Session 2026-11-03

- Q: How is the file named and placed? → A: The New workspace dialog, reused: name `YYYY-MM-DD-.txt` with the caret before the extension (as cc-deck), plus its folder browser.
- Q: Should a recording mute dictation? → A: Yes, as cc-deck: mute on start, restore the earlier mute state on stop.

### Session 2026-11-02

- Q: Which passages belong to a recording when speech is still being captured or transcribed at the moment the user starts, pauses, resumes or stops it? → A: A passage belongs to whatever state was in effect when its speech ended; stop and quit wait for passages still being transcribed (bounded) before closing the file.
- Q: When the user changes the threshold or a timing option in the voice window during a recording, which values change, and what happens when the recording stops? → A: Changes during a recording adjust the recording values and keep applying to later recordings in the same session (revised 2026-11-04: except the threshold, which every recording starts from the standard value); stopping restores the dictation values, including any dictation changes made before the recording.
- Q: Which moment is shown as a contribution's start time in the reading view? → A: When the first loud audio of its first passage began, not counting pre-roll.
- Q: What should the `--verbose` diagnostic log record about recordings? → A: Start, pause, resume and stop with the file path, plus write errors and the waiting time on stop; never the transcribed text.
- Q: How long may stop and quit wait for passages still being transcribed? → A: Up to 10 seconds; passages not finished by then are left out of the file and the history says so.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Record speech to a transcript file (Priority: P1)

During a call or while thinking aloud, the user presses `r` in the voice window, accepts the suggested file name, and talks. Every passage is appended to a plain text file on the microphone machine as it is transcribed. When done, the user presses `R`, and the file is closed and ready for a notes workflow to read.

**Why this priority**: The transcript file is the outcome the user wants; everything else makes it easier to watch or tune. On its own it already replaces cc-deck's recording for meeting notes.

**Independent Test**: Start `corgi voice`, press `r`, accept the default name, say three sentences with pauses between them, press `R`, and read the file: it holds the sentences as lines, with a blank line before each passage that followed a long pause.

**Acceptance Scenarios**:

1. **Given** voice mode is listening and no recording runs, **When** the user presses `r`, **Then** a filename prompt appears with a suggested name of the form `transcript-<timestamp>.txt`.
2. **Given** the filename prompt is open, **When** the user presses Enter, **Then** recording starts into that file in the transcript folder and a red `REC` indicator appears.
3. **Given** the filename prompt is open, **When** the user presses Esc, **Then** the prompt closes and no recording starts and no file is created.
4. **Given** a recording runs, **When** a passage is transcribed, **Then** its text is appended to the file as one line right away (not only when the recording stops).
5. **Given** a recording runs, **When** the user presses `R`, **Then** the file is closed, the indicator disappears, and the history notes which file was written.
6. **Given** a recording runs, **When** the user quits voice mode, **Then** the file is closed cleanly with everything transcribed so far.

---

### User Story 2 - Record while dictation is muted (Priority: P1)

The user is on a call and does not want the conversation typed into an agent's prompt. They mute dictation and keep recording. The call lands in the transcript file; nothing reaches any Corgi pane. When they unmute, dictation types again, and the recording continues.

**Why this priority**: Recording a call is the main use case, and without this the user would have to choose between recording and keeping agent prompts clean. Typing a call into a prompt is an anti-goal.

**Independent Test**: Start a recording, mute (with `m` in voice mode or the mute shortcut in Corgi), speak, and check that the transcript file gains lines while the focused pane receives no text.

**Acceptance Scenarios**:

1. **Given** a recording runs and dictation is muted, **When** the user speaks, **Then** the passage is transcribed and written to the file, and no text is typed into any pane.
2. **Given** a recording runs and dictation is muted, **When** a passage is written, **Then** the history shows it with a mark that says "recorded, not typed".
3. **Given** no recording runs and dictation is muted, **When** the user speaks, **Then** the audio is dropped without transcription, exactly as before this feature.
4. **Given** a recording runs while unmuted, **When** a passage is transcribed, **Then** it is both written to the file and typed into the focused pane as dictation does today.
5. **Given** a recording runs and no Corgi viewer is attached (or the runtime is not reachable), **When** the user speaks, **Then** the passage is still written to the file, and the history says it was not typed and why.

---

### User Story 3 - Pause and resume a recording (Priority: P2)

Part way through a call the user wants a stretch left out of the transcript, for example a private aside. They press `r` to pause and `r` again to resume. The paused stretch never reaches the file, but it still shows in the history (and is still typed when dictation is unmuted).

**Why this priority**: Useful control over what is kept, but recording works without it.

**Independent Test**: Record, pause with `r`, speak, resume with `r`, speak, stop: the file holds only the speech from before the pause and after the resume.

**Acceptance Scenarios**:

1. **Given** a recording runs, **When** the user presses `r`, **Then** the recording pauses and the indicator changes from red `REC` to a pause symbol.
2. **Given** a recording is paused, **When** a passage is transcribed, **Then** it appears in the history but is not written to the file.
3. **Given** a recording is paused, **When** the user presses `r`, **Then** the recording resumes into the same file without a new filename prompt.
4. **Given** a recording is paused, **When** the user presses `R`, **Then** the recording stops and the file is closed.
5. **Given** a recording is paused and dictation is muted, **When** the user speaks, **Then** the audio is dropped without transcription, as when muted without a recording.

---

### User Story 4 - Follow the conversation in the reading view (Priority: P2)

While recording a call, the user presses `v` to switch the voice window to a reading view: the conversation as blocks, one per contribution, each with its start time and text. New speech appears at the bottom and the view follows it. The user can scroll back to reread something; following pauses until they jump back to the newest block.

**Why this priority**: Makes the recording visible and checkable while it happens, but the file is useful without it.

**Independent Test**: Record a short exchange with pauses between speakers, press `v`, and check that each contribution is its own block with a start time, that adjacent blocks have different gutter colors, and that scrolling up stops following until `G` is pressed.

**Acceptance Scenarios**:

1. **Given** a recording runs or is paused, **When** the user presses `v`, **Then** the reading view replaces the history and shows one block per contribution of the current recording, each with its start time followed by its text.
2. **Given** no recording runs, **When** the user presses `v`, **Then** nothing changes and the status line says the reading view needs a recording.
3. **Given** the reading view is open, **When** a new passage continues the current contribution, **Then** its text is added to the last block; **When** it starts a new contribution, **Then** a new block appears.
4. **Given** adjacent blocks, **Then** their gutter bars alternate between two theme colors, so neighbours are easy to tell apart.
5. **Given** the view is at the bottom, **When** new speech arrives, **Then** the view scrolls to show it.
6. **Given** the user scrolled up, **When** new blocks arrive, **Then** the view stays where it is and the footer counts the new blocks below; **When** the user presses `G` or `End`, **Then** the view jumps to the newest block and follows again.
7. **Given** the reading view is open, **When** the user presses `v` or Esc, **Then** the normal voice window returns.
8. **Given** the reading view is open, **Then** the level meter and the threshold (`T:`) stay visible, and `+`/`-` and the mouse wheel still change the threshold.
9. **Given** the reading view is open, **Then** `j`/`k`, `↓`/`↑`, `Ctrl+D`/`Ctrl+U`, `Ctrl+F`/`Ctrl+B`, `PgDn`/`PgUp`, `g`/`G` and `End` scroll it the way they scroll the history.
10. **Given** the recording stops while the reading view is open, **Then** the view closes and the normal voice window returns.

---

### User Story 5 - Choose where transcripts go and tune recording timing (Priority: P3)

The user keeps meeting transcripts in a folder their notes workflow reads. They set that folder once in `voice.json` (or pass `--transcripts DIR` for one run). For quiet remote voices or noisy rooms they adjust recording-specific sensitivity and timing in the same file.

**Why this priority**: Defaults work without configuration; this makes the feature fit an existing workflow.

**Independent Test**: Set `transcripts` in `voice.json` to a temporary folder, record, and check the file lands there; then pass `--transcripts` with another folder and check it wins for that run.

**Acceptance Scenarios**:

1. **Given** no `transcripts` setting and no flag, **When** a recording starts with a relative name, **Then** the file is created in `$XDG_DATA_HOME/corgi/transcripts/`, or `~/.local/share/corgi/transcripts/` when `XDG_DATA_HOME` is unset.
2. **Given** `transcripts` is set in `voice.json`, **When** a recording starts with a relative name, **Then** the file is created in that folder.
3. **Given** `--transcripts DIR` is passed, **Then** it overrides the `voice.json` value for that run.
4. **Given** the user types an absolute path at the filename prompt, **Then** that path is used as is, regardless of the transcript folder.
5. **Given** a `recording` group in `voice.json` with `threshold`, `silence`, `max_chunk` and `pause_break`, **When** a recording runs, **Then** those values are used; **When** a field is invalid, **Then** voice mode shows a notice naming it and uses its default.
6. **Given** voice mode runs with `--ssh host`, **When** the user records, **Then** the transcript is written on the local machine (the one with the microphone), and nothing is written on the remote host.

---

### Edge Cases

- **File already exists**: when the chosen name already exists, the recording appends to it after a blank line, so an earlier transcript is never overwritten; the prompt says it will append before the user confirms.
- **Folder missing**: the transcript folder (and any missing parent folders of a relative name) is created on the first recording.
- **Cannot write**: when the folder or file cannot be created or written (permissions, full disk, invalid path), recording does not start (or stops), the error is shown in the history and the status line, and dictation keeps working.
- **Write fails mid-recording**: the recording stops, everything written so far stays in the file, the error is shown, and the `REC` indicator disappears.
- **Typed names**: names may not be empty; leading and trailing whitespace is trimmed; a relative name may contain sub-folders but may not climb out of the transcript folder with `..`; a leading `~/` means the home folder.
- **Name without extension**: the name is used as typed (no extension is added).
- **Mute toggled during a passage**: a passage that started while unmuted and ends after muting is written to the file (if recording) but not typed, following today's rule that muting drops anything not yet typed.
- **Viewer leaves during a passage**: same as a mute for that passage: written (if recording), not typed, marked with the reason (FR-015).
- **Microphone or transcription failure while recording**: the recording stays open (paused in effect, since no passages arrive); passages resume when audio and transcription recover. The history shows the failure as it does today.
- **Quit while the filename prompt is open**: the prompt is cancelled and no file is created.
- **Very long passages**: while recording, a passage is cut at the recording `max_chunk` length; the next piece of the same speech continues the same contribution.
- **Whisper output filtered away**: passages that the existing filters drop (filler words only, sound markers, invented lines from silence) are not written to the file and do not start a contribution.
- **Leading dash with no other text**: a passage that is only a dash after cleanup is dropped.
- **Settings changed during a recording**: threshold and option changes in the window apply right away; threshold and `silence` changes adjust the recording values (FR-029); `voice.json` changes take effect on the next start of voice mode, as today.
- **Stop while transcription is pending**: the file closes after pending passages finish or after 10 seconds, whichever comes first; the `REC` indicator disappears at once.
- **Dictation timing while recording**: while a recording runs, dictation also uses the shorter recording timing, so typed text arrives in shorter pieces joined with a space; when the recording stops, dictation timing returns to its normal values.

## Requirements *(mandatory)*

### Functional Requirements

**Recording lifecycle**

- **FR-001**: Users MUST be able to start a transcript recording from the voice window with `r` when no recording runs.
- **FR-002**: Starting a recording MUST first show Corgi's New workspace dialog in a transcript variant: a file name field with the suggested name `YYYY-MM-DD-.txt` (local date) and the caret before `.txt`, not selected, and below it the folder browser, starting in the transcript folder or, later in the same run, the folder of the last recording. Enter accepts the shown name and folder, Esc cancels without creating anything. Folders the browser creates MUST be 0700. *(Revised 2026-11-03.)*
- **FR-003**: While a recording runs, `r` MUST pause it; while paused, `r` MUST resume it into the same file.
- **FR-004**: `R` MUST stop a running or paused recording and close the file; quitting voice mode MUST also close it cleanly. Before closing, stop and quit MUST wait up to 10 seconds for passages whose speech ended while the recording was running and that are still being transcribed, and write those that finish. Passages that did not finish MUST be noted in the history on stop, and on quit in a message printed to the terminal after the voice window closes. On quit, the window MUST stay open while it waits and say that it is finishing the transcript; a second quit key press MUST end the wait at once.
- **FR-004a**: A passage MUST be assigned to the recording state (none, running, paused) that was in effect when its speech ended, regardless of when its transcription finishes; a passage whose speech started before `r` started the recording but ended after it is written. When dictation is muted as the recording starts, audio before the start was never captured, so only speech from the start on is recorded.
- **FR-004b**: Pressing `r` while a stopped recording is still waiting for pending passages MUST open the filename prompt as usual; the pending passages still go to the stopped recording's file, never to the new one.
- **FR-005**: The voice window MUST show a red `REC` indicator while recording and a pause symbol while paused, in the `Mode` row next to `Listening`/`MUTED`; neither shows when no recording exists.
- **FR-006**: Starting, pausing, resuming and stopping MUST each be confirmed in the history or status line, and stopping MUST name the file written.
- **FR-007**: The footer MUST list the recording keys (`r`, `R`, `v`) with labels that match the current state (for example "record", "pause", "resume", "stop"), within the footer's existing space rules.

**What gets written**

- **FR-008**: While a recording runs (not paused), every passage that survives the existing text cleanup (filler words, sound markers, invented lines) MUST be appended to the file as one line as soon as it is transcribed.
- **FR-009**: The file MUST contain only the transcribed text: no timestamps, no speaker labels, no metadata.
- **FR-010**: Each passage that starts a new contribution MUST be preceded by exactly one blank line, except the first line of a new file, which MUST NOT be preceded by a blank line. A recording appended to an existing non-empty file (FR-020) starts with exactly one blank line after the file's last text: a missing final line break is added first, and trailing blank lines already in the file count toward that one blank line, so none are added beyond it.
- **FR-010a**: Each passage MUST be flushed to the file and synced to disk before the next one is written, so a crash or power loss loses at most passages not yet transcribed.
- **FR-011**: While paused, passages MUST still appear in the history (and be typed when unmuted) but MUST NOT be written.

**Muted recording**

- **FR-012**: While dictation is muted and a recording runs (not paused), passages MUST still be captured, transcribed and written to the file, and MUST NOT be typed into any pane.
- **FR-013**: While dictation is muted and no recording runs (or the recording is paused), audio MUST be dropped without transcription, as before this feature.
- **FR-013a**: Starting a recording MUST mute voice mode (the mute Corgi shares) when it is not muted, and ending the recording (stop, quit, or a write error) MUST put the mute back to its state before the recording; a mute that was on before stays on. *(Added 2026-11-03, as in cc-deck.)*
- **FR-014**: Passages written to the file but not typed MUST appear in the history with a distinct mark meaning "recorded, not typed", together with the reason when it is not the mute (for example no viewer, not connected). A written passage whose typing got no answer in time keeps the recorded mark without claiming it was not typed, with the reason dictation uses for that case ("no answer in time; may have been typed").
- **FR-015**: Recording MUST work when no viewer is attached or the runtime is unreachable; only typing depends on them. A passage whose viewer leaves or whose link drops before it is typed MUST still be written (if recording), and is marked as recorded, not typed, with that reason.
- **FR-015a**: While a recording runs, a passage MUST NOT be dropped from the file because typing is backed up: any limit on passages waiting to be typed applies only to typing, never to transcription and writing of recorded passages.

**Contribution separation**

- **FR-016**: A passage MUST start a new contribution when the silence before it, measured from the last loud audio of the previous passage to the first loud audio of this one, is longer than the recording `pause_break`; audio kept as pre-roll MUST NOT count toward that silence.
- **FR-017**: A passage MUST also start a new contribution when its transcribed text, after cleanup, begins with a hyphen, en dash or em dash followed by whitespace; that leading dash and its whitespace MUST NOT be written to the file or shown in the reading view. Dashes elsewhere in a passage are ordinary text. Typed dictation text and the history keep the text exactly as dictation produces it today.
- **FR-018**: The first passage of a recording MUST start a contribution. After a resume, the first written passage whose speech began after the pause moment MUST start a contribution. A passage whose speech began before the pause but is written after the resume (it was still being transcribed) MUST NOT take that break: it continues the earlier contribution, subject to the normal `pause_break` rule relative to the previous written passage.
- **FR-019**: There MUST be no speaker-separation mode choice; separation by voice model is out of scope.

**Files and location**

- **FR-020**: When the chosen file already exists, the recording MUST append to it (after one blank line), never overwrite it, and the prompt MUST say it will append before the user confirms.
- **FR-021**: A relative name MUST resolve inside the folder chosen in the dialog; an absolute name (or one starting with `~/`) MUST be used as given; a relative name that would leave the transcript folder through `..` MUST be refused at the prompt with a message.
- **FR-022**: The transcript folder MUST come from `--transcripts DIR` when given, else from `transcripts` in `voice.json`, else `$XDG_DATA_HOME/corgi/transcripts/`, else `~/.local/share/corgi/transcripts/`.
- **FR-023**: Missing folders MUST be created when a recording starts; when the folder or file cannot be created or written, the recording MUST NOT start (or MUST stop), the reason MUST be shown, and dictation MUST continue unaffected.
- **FR-024**: Transcripts MUST always be written on the machine running `corgi voice`, including with `--ssh host`; voice mode MUST NOT send anything about recording to the runtime host or store anything there.
- **FR-025**: A newly created transcript file MUST be readable and writable by the user only. Appending to an existing file the user chose keeps that file's permissions; voice mode does not change them.

**Recording timing**

- **FR-026**: `voice.json` MUST accept an optional `recording` group with `threshold` (whole number, 0 to 100), `silence` (0.5 to 10 seconds, the same range as dictation), `max_chunk` (5 to 30 seconds) and `pause_break` (0.5 to 30 seconds); each field MUST be validated on its own, and an invalid field MUST fall back to its default with a notice naming it, without affecting the other fields. When `pause_break` is not longer than the recording `silence` in effect, voice mode MUST show a notice that every passage will start a new contribution, and keep both values: when `voice.json` is read, and again when a `silence` change made during a recording brings it to `pause_break` or above.
- **FR-027**: Defaults MUST be: `silence` 1.0 s, `pause_break` 2.0 s, `max_chunk` 10 s, and `threshold` 20, as in cc-deck (FR-029a).
- **FR-028**: While a recording runs (including paused), the recording `threshold`, `silence` and `max_chunk` MUST apply to the whole audio pipeline, dictation included; when the recording stops, the dictation values in effect before it MUST return (dictation has no `max_chunk` setting; it returns to the fixed 30-second cut).
- **FR-029**: Threshold changes (`+`/`-`, mouse wheel) and `silence` changes from the `Options` menus made during a recording MUST take effect immediately and MUST adjust the recording values, which then also apply to later recordings in the same run of voice mode. Stopping a recording MUST restore the dictation values that were in effect when it started. The other `Options` timings (`burst`, `pre_roll`, `min_speech`) have no recording values: they are shared, and changes to them are not undone when a recording stops. The `Options` row MUST show the values currently in effect.
- **FR-029a**: Each recording MUST start from `recording.threshold` in `voice.json` (default 20), or, when it is `null`, from the dictation threshold in effect when the recording starts. A threshold adjusted during a recording MUST last only until that recording stops; later recordings start from the standard value again.

**Reading view**

- **FR-030**: `v` MUST open the reading view while a recording runs or is paused, and `v` or Esc MUST close it; without a recording, `v` MUST do nothing except say why.
- **FR-031**: The reading view MUST show the current recording's contributions as blocks, each beginning with the contribution's start time (local, `HH:MM:SS`, the moment the first loud audio of its first passage began, not counting pre-roll) followed by its text, wrapped to the window width.
- **FR-032**: Each block MUST have a gutter bar, and the bar MUST alternate between two theme colors from block to block, readable on light and dark themes.
- **FR-033**: The reading view MUST follow new speech while scrolled to the bottom; scrolling up MUST stop following, and the footer MUST then count the new blocks that arrived below; `G` or `End` MUST jump to the newest block and resume following.
- **FR-034**: The reading view MUST keep the level meter and threshold visible, and `+`/`-` and the mouse wheel MUST keep adjusting the threshold.
- **FR-035**: The reading view MUST use the history's scroll keys (`j`/`k`, `↓`/`↑`, `Ctrl+D`/`Ctrl+U`, `Ctrl+F`/`Ctrl+B`, `PgDn`/`PgUp`, `g`/`G`) plus `End`.
- **FR-036**: The reading view MUST show passages written while muted; it MUST NOT show passages from paused stretches (it mirrors the file).
- **FR-037**: Mute (`m`), stop (`R`), pause/resume (`r`) and quit (`q`) MUST keep working inside the reading view; stopping closes the view.

**Settings and flags**

- **FR-038**: `voice.json` MUST accept an optional `transcripts` string naming a folder (absolute, or starting with `~/`); any other value MUST fall back to the default with a notice.
- **FR-039**: `corgi voice` MUST accept `--transcripts DIR`, overriding `voice.json` for one run; a relative `DIR` resolves against the directory `corgi voice` was started in.
- **FR-039a**: With `--verbose`, the diagnostic log MUST record recording start, pause, resume and stop (with the file path), write errors, and how long stop or quit waited for pending passages; it MUST NOT record transcribed text.

**Scope boundaries**

- **FR-040**: The feature MUST NOT change the Corgi viewer, the daemon, the wire protocol, or the remote bridge; the sidebar voice indicator keeps its current meaning.
- **FR-041**: The feature MUST NOT depend on cc-deck in any way (code, configuration, paths, model cache).
- **FR-042**: The voice guide (`docs/voice.md`) and the reference's settings and file tables MUST describe recording, the reading view, the `transcripts` setting and flag, the `recording` group, and the transcript folder location.

### Key Entities

- **Recording session**: state (none, running, paused), the resolved file path, when it started, whether the last written passage exists (for blank-line rules), and the contributions so far.
- **Passage**: transcribed text, when its first loud audio started, when its last loud audio ended, whether it was written, whether it was typed (and why not).
- **Contribution**: start time and the passages it contains, in order; the unit shown as a block in the reading view.
- **Recording timing**: `threshold`, `silence`, `max_chunk`, `pause_break`; read from `voice.json`, active only while a recording exists.
- **Transcript folder**: where relative names resolve; from flag, `voice.json`, or the XDG data default.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: From the idle voice window, a user starts recording into a correctly named file with at most two key presses (`r`, Enter).
- **SC-002**: Each transcribed passage is in the file within 1 second after its text appears in the history, so a crash or power loss loses at most the passage in progress.
- **SC-003**: Across a 30-minute muted recording, zero characters reach any Corgi pane.
- **SC-004**: In a two-person exchange where speakers change after pauses longer than `pause_break`, at least 95% of speaker changes start a new block in the reading view and a blank line in the file.
- **SC-005**: A transcript file produced by this feature has the same shape as cc-deck's (one line per passage, single blank lines between contributions), so a notes workflow that reads cc-deck transcripts can read it without changes.
- **SC-006**: With `--ssh host`, zero transcript files are created on the remote host.
- **SC-007**: Dictation without a recording behaves exactly as before this feature: the existing voice tests pass unchanged.
- **SC-008**: Opening and closing the reading view, and scrolling in it, respond within one screen refresh (no noticeable delay) during a recording of at least 500 passages.

## Assumptions

- The voice dictation feature (PR #36, branch `001-voice-dictation`) is the base; this feature changes only voice mode on the microphone machine and the docs.
- The audio, segmentation and transcription pipeline stays a single pipeline; recording is a second destination for its passages, not a second pipeline (decided in brainstorm 03).
- Default timestamps (filename and block times) use the local time zone of the microphone machine.
- The default recording `threshold` is 20, cc-deck's fixed value on the same scale, so a recording picks up quieter speakers than dictation does; `null` makes it follow the dictation threshold (revised 2026-11-04).
- `max_chunk` defaults to 10 seconds (shorter passages reach the reading view sooner) and may not exceed the 30-second transcription window.
- Appending to an existing file (rather than refusing or renaming) matches cc-deck and protects earlier transcripts from being overwritten.
- Transcript files can contain sensitive conversation, so they are created private to the user.
- Recording settings changed in `voice.json` take effect at the next start of voice mode, like the other settings today; there is no in-window editor for them.
- Speaker separation by voice (brainstorm 04) and voice glossary support (brainstorm 02) are out of scope.
