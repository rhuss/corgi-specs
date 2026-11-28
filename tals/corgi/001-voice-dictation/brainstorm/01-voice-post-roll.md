# Brainstorm: Voice dictation loses the end of sentences

**Date:** 2026-11-11
**Status:** spec-created (specs/001-voice-dictation, User Story 7)

## Problem Framing

Voice dictation (spec `001-voice-dictation`) often drops the last words of a
sentence. It happens most with background music playing, when the threshold
has to sit high enough that the music does not start utterances. Raising the
silence window (2.5 s, 5 s) does not help.

The cause is in how an utterance's end is trimmed, not in when it closes:

- `src/voice/segmenter.ts:93` keeps only 0.3 s of audio after the last
  "burst" (at least 100 ms in a row above the threshold). The silence window
  only decides *when* the utterance closes. The end of a sentence is usually
  quieter (falling pitch, soft final consonants), so with a raised threshold
  the last words never count as a burst and are cut, however long the window.
- The speech filter (whisper-server `--vad`, Silero) trims again. Corgi passes
  only `--vad --vad-model`, so the filter runs on its defaults: speech
  probability 0.5 and 30 ms of padding around each stretch of speech. Music
  lowers Silero's confidence in soft trailing words.

The user always runs with the filter on, so both trims apply.

**Success:** the last word arrives with music playing, with the threshold where
the room needs it and the filter on.

**Trade-off the user chose:** losing the last words is worse than an
occasional stray word Whisper invents from music. Stray words can be deleted;
lost words have to be spoken again.

**Anti-goals:**
- A fix that depends on lowering the threshold or switching the filter off.
- Text arriving later after the user stops speaking. Whisper getting a little
  more audio is fine; a longer wait is not.
- Changing how an utterance starts (pre-roll, min speech) or the 30 s cap.

## Approaches Considered

### A: Configurable post-roll, also used as the filter's padding, plus a log of what was cut
The fixed 0.3 s becomes a user option, post-roll. The same value goes to
whisper-server as the filter's padding with each request. `--verbose` logs,
per utterance, how much audio the level cut kept and what the filter passed.
- Pros: small and predictable; targets the trim found in the code; one knob to
  reason about; the log shows which step cut what, so tuning in a noisy room
  becomes possible.
- Cons: a soft word further than post-roll after the last loud stretch is
  still lost unless "whole pause" is chosen. The filter pads every stretch of
  speech, so more music between words reaches Whisper (accepted, see the
  trade-off above).

### B: A, plus a lower "still speaking" bar for the cut point
The threshold still starts and ends utterances, but the tail is cut against a
lower level (for example 6 dB under the threshold), so soft endings extend the
kept audio on their own.
- Pros: adapts without tuning.
- Cons: with music above the lower bar it keeps the whole pause every time;
  adds a hidden second level that is hard to show in the UI.

### C: Let a speech model decide the end
Run Silero on Corgi's side so the cut follows speech probability, not
loudness.
- Pros: the most robust against music.
- Cons: a new runtime dependency in Corgi; belongs with the model follow-up
  (see Open Questions).

### Dropped
- Separate options for Corgi's trim and the filter's padding: the user
  preferred one knob.
- "Just raise the silence window": it does not change how much is kept.

## Decision

Approach A. It fixes the cause found in the code, and its log shows whether B
is ever needed. C moves to the model follow-up.

## Key Requirements

- **Post-roll option.** How much audio is kept after the last loud stretch.
  It sits on the first options line with silence, burst and filter (the line
  about how an utterance ends), named "post-roll" as the counterpart of
  pre-roll.
- **Same presentation as the other timings** (user request): click opens a
  menu of values; a value from voice.json joins the menu; an entry in the help
  overlay; changes last for the session, voice.json (`post_roll`) holds the
  default.
- **Menu values** *(my proposal)*: 0.3, 0.5, 0.75, 1, 1.5, 2 s, plus
  "whole pause", which keeps everything up to the silence window. "Whole
  pause" is there for experimenting in difficult rooms.
- **Default** *(my proposal)*: 1 s instead of today's 0.3 s, to be confirmed by
  trying it with music playing.
- **One knob** (user decision): post-roll also sets the speech filter's
  padding, sent with each request. whisper-server reads `vad_speech_pad_ms`
  and the other filter settings per request (`examples/server/server.cpp`), so
  changing post-roll mid-session does not restart the server.
- **Diagnostics** *(my proposal, not objected to)*: with `--verbose`, each
  utterance logs how much audio the level cut kept and what the filter passed,
  so a remaining cutoff can be traced to the step that made it.
- **No new CLI flag** *(my call)*: the timings other than `--silence` have no
  flags today (pre-roll, burst, min speech live in voice.json and the UI), so
  post-roll follows them. This corrects an earlier suggestion of
  `--post-roll` during the session.
- **Unchanged:** when utterances close (silence window, burst), how they start
  (pre-roll, min speech), the 30 s cap, mute.

## Open Questions

- Can the installed whisper-server (Homebrew) take filter settings per
  request, or does an older build need a restart or a minimum version check in
  `corgi voice setup`?
- "Whole pause" and a post-roll longer than the silence window: clamp to the
  window, or hide menu values above it?
- Should the filter's speech probability (0.5) also be lowered under music,
  or is padding enough? The log from A should answer this.
- Is the 1 s default right? Needs a test with real music, ideally a recorded
  clip that the segmenter tests can replay.
- **Follow-up brainstorm (parked here):** word-by-word output and models beyond
  Whisper. Hex (https://github.com/anomalyco/hex) is push-to-talk, defaults to
  Parakeet through `transcribe-cpp` (GGUF, Metal/Vulkan), also runs Whisper,
  Qwen3-ASR and Moonshine, and only shows partial text when the loaded model
  can stream. Whisper cannot, so streaming text likely needs another model.
  Corgi-side Silero (approach C) fits there too.
