# Brainstorm: Gauge the threshold against background music

**Date:** 2026-11-11
**Status:** active

## Problem Framing

With music playing, the voice threshold has to sit just above the music, or the
music starts recordings. Today the user finds that spot by hand with `+`/`-`
(or the wheel), watching the meter. The spec already defines the target since
the post-roll work (brainstorm 01, User Story 7, SC-009): "just above the
music" is the lowest threshold at which 30 s of the music alone starts no
utterance. A gauge automates exactly that: listen to the background for about
10 s while the user stays quiet, then set the threshold.

Related: brainstorm 01 (post-roll) keeps the quiet end of a sentence once the
threshold is high; this one finds the threshold. Seeded with two inbox entries,
`voice-filter-threshold-music` and `voice-speech-end-model`, which this session
decided to defer (see Decision).

**Success:** after one gauge, the same music no longer starts recordings, and
dictation over it works without touching `+`/`-`.

**Non-goals / anti-goals:**
- A threshold that moves on its own during dictation (continuous adjustment):
  a change mid-sentence is confusing.
- Picking a threshold that silently eats the user's quiet words. When loudness
  cannot separate the voice from the music, the gauge must say so.
- Replacing loudness with a speech model (deferred, see approach C).

## Approaches Considered

### A: Loudness gauge, replayed through the segmenter (chosen)
A key starts a ~10 s recording of the background. Voice mode replays it through
the same cutting logic at each candidate threshold and picks the lowest one
that starts no utterance, plus a small margin, then moves the threshold there.
- Pros: small; exact, because "quiet enough" means what real dictation does
  (single loud frames start a recording, peaks shorter than `burst` don't
  count, `min speech` drops tiny ones); reuses the level and segmenter code.
- Cons: cannot help when music and soft speech are equally loud; it can only
  report it.

### B: A, plus calibrating the speech filter
After the threshold, send the recorded music to whisper-server at a few filter
speech probabilities and keep the most sensitive one that hears no speech; send
it per request like the padding.
- Pros: no new dependency; covers the inbox item about the fixed 0.5.
- Cons: a second, hidden setting and extra Whisper calls; unknown whether the
  filter is what cuts words. The post-roll `--verbose` log (`kept=`, `pad=`,
  `speech_end=`) will show it.

### C: Speech model in voice mode
Silero (about 2 MB, already running inside whisper-server as the speech filter)
decides start and end in 30 ms steps, instead of loudness; Whisper stays the
transcriber. A single model doing both is weak with Whisper: its per-segment
"no speech" guess is easily fooled by music.
- Pros: strongest against music; makes a gauge largely unnecessary.
- Cons: a new runtime dependency in Corgi; belongs with the Hex-style model
  follow-up (`voice-more-models`).

### Dropped
- Continuous auto-adjustment: see anti-goals.
- A fixed statistic (peak plus a few dB): drifts from what the segmenter
  actually does.

## Decision

Approach A. It fixes the daily annoyance with the code that exists. B's filter
calibration waits for evidence from the post-roll log; C stays with the model
follow-up. Both inbox entries stay in the inbox, pointing here.

## Key Requirements

- **One-shot, user-triggered gauge** in the voice UI (user agreed). *My
  proposal:* key `g`, listed in the footer and the help overlay; Esc or `q`
  cancels and keeps the old threshold.
- **About 10 seconds** of listening (user's figure); the user stays quiet while
  the music plays.
- **Exact result**: the lowest threshold at which the recorded audio, replayed
  through the current timings (silence, burst, min speech), starts no
  utterance, plus a margin for a louder passage. *My proposal:* one key step
  (2 on the 0 to 100 scale).
- **Session only**, like `+`/`-`: the new threshold applies until voice mode
  exits; voice.json keeps the default.
- **Nothing is dictated during the gauge**: the recording is not transcribed or
  delivered, and the history notes the result (for example
  `threshold 44 → 58 (gauged)`).
- **Honest failure**: when loudness cannot separate speech from the music, the
  gauge says so and suggests post-roll or, later, the speech model, rather than
  setting a threshold that eats quiet words.
- **Animation** (user request; *design is my proposal*): the corgi sniffs along
  the level meter while it moves, a high-water line marks the loudest the music
  got, a countdown runs; at the end the threshold marker glides to its new spot
  and `T:` counts to the new value. It is an entry in `src/corgi_animation.ts`
  so `bun tools/anim.ts` can play it, uses palette tokens, and degrades on
  narrow terminals.
- **Logged** with `--verbose`: the old and new threshold and the measured level.

## Open Questions

- How does the gauge know quiet speech would be cut (the honest-failure case)
  without hearing the user's voice? A fixed upper bound for a warning, or an
  optional second phase ("now say a sentence softly") that checks the speech
  clears the new threshold?
- Is 10 s enough for music with quiet and loud passages, and is one key step of
  margin right? Test with real playlists.
- Can the gauge run while muted (nothing is dictated anyway), and what happens
  if the microphone fails or the user speaks during it?
- Should the gauge also run once at startup when voice.json asks for it, or only
  on the key?
- Follow-ups kept in the inbox: `voice-filter-threshold-music` (approach B),
  `voice-speech-end-model` (approach C).
