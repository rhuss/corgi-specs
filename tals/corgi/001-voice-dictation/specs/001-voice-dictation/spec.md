# Feature Specification: Voice Dictation

**Feature Branch**: `001-voice-dictation`

**Created**: 2026-10-26

**Status**: Draft

**Input**: User description: "Bring voice dictation to Corgi as an upstream feature: speak, have a local Whisper model transcribe the speech, and have the text typed into the pane the user is working in. Feature set follows the author's earlier voice relay more or less 1:1, implemented fresh for Corgi. This iteration combines the dictation core with its setup and controls. Must work when Corgi runs locally and when it runs remotely via `ssh -t host corgi`. Fully independent of cc-deck." (Source: brainstorm `01-voice-dictation`, approach A: a standalone `corgi voice` mode on the microphone machine.)

## Clarifications

### Session 2026-10-26

- Q: When a new utterance is typed right after an earlier one in the same pane, how should the two be joined? → A: No separator: text is typed exactly as transcribed. **Revised after the walkthrough (2026-10-27):** in practice "Hello!What is" read badly, so an utterance that directly follows another dictated one in the same pane is joined with one space (see FR-008).
- Q: If the user mutes while an utterance is still being recorded or transcribed, what should happen to that utterance? → A: Discard it: recording stops at once, any pending transcription result is dropped, and the history marks it "discarded (muted)".
- Q: When the transcription server crashes in the middle of a session, should voice mode restart it automatically? → A: Never restart: mark the utterance failed, stop listening, tell the user to restart voice mode.
- Q: When voice mode runs on the laptop against a remote Corgi over SSH, whose settings should it use: the laptop's Corgi settings or the remote host's? → A: Laptop only: every voice setting comes from the machine running voice mode; the remote host's voice settings are ignored.
- Q: What should Corgi's sidebar show when voice mode is still connected but can't listen (for example, the transcription server crashed or microphone permission was denied)? → A: Show it as muted.

### Session 2026-11-11 (post-roll, from brainstorm `01-voice-post-roll`)

- Q: With background music the threshold sits high and the quiet end of a sentence is lost, even with a long silence window. Which is worse: losing the last words, or an occasional stray word Whisper makes up from music? → A: Losing the last words. Stray words can be deleted; lost words have to be spoken again.
- Q: Should the audio kept after speech be one option, or separate options for voice mode's own cut and the speech filter's padding? → A: One option, post-roll, that sets both.
- Q: Should post-roll be adjustable like the other timings? → A: Yes: in the options lines with a click menu, in the help overlay, and in the settings file.
- Q: Which loud audio counts as "the last loud stretch" that post-roll is measured from? → A: The last run of loud audio at least as long as the burst length, or the utterance's first loud run when no burst followed it; shorter peaks after it do not move the cut.
- Q: How are post-roll values written in the settings file? → A: A number of seconds from 0 to 10, or the string `"pause"` for whole pause.
- Q: How does "whole pause" show on the options line? → A: As `pause`; the menu entry reads "whole pause".

### Session 2026-11-11 (threshold gauge, from brainstorm `02-threshold-gauge`)

- Q: Should voice mode find the threshold for the background music itself? → A: Yes, as a gauge the user starts: about 10 seconds of listening while the user stays quiet, then the threshold moves to just above the music. It never adjusts on its own afterwards.
- Q: Should the gauge be animated? → A: Yes: the corgi sniffs along the level meter while it listens, and the threshold marker glides to its new place at the end.
- Q: Should a speech model or the speech filter's sensitivity be part of the gauge? → A: No; both stay follow-ups. The gauge sets the loudness threshold only.
- Q: Which key starts the gauge, given that `g` and `G` move through the history? → A: `t`, shown in the footer as `t gauge`.
- Q: When is the user's earlier speech too quiet for the gauged threshold? → A: When more than half of the session's last delivered utterances (up to 10) have their loudest 10% of frames reach only a level below (their 90th-percentile frame level is below) it (speech peaks, not all loud frames, so music in earlier utterances does not trigger it). With no delivered utterances yet, the result says there was no speech to compare. *(Revised after spec review.)*
- Q: May a gauge in a quiet room lower the threshold to just above the noise floor? → A: No. The gauge never sets a threshold below the default 44, unless the threshold was already lower, in which case it does not go below that.
- Q: Which keys work while a gauge runs? → A: Only Esc, `q` and Ctrl+C (cancel), `?` (help) and `m` (mute); `+`/`-`, the wheel, the option menus and the device picker are ignored.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Dictate into the focused pane (Priority: P1)

A developer has Corgi running locally with a Claude Code agent in the focused pane. They start `corgi voice` in a separate local terminal, speak a sentence, pause, and the transcribed sentence appears in the agent's input, as if typed. They keep talking; each utterance is appended. Nothing is submitted until they decide to.

**Why this priority**: This is the feature. Everything else (remote, mute, tuning) refines it.

**Independent Test**: With models installed and a local runtime, start voice mode, say "refactor the parser module", and confirm that exact text (modulo Whisper casing/punctuation) appears in the focused pane without being submitted.

**Acceptance Scenarios**:

1. **Given** a local Corgi runtime with one viewer attached and voice mode running, **When** the user speaks a sentence and stops for longer than the silence window, **Then** the transcribed text is typed into the viewer's focused pane and the voice history shows it as delivered.
2. **Given** voice mode running, **When** the user says "um, uh, let's add tests", **Then** the delivered text is "let's add tests" (filler words removed).
3. **Given** voice mode running, **When** only keyboard clicks, breathing or room noise reach the microphone, **Then** no text is delivered.
4. **Given** the user switches focus to another pane in Corgi, **When** they speak the next utterance, **Then** the text goes to the newly focused pane.
5. **Given** the user speaks continuously for longer than 30 seconds, **When** the cap is reached, **Then** the audio so far is transcribed and delivered, and listening continues for the rest.

---

### User Story 2 - Set up voice in one step (Priority: P1)

A new user runs the voice setup command. It checks that the external transcription server is installed, downloads the default speech model and the speech filter model, and reports what is ready and what is missing, with the exact install hint for anything missing. A second run with a different model downloads only that model.

**Why this priority**: Without setup there is no dictation; a confusing first run kills adoption.

**Independent Test**: On a machine without models, run setup; confirm both models are downloaded to a Corgi-owned location and the readiness report is all green. Remove the server binary from `PATH`; confirm setup reports it missing with an install hint and does not claim readiness.

**Acceptance Scenarios**:

1. **Given** no models installed, **When** the user runs voice setup, **Then** the default model and the speech filter model are downloaded with visible progress and setup reports ready.
2. **Given** models already installed, **When** setup runs again, **Then** nothing is downloaded again and setup reports ready.
3. **Given** the transcription server is not installed, **When** setup runs, **Then** it reports the missing dependency with an install command for the user's platform and exits with a failure status.
4. **Given** the user passes a different model name, **When** setup runs, **Then** only that model is downloaded and becomes selectable.
5. **Given** an unknown model name, **When** setup runs, **Then** it fails with the list of supported model names.
6. **Given** voice mode is started without the speech filter model installed, **When** it starts, **Then** it shows a reminder to run setup and continues without the filter.

---

### User Story 3 - Submit and navigate by voice *(removed 2026-10-27)*

Spoken command words ("send" to submit, "next" to jump to attention) were built, then removed after the walkthrough to keep the first version small. Every utterance is now typed as text. They may return as a separate feature; see Assumptions.

---

### User Story 4 - Dictate into a remote Corgi (Priority: P2)

A developer works with `ssh -t devbox corgi`. On their laptop (which has the microphone) they run `corgi voice --ssh devbox`. Dictation and mute behave exactly as with a local runtime. Audio never leaves the laptop; only text and control messages travel over SSH.

**Why this priority**: Remote work is a first-class Corgi mode; voice that only works locally would leave out a key use case and was a hard requirement.

**Independent Test**: Run a Corgi runtime on a second host, attach a viewer over SSH, start voice mode locally with the SSH option, and repeat the User Story 1 and 5 scenarios.

**Acceptance Scenarios**:

1. **Given** a remote runtime reachable via SSH with Corgi installed there, **When** the user starts voice mode with the SSH target, **Then** the voice UI shows the remote target and dictated text lands in the focused pane of the remote viewer.
2. **Given** the SSH connection drops, **When** the next utterance is transcribed, **Then** the delivery is marked failed in the history (not queued), the user is told the connection is gone, and voice mode retries every 5 seconds without losing its microphone or transcription state.
3. **Given** the remote Corgi is an older version without voice support, **When** voice mode connects, **Then** it reports the version mismatch clearly and does not start dictating.
4. **Given** a remote runtime, **When** dictation runs, **Then** no audio data is sent over the connection.

---

### User Story 5 - Mute from either side (Priority: P2)

The user mutes dictation while they talk to a colleague, either from the voice UI or from inside Corgi (a shortcut, or clicking the voice indicator in the sidebar). The sidebar always shows whether voice is listening, muted or not connected, and both sides agree.

**Why this priority**: Without a quick mute, users stop voice mode entirely; the indicator also tells them where speech will go.

**Independent Test**: With voice mode running, toggle mute from the Corgi shortcut, confirm the voice UI shows muted within a second; toggle from the voice UI, confirm the sidebar indicator updates; speak while muted, confirm nothing is transcribed or delivered.

**Acceptance Scenarios**:

1. **Given** voice mode running and listening, **When** the user presses the voice mute shortcut in Corgi, **Then** the sidebar indicator shows muted and the voice UI shows muted within 1 second.
2. **Given** voice mode muted, **When** the user unmutes from the voice UI, **Then** the sidebar indicator shows listening.
3. **Given** voice mode muted, **When** the user speaks, **Then** nothing is transcribed and nothing is delivered.
4. **Given** voice mode is not running, **When** the user looks at the sidebar, **Then** no voice indicator is shown and the mute shortcut does nothing harmful (at most a short notice).
5. **Given** voice mode exits or crashes, **When** the runtime notices the voice connection is gone, **Then** the indicator disappears within 5 seconds.
6. **Given** the indicator is visible, **When** the user clicks it, **Then** mute toggles.
7. **Given** an utterance is being recorded or transcribed, **When** the user mutes from either side, **Then** nothing from it is delivered and the history shows it as discarded (muted).

---

### User Story 6 - Tune the microphone and see what happened (Priority: P3)

In the voice UI the user sees the target, the audio device, the mode (listening or muted), a live level meter with a threshold marker, and a history of utterances with their delivery status. They raise or lower the detection threshold with `+`/`-` or by turning the mouse wheel anywhere in the voice window, and switch microphones with a device picker.

**Why this priority**: Needed for noisy rooms and multi-microphone setups, but defaults work for many users.

**Independent Test**: Start voice mode, watch the meter move while speaking, change the threshold with keys and wheel, open the device picker, select another input, confirm the meter follows the new device.

**Acceptance Scenarios**:

1. **Given** the voice UI is open, **When** the user presses `+` or `-`, **Then** the threshold changes by 2 on its 0 to 100 scale and the marker moves.
2. **Given** the pointer is anywhere in the voice window, **When** the user turns the mouse wheel, **Then** the threshold changes in the wheel's direction, one step per notch.
3. **Given** the device picker is open, **When** the user selects another input, **Then** capture switches to it without restarting voice mode and the header shows the new device.
4. **Given** an utterance is being transcribed, **When** the user looks at the history, **Then** it shows as in progress, then as delivered or failed.
5. **Given** a history longer than the screen, **When** the user presses PgUp/PgDn, **Then** the history scrolls.
6. **Given** the user presses `q`, **When** voice mode exits, **Then** the managed transcription server stops, the microphone is released, and the runtime shows voice as not connected.

---

### User Story 7 - Keep the end of a sentence over background music (Priority: P2)

*(Added 2026-11-11.)* The user dictates with music playing, so the threshold sits just above the music. They end a sentence with a quieter word or two ("...run the tests again"). The whole sentence is typed, including the soft last words. When something is still cut, they lengthen post-roll from the options line and try again, without restarting voice mode.

**Why this priority**: Lost endings make dictation unreliable in ordinary rooms, and a longer silence window does not help, because the window only decides when an utterance ends, not how much of its end is kept.

**Independent Test**: Feed a recorded utterance whose last words stay under the threshold, followed by a pause longer than the silence window, through voice mode's segmenting, and confirm the audio sent for transcription contains the last words with the default post-roll and loses them with post-roll at 0.3 s.

**Acceptance Scenarios**:

1. **Given** default settings and a threshold just above the background music (the lowest threshold at which 30 seconds of the music alone starts no utterance), **When** the user ends a sentence with words quieter than the threshold whose end lies no more than 1 second after the end of the last loud stretch, **Then** those words are part of the audio sent for transcription.
2. **Given** the voice UI is open, **When** the user clicks post-roll and picks a value, **Then** later utterances keep that much audio after the last loud stretch, and the speech filter keeps the same padding around the speech it finds, without restarting the transcription server.
3. **Given** post-roll is set to "whole pause", **When** an utterance ends, **Then** all audio up to the end of the silence window is kept.
4. **Given** verbose logging is on, **When** an utterance is transcribed, **Then** the log shows how much audio was kept after the last loud stretch and where the transcribed speech ended, so a cut ending can be traced either to voice mode's own cut or to transcription (the speech filter and Whisper together).
5. **Given** `post_roll` is set in the settings file, **When** voice mode starts, **Then** that value is used and appears in the post-roll menu even if it is not one of the menu's standard values.

---

### User Story 8 - Gauge the threshold against background music (Priority: P3)

*(Added 2026-11-11.)* Music is playing, and the user wants the threshold just above it without nudging `+` and `-` by trial and error. They press the gauge key in the voice UI and stay quiet. For about 10 seconds the corgi sniffs along the level meter while a line marks the loudest the music got and a countdown runs. Then the threshold marker glides to its new place, and the history notes the change. When the music is as loud as the user's own speech, the gauge says so instead of setting a threshold that would swallow their words.

**Why this priority**: Post-roll (User Story 7) keeps sentence endings once the threshold sits above the music; this story finds that threshold in one step. Users can already reach it by hand, so it is a convenience.

**Independent Test**: Feed recorded music through the gauge without a real microphone and confirm the threshold it picks is the lowest at which that music starts no utterance, plus one key step (but not below 44, or the old threshold if that was lower); then play 30 seconds of the same music and confirm nothing is recorded.

**Acceptance Scenarios**:

1. **Given** voice mode listening with music playing, **When** the user presses `t` and stays quiet, **Then** for about 10 seconds no utterance is recorded or typed, the gauge animation runs with a countdown, and at the end the threshold is set to the lowest value at which the recorded music would start no utterance, plus 2, but not below 44 (or the old threshold, if that was lower).
2. **Given** a finished gauge, **When** the same music keeps playing, **Then** it starts no utterance, and speech above the new threshold is dictated as before.
3. **Given** a gauge in progress, **When** the user presses Esc, `q` or Ctrl+C, **Then** the gauge stops, the threshold stays as it was, and listening resumes.
4. **Given** delivered utterances earlier in this session, more than half of the last ones (up to 10) whose loudest 10% of frames reach only a level below (90th-percentile frame level) the threshold the gauge would set, **When** the gauge finishes, **Then** voice mode still applies the new threshold but warns that the music is about as loud as the user's speech and suggests turning the music down.
5. **Given** a gauge finished, **When** the user looks at the history, **Then** a row shows the change, for example `threshold 44 → 58 (gauged)`, and with `--verbose` the log shows the old and new threshold and the loudest level measured.
6. **Given** the gauge animation, **When** a developer runs the animation tool with its name, **Then** it plays in the terminal like Corgi's other animations.

---

### Edge Cases

- The microphone is missing, busy, or permission is denied (macOS privacy prompt): voice mode starts, shows the problem and how to fix it, and does not deliver anything. Corgi's sidebar shows voice as muted, and unmuting leaves it muted, while the problem lasts.
- The transcription server fails to start or the configured port is taken: a clear error naming the port and how to choose another.
- The transcription server crashes mid-session: the current utterance is marked failed, voice mode stops listening, and the voice UI tells the user to restart voice mode. The server is not restarted automatically, and Corgi's sidebar shows voice as muted until voice mode exits.
- A delivery hangs (runtime busy, connection stalled): it is abandoned after a bounded time, marked failed, and detection and transcription of later utterances continue unaffected.
- The focused pane closes between transcription and delivery: delivery fails cleanly and is marked failed; nothing is typed elsewhere.
- Several viewers are attached: text goes to the focused pane of the viewer that most recently received user input.
- No viewer is attached (runtime running headless): delivery fails with "no viewer attached".
- Two voice modes connect to the same runtime: the second is refused with a clear message (one voice source per runtime).
- The transcribed text contains control characters or escape sequences: they are removed before typing, so dictation can never inject terminal control sequences.
- Whisper returns an empty or bracketed non-speech result such as "[BLANK_AUDIO]": nothing is delivered.
- Voice mode runs inside a Corgi pane of the same local runtime it targets: it works, and when its own pane is focused, delivery fails with "focused pane is the voice pane" instead of typing into itself.
- The selected Whisper model is not installed: voice mode exits before listening and names the setup command for that model.
- The existing `prefix m` binding already mutes sounds: the voice mute shortcut must not collide with it in any shortcut preset.
- Post-roll is set longer than the silence window: the whole pause is kept, as with "whole pause"; nothing past the end of the silence window is added.
- Music fills the post-roll and Whisper makes up a stray word or phrase from it: accepted. A stray word is preferred over a lost one; the existing filters for known invented phrases and music markers still apply.
- An utterance reaches the 30 second cap, during speech or during its closing pause: it is sent as it is, without post-roll trimming, and listening carries on as before.
- Post-roll is changed while an utterance is being recorded or waits for transcription: the post-roll in effect when an utterance ends applies to both its cut and its filter padding (for whole pause, the silence window at that moment), even if it waits behind another utterance.
- The installed transcription server ignores per-request filter settings (an older build): voice mode's own cut still applies, and the filter keeps the server's default padding.
- A gauge is started while an utterance is being recorded: that utterance is dropped, as a mute drops it; utterances already sent for transcription finish and are delivered.
- A gauge is started while muted: it runs, since nothing is dictated during a gauge anyway, and voice mode stays muted afterwards.
- The microphone fails or voice mode quits during a gauge: the gauge stops, and the threshold stays as it was.
- The user speaks during a gauge: the voice counts as background, the threshold may come out too high, and the warning of acceptance scenario 4 is the guard; the user can gauge again.
- The music is so loud that even the highest threshold would let it start utterances: the gauge says so and leaves the threshold unchanged.
- Silence during the gauge (no music): the room's noise floor would give a very low threshold at which typing and breathing count as speech, so the gauge sets the default 44 (or keeps a lower threshold the user had); gauging after turning the music down therefore brings the threshold back down to the default 44, or higher if some music remains.

## Requirements *(mandatory)*

### Functional Requirements

**Listening and transcription**

- **FR-001**: Voice mode MUST capture audio continuously from the selected input device on the machine where voice mode runs, and never on the runtime host unless that is the same machine.
- **FR-002**: Voice mode MUST detect speech by audio level against a user-adjustable threshold on a 0 to 100 scale, end an utterance after a configurable silence (default 2.5 seconds), and cap an utterance at 30 seconds. Loud stretches shorter than the burst length (default 0.1 seconds; music or clicks peaking above the threshold) neither end nor extend the silence. Audio from before speech starts (pre-roll, default 0.3 s) is kept, and utterances with less speech than the minimum (default 0.2 s) are dropped. Audio after the last loud stretch is kept up to the post-roll (FR-034) and dropped beyond it.
- **FR-003**: Voice mode MUST transcribe utterances locally through an external Whisper-compatible transcription server that voice mode starts on launch and stops on exit. If the server exits unexpectedly, voice mode MUST mark the in-flight utterance failed, stop listening, and tell the user to restart voice mode; it MUST NOT restart the server on its own.
- **FR-004**: Voice mode MUST support the Whisper models `tiny.en`, `base.en` (default), `small.en`, `medium` and `large-v3-turbo`, selectable by setting or flag.
- **FR-005**: When the speech filter model is installed and the filter is enabled (default), voice mode MUST skip transcription of audio that contains no speech.
- **FR-006**: Voice mode MUST strip standalone filler words (um, uh, hmm, ah, er) and MUST drop empty results and bracketed non-speech markers.
- **FR-007**: Voice mode MUST remove control characters and escape sequences from transcribed text before delivery.

**Delivery**

- **FR-008**: Voice mode MUST deliver each transcribed utterance as literal typed input to the focused pane of the target viewer, without submitting it. The text is typed as transcribed (after filtering and sanitization). When the previous input to that pane was itself a dictated utterance, with no other typing or sending in between, one space is typed before it; otherwise nothing is added before or after it.
- **FR-009**: The target viewer MUST be the viewer that most recently received user input; delivery MUST fail with a clear reason when no viewer is attached, the focused pane is gone, or the focused pane is the pane running voice mode itself.
- **FR-010**: *(Removed 2026-10-27 with the command words, User Story 3.)*
- **FR-011**: *(Removed 2026-10-27 with the command words, User Story 3.)*
- **FR-012**: *(Removed 2026-10-27 with the command words, User Story 3.)*
- **FR-013**: Every delivery MUST complete or be abandoned within 2 seconds and be marked failed when abandoned, and a stuck delivery MUST NOT delay detection or transcription of later utterances.

**Remote runtimes**

- **FR-014**: Voice mode MUST connect to the local runtime by default and to a remote runtime when given an SSH target, using the user's existing SSH configuration and requiring only Corgi to be installed on the remote host.
- **FR-015**: Only text and control state MUST cross the connection to the runtime; audio MUST NOT.
- **FR-016**: Voice mode MUST detect a lost connection, mark affected deliveries failed, inform the user, and retry the connection every 5 seconds until it succeeds or the user quits. Utterances transcribed while disconnected MUST NOT be queued for later delivery; each is marked failed.
- **FR-017**: Voice mode MUST refuse to start dictation against a runtime that lacks voice support and say which version is required.
- **FR-018**: A runtime MUST accept at most one voice connection at a time and refuse additional ones with a clear message.

**Mute and indicator**

- **FR-019**: Users MUST be able to toggle mute from the voice UI, from a Corgi shortcut available in every shortcut preset, and by clicking the sidebar voice indicator.
- **FR-020**: Mute state MUST be the same in the voice UI and in Corgi, with changes visible on the other side within 1 second.
- **FR-021**: While muted, voice mode MUST NOT transcribe or deliver anything. An utterance that is still being recorded or transcribed when mute takes effect MUST be discarded (recording stops, any pending transcription result is dropped). Muting drops speech on purpose, so such an utterance leaves no history row.
- **FR-022**: Corgi's sidebar MUST show a voice indicator with three states: listening, muted, and absent (no voice connection), and MUST remove it within 5 seconds after voice mode disconnects or stops responding. While voice mode is connected but cannot listen (microphone missing, busy or denied, or transcription server down), the indicator MUST show muted; an unmute request from either side MUST leave it muted, and the voice UI shows the reason.
- **FR-023**: The voice mute shortcut MUST NOT collide with existing bindings in any shortcut preset, including the existing sound mute.

**Voice UI and controls**

- **FR-024**: The voice UI MUST show the target runtime, the audio device, the mode (listening or muted), a live level meter with the threshold marker, and a scrollable history of utterances with status delivering, delivered, failed (with reason), or discarded (with reason, for causes other than mute or a gauge), plus a row for each finished or failed gauge (FR-042). Speech in progress shows in the title's note.
- **FR-025**: Users MUST be able to change the threshold with `+`/`-` and with the mouse wheel anywhere in the voice window, in steps of 2 (one step per key press or wheel notch), clamped to 0 to 100. The silence window, pre-roll, post-roll, minimum speech and burst length MUST also be adjustable live, each by clicking it in the options lines and picking a value from its menu (the silence window is shown as a line under the level meter that grows during a pause), and the speech filter switchable (`f` or a click, which restarts the transcription server). The mouse wheel only moves the threshold, and `?` opens an overlay that explains each option and its effect. Changes made in the voice UI apply to the running session only; the persisted default comes from settings. (Silence and filter controls added after the walkthrough.)
- **FR-026**: Users MUST be able to open a device picker listing available input devices (default marked) and switch devices without restarting voice mode.
- **FR-027**: Pressing `q` MUST exit voice mode (except while a gauge, a menu, the device picker or the help overlay is open, where it closes or cancels that), stop the managed transcription server, release the microphone, and disconnect from the runtime.

**Setup and settings**

- **FR-028**: A setup command MUST check for the transcription server, download the selected model (default `base.en`) and the speech filter model into a Corgi-owned cache, skip files already present, show download progress, and report readiness with install hints for anything missing.
- **FR-029**: When the speech filter model is missing, voice mode MUST show a reminder naming the setup command and continue without the filter. When the selected Whisper model is not installed, voice mode MUST exit before listening, with a message naming the setup command (including the model) that fixes it.
- **FR-030**: Settings for threshold, silence window, pre-roll, post-roll, minimum speech, burst length, model, transcription server port, and speech filter on/off MUST live in Corgi's own settings on the machine where voice mode runs; command-line flags MUST override them for one run. With a remote runtime, the remote host's voice settings MUST be ignored.
- **FR-031**: A verbose option MUST write per-utterance diagnostics (timings, delivery outcome, server health) to a log file, not to the voice UI. For each transcribed utterance this MUST include the post-roll used, how much audio was kept after the last loud stretch, how much was dropped, and where the transcribed speech ended within the utterance (from the transcription server's segment times, when it reports them). *(Cut diagnostics added 2026-11-11.)*
- **FR-032**: The feature MUST NOT read, write or depend on any cc-deck file, binary, configuration, model cache or protocol.
- **FR-033**: Voice mode MUST show its mode as Listening or MUTED (MUTED also while it cannot listen), say when no viewer is attached, signal whether speech is being recorded or transcribed, and show the title of the pane its text would go to. While no viewer is attached it MUST record and transcribe nothing, instead of reporting failed deliveries. *(Added after the walkthrough.)*

**Keeping the end of an utterance** *(added 2026-11-11)*

- **FR-034**: Voice mode MUST keep a configurable amount of audio after the last loud stretch of an utterance (post-roll, default 1 second, replacing the fixed 0.3 seconds). The last loud stretch is the last run of loud audio at least as long as the burst length, or the utterance's first loud run when no burst followed it; shorter peaks after it do not move the cut. The menu MUST offer 0.3, 0.5, 0.75, 1, 1.5 and 2 seconds and "whole pause"; "whole pause", and any value at or above the silence window, keeps all audio up to the end of the silence window. Post-roll MUST NOT change when an utterance ends (silence window, burst length), how it starts (pre-roll, minimum speech), or the 30 second cap.
- **FR-035**: When the speech filter is on, the padding it keeps around detected speech MUST equal the post-roll ("whole pause": the silence window), but never less than the server's own default of 30 ms, and changing post-roll MUST take effect for the next utterance without restarting the transcription server. The filter's other settings, including its speech probability, stay unchanged.
- **FR-036**: Post-roll MUST appear on the options line for how an utterance ends, after silence and burst and before filter, which stays last on its line, open a menu of values on click like the other timings, have an entry in the help overlay explaining that it keeps quiet sentence endings at the cost of sending more background sound to Whisper, and be read from the settings file as `post_roll`: a number of seconds from 0 to 10, or `"pause"` for whole pause (any other value falls back to the default with a notice, like the other settings). On the options line whole pause reads `pause`; in the menu it reads "whole pause". It has no command-line flag, like pre-roll, burst length and minimum speech.

**Gauging the threshold** *(added 2026-11-11)*

- **FR-037**: The voice UI MUST offer a gauge, started by `t` (shown in the footer as `t gauge` and in the help overlay), that listens to the background for 10 seconds and then sets the threshold to the lowest whole-number value at which the recorded audio, and every higher value, would start no utterance when replayed with the current timings (silence window, burst length, minimum speech), plus 2 (one key step), clamped to 100 and never below the default threshold 44, or below the threshold before the gauge when that was already lower. An utterance counts as started when it reaches the minimum speech, including one still being recorded when the recording ends (as if its silence window closed there). The gauge MUST never run on its own, and the threshold MUST NOT change afterwards except by the user.
- **FR-038**: During a gauge voice mode MUST NOT start or record new utterances; an utterance being recorded when the gauge starts is dropped without a history row, as with mute; utterances already waiting for or in transcription finish and are delivered. A gauge needs only the microphone: it runs while muted, without a viewer, while disconnected and while the transcription server is down; with the microphone unavailable, `t` shows the microphone problem and starts nothing. Mute changes during a gauge, from either side, leave it running. Esc, `q` or Ctrl+C MUST cancel it and keep the old threshold, without a history row; a microphone failure or quitting MUST also end it without changing the threshold. While it runs only Esc, `q`, Ctrl+C, `?` and `m` work; `+`/`-`, the wheel, the option menus and the device picker are ignored. With the help overlay open, Esc, `q` and `?` close the help first and the gauge keeps running. During a gauge the footer shows `esc cancel` instead of the quit and threshold keys.
- **FR-039**: The gauged threshold MUST apply to the running session only, like `+`/`-`; the settings file keeps the default.
- **FR-040**: When more than half of the session's last delivered utterances (up to 10) have their loudest 10% of frames reach only a level below (their 90th-percentile frame level is below) the gauged threshold, the gauge MUST warn that the music is about as loud as the user's speech; with no delivered utterances yet, its result MUST say there was no speech to compare. When even the highest threshold would let the recorded audio start utterances, it MUST say so and leave the threshold unchanged.
- **FR-041**: While gauging, the voice UI MUST show an animation: the corgi moves along the level meter while the meter keeps moving, a line marks the loudest level heard so far, and a countdown shows the seconds left; at the end the threshold marker moves to its new place and the threshold number counts to the new value. The animation MUST also be playable on its own with the project's animation tool, and at the voice UI's minimum size the countdown and result MUST stay visible; played on its own at a width too small for the corgi, it shows them without the corgi.
- **FR-042**: A finished or failed gauge MUST add a history row: the old and new threshold (for example `threshold 44 → 58 (gauged)`), with the FR-040 warning in the same row when it applies, or the reason it left the threshold unchanged (too loud, microphone failure). A cancelled gauge leaves no row. With the verbose option it MUST log the old and new threshold and the loudest level measured, on the 0 to 100 threshold scale. The `t gauge` key sits in the footer right after `+ - threshold`; keys that no longer fit drop off the end as today.

### Key Entities

- **Voice session**: One running voice mode instance: its target runtime (local or SSH host), selected device, model, threshold, mute state, connection state, and history.
- **Gauge**: One run of the threshold gauge: the recorded background, the loudest level heard, the old and the chosen threshold, and its outcome (applied, applied with a warning, cancelled, too loud, failed).
- **Utterance**: One detected stretch of speech: capture time, transcription status, resulting text, delivery outcome (delivered, failed, or discarded because of mute) and failure reason.
- **Voice settings**: Persisted defaults for threshold, silence, pre-roll, post-roll, minimum speech, burst length, model, port, and speech filter, read from the machine where voice mode runs.
- **Voice presence**: The runtime's view of the voice connection (absent, listening, muted), shown in every viewer's sidebar. "Muted" also covers a connected voice mode that cannot listen.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A new user goes from no models installed to text appearing in a Claude Code pane in under 5 minutes, excluding model download time, using only the setup command and the documented start command.
- **SC-002**: With the default model on a current Apple Silicon Mac, transcribed text appears in the focused pane within 2 seconds after the silence window ends, for utterances up to 10 seconds long.
- **SC-003**: Over remote SSH on a connection with under 100 ms round-trip time, delivery adds less than 0.5 seconds compared to a local runtime.
- **SC-004**: In 10 minutes of non-speech room noise (typing, breathing, chair noise) with the speech filter on, zero phantom texts are delivered.
- **SC-005**: *(Removed 2026-10-27 with the command words, User Story 3.)*
- **SC-006**: Mute changes made on either side are visible on the other side within 1 second in 100% of attempts.
- **SC-007**: When a single delivery hangs indefinitely, the next utterance is still delivered within its normal latency plus at most the delivery time bound.
- **SC-008**: All voice behavior that does not need a real microphone or Whisper (filler stripping, sanitization, delivery bounds, mute sync, indicator states, reconnect) is covered by automated tests in Corgi's existing test suite.
- **SC-009**: With default settings and the threshold just above steady background music (as in User Story 7), in at least 19 of 20 dictated sentences whose quieter-than-threshold ending lasts no more than 1 second after the last loud stretch, the last word appears in the delivered text.
- **SC-010**: Under SC-002's conditions, with post-roll at 1 second, text appears within 2.3 seconds after the silence window ends.
- **SC-011**: Post-roll trimming, "whole pause", the silence-window limit and the speech filter's padding are covered by automated tests that replay recorded or generated audio without a real microphone.
- **SC-012**: Across 10 separate gauges with steady music playing, each followed by 30 seconds of the same music, at least 9 start no utterance.
- **SC-013**: Within 11 seconds of the key press the new threshold is applied and its history row shown; the marker's glide may finish after that.
- **SC-014**: The gauge's choice (lowest no-utterance threshold plus 2, but not below 44 or the old threshold if that was lower), cancelling, the warning and the "too loud" case are covered by automated tests that replay recorded or generated audio without a real microphone.

## Assumptions

- The transcription server (whisper.cpp `whisper-server`) is an external dependency the user installs with their package manager; it is not bundled with Corgi. This matches how Corgi already relies on external audio players for sounds.
- Supported platforms are the ones Corgi supports today: macOS on Apple Silicon and Linux amd64. Audio capture may rely on a commonly available external tool, to be confirmed in planning.
- Models and the speech filter are downloaded from their public upstream locations into a Corgi-owned cache directory; the exact path is a planning decision.
- Voice mode is a mode of the existing `corgi` binary (for example `corgi voice` and `corgi voice --setup`); exact command and flag names follow Corgi's CLI conventions and are settled in planning.
- Remote voice requires the same or a newer Corgi version on the remote host; the transport over SSH (socket forwarding or a bridge over the SSH session) is a planning decision.
- The voice mute shortcut is a new binding chosen per preset during planning, because `prefix m` already mutes sounds.
- Spoken command words (submit, jump to attention) are out of scope for this version; they were built and removed after the walkthrough, and can return as their own feature.
- Glossary prompts, transcript recording with the reading view, and speaker separation are out of scope; they are tracked as separate brainstorms (02, 03, 04).
- A voice indicator inside the viewer is the only viewer UI change; the level meter, history and controls stay in the voice UI.
- The transcription server accepts the speech filter's settings, including its padding, with each transcription request, so post-roll changes need no restart (verified with whisper.cpp 1.9.5); older builds that ignore them keep their default padding (see Edge Cases).
- Word-by-word (streaming) output and transcription models other than Whisper are out of scope for post-roll; they are a follow-up brainstorm, informed by Hex (Parakeet, Moonshine, Qwen3-ASR, partial text only for models that stream).
- A smarter end detection (a lower "still speaking" level, or a speech model deciding the end on voice mode's side) is out of scope; the post-roll diagnostics show whether it is needed.
- The gauge uses `t` because `g` and `G` already move through the history. Gauging adjusts only the loudness threshold: a threshold that adjusts itself during dictation, a speech model, and calibrating the speech filter's sensitivity are out of scope (brainstorm `02-threshold-gauge`, inbox entries `voice-speech-end-model` and `voice-filter-threshold-music`).
- The feature lands as an upstream contribution and must follow Corgi's documentation, testing and style conventions (`docs/ui_styleguide.md`, `HACKING.md`).
