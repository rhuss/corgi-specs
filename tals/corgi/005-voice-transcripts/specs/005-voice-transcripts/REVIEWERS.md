# Review Guide: Voice Transcript Recording

**Generated**: 2026-11-02 | **Spec**: [spec.md](spec.md)

## Why This Change

`corgi voice` can only type what it hears into the focused Corgi pane. Recording a call or a think-aloud session for meeting notes still needs cc-deck's voice relay, and muting dictation (so a call does not land in an agent prompt) also stops all transcription. This feature brings cc-deck's transcript recording into Corgi so one tool covers both dictation and meeting transcripts.

## What Changes

Voice mode gains a second destination for transcribed speech: a plain text transcript file on the microphone machine. `r` starts a recording (after a filename prompt), pauses and resumes it; `R` stops it. Recording keeps working while dictation is muted or no Corgi viewer is attached, so a call can be captured without typing anything into a pane. Passages are written and synced as they are transcribed, separated into contributions by a blank line after a long pause or a leading speaker dash. `v` switches the voice window to a reading view of the recording as time-stamped blocks with alternating gutter colors. `voice.json` gains a `transcripts` folder and a `recording` timing group, and `corgi voice` gains `--transcripts DIR`. No breaking changes: dictation without a recording behaves exactly as before, and the viewer, daemon, wire protocol and bridge are untouched.

## How It Works

- **One pipeline, two destinations.** Capture, `Segmenter` and Whisper stay single. Each `Utterance` decides at segment end whether it belongs to the running recording (`record: Recording | null`) and whether it may be typed (`type`). A new terminal status `recorded` means "written, not typed", with a reason.
- **Gates lifted only while recording runs.** `VoiceSession.frame()` keeps the mute and no-viewer gates when no recording runs (or it is paused). While a recording runs, mute and viewer loss no longer abort the segmenter; they only clear `type`. Recorded utterances are exempt from the typing backlog limit.
- **New small modules in `src/voice/`:** `tuning.ts` (dictation vs recording threshold/silence/cap, applied to the segmenter; UI changes go to whichever set is active), `transcript.ts` (name resolution, default name, append-only file writer with `writeSync` + `fsyncSync`, mode 0600), `turns.ts` (speaker dash, contribution boundaries from loud-audio times), `recorder.ts` (lifecycle, pending-passage tracking, bounded 10 s wait on stop/quit, notices, log lines), `reading.ts` (cached block rendering for the reading view).
- **Segmenter** gains `speech_start`/`speech_end` (loud audio only, no pre-roll or trail), `capped`, and a settable cap (`max_chunk`, default 10 s while recording, 30 s otherwise).
- **UI** adds the filename prompt, `REC`/paused in the Mode row, new history rows, footer keys, the reading view and a "Finishing transcript..." quit wait. `src/terminal_keys.ts` gains `End`/`Home` key kinds.
- **Docs**: `docs/voice.md`, `docs/reference.md`, `assets/help.txt` and the locale catalogs.

Tasks: 22 in 8 phases (setup, foundational building blocks, then one phase per user story, then polish); the five foundational modules can be built in parallel.

## When It Applies

**Applies when**:
- `corgi voice` runs on the microphone machine and the user presses `r` (local runtime or `--ssh HOST`; the file is always written locally).
- A recording runs while dictation is unmuted (written and typed), muted (written only), or with no viewer/link (written only, marked with the reason).
- The user wants recording-specific sensitivity and timing (`recording` group in `voice.json`).

**Does not apply when**:
- No recording runs: dictation is unchanged, and muted audio is still dropped without transcription.
- A recording is paused: passages show in the history (and are typed when unmuted) but are not written.
- Speaker separation by voice model (tinydiarize) is out of scope; contributions are separated by pause and speaker dash only.
- Nothing is sent to or stored on the runtime host; the viewer, daemon, protocol and bridge do not change.

## Key Decisions

1. **Second destination, not a second pipeline** (R1). Alternatives: a second segmenter (double Whisper work) or a separate process (cannot share the microphone). One pipeline keeps one Whisper pass per passage and leaves dictation untouched without a recording.
2. **A passage belongs to the recording state at the moment its speech ended** (FR-004a, R3). This makes start/pause/stop boundaries deterministic regardless of transcription latency, and lets a stopping recording still receive its own pending passages after a new recording starts (FR-004b).
3. **Recording timing applies to the whole pipeline while a recording exists** (R5). Dictation also gets the shorter silence and 10 s cap during a recording; a `Tuning` object owns which value set is active, and stopping restores the dictation values. The alternative (the UI tracking both sets) spread the rule over UI and main.
4. **Contribution gaps measured on loud-audio times** (R4), not wall-clock segment arrival, so pre-roll, trail and transcription latency do not distort the `pause_break` rule.
5. **Synchronous write + fsync per passage** (R6) instead of buffered `Bun.file().writer()` or async writes: trivial ordering, bounded loss on crash, and passages arrive at most a few per second.
6. **Append, never overwrite** an existing file, with the prompt saying so (FR-020), matching cc-deck.
7. **Default recording threshold follows the dictation threshold** until adjusted during a recording (FR-029a), instead of cc-deck's fixed value.

## Areas Needing Attention

- **Session gate changes** (`session.ts`): the mute and viewer paths must keep the in-progress utterance while recording (so a passage straddling a mute is still written) and must call `recorder.release()` on every path where a claimed passage ends without a write (clean drops it, transcription fails, server crash, early returns). A missed path makes stop wait the full 10 s.
- **SC-007 compatibility**: existing voice tests must pass unchanged. Watch that new `VoiceUi` options stay optional and that the existing `threshold`/`timing`/`setThreshold`/`setTiming` options keep working alongside `Tuning`.
- **Typing while recording**: recorded passages bypass the typing backlog limit, so if Whisper falls behind real time during a long recording, the transcription queue grows without bound. This is by spec (FR-015a) but worth a conscious look.
- **Name overload**: existing `Segmenter.recording`, `VoiceSession.recording` and the `"recording"` utterance status mean "speech being captured"; the new feature uses `Recorder`/`Recording`/`recorded`. Reviewers should check the two are not mixed up.
- **Title note while muted and recording**: `mode()` returns the muted note early, so capture activity is not visible in the title while muted. The plan keeps today's behavior; confirm that is acceptable.
- **Locale catalogs** are keyed by the full English help text; changing the usage line touches every `locales/*.json` entry and the generated `src/i18n.generated.ts`.
- **`src/terminal_keys.ts`** changes (new `end`/`home` kinds) sit outside `src/voice/`; they are additive and used only by sign-in and voice mode.
- **Signals**: a SIGTERM/SIGHUP exits without the 10 s wait; per-passage fsync bounds the loss, but pending passages are not written.

## Open Questions

- Should the title note show capture activity while muted and recording (currently it keeps the muted note)?
- SC-004 (95% of speaker changes start a new block) and SC-002 (on disk within 1 s) are verified manually via quickstart.md; there is no automated measurement.

## Review Checklist

- [ ] Key decisions are justified
- [ ] Breaking changes are documented with migration guidance (none expected)
- [ ] Scope matches the stated boundaries (no viewer, daemon, protocol or bridge change; no cc-deck dependency)
- [ ] Success criteria are achievable
- [ ] No unstated assumptions
- [ ] Transcribed text never appears in the `--verbose` log
- [ ] Transcript files are created 0600 and folders 0700
- [ ] Dictation without a recording behaves exactly as before (existing tests unchanged)

---

<!-- Code phase sections are appended below this line by the phase-manager command -->
