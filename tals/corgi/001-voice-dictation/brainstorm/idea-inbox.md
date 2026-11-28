# Idea Inbox

Ideas captured from code reviews for future brainstorming.

### whisper-port-ownership

- **Source**: deep-review
- **Date**: 2026-10-26
- **Reference**: 001-voice-dictation
- **Summary**: whisper-server listens on a fixed, unauthenticated loopback port that another local user could take during model load.

> A random `--request-path` and tying health to the spawned child would close the gap on shared machines.

### ssh-retry-backoff

- **Source**: deep-review
- **Date**: 2026-10-26
- **Reference**: 001-voice-dictation
- **Summary**: The fixed 5 s reconnect means about 720 failed SSH logins per hour when batch auth cannot succeed.

> Back off for `SshFailed`, or stop and offer a reconnect key, before fail2ban or sshguard locks the user out.

### shared-voice-link-base

- **Source**: deep-review
- **Date**: 2026-10-26
- **Reference**: 001-voice-dictation
- **Summary**: LocalLink and SshLink duplicate their request and reply surface.

> A base class with an abstract transport keeps reply handling in one place as more voice ops arrive.

### setup-progress-when-piped

- **Source**: walkthrough
- **Date**: 2026-10-27
- **Reference**: 001-voice-dictation
- **Summary**: `corgi voice setup` rewrites its progress line every 0.1 MB even when stdout is not a terminal (1620 updates, 88 KB for base.en).

> Print one line per file when stdout is not a TTY, so logs and CI captures stay readable.

### whole-pause-infinity-serialization

- **Source**: deep-review
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation
- **Summary**: Whole pause is stored as `Infinity` in a plain number; if `Timing` is ever persisted or sent, it needs a `"pause"` round-trip helper.

> `JSON.stringify(Infinity)` is `null`, which reads back as invalid. Safe today because nothing serializes `Timing`.

### whisper-boundary-range-checks

- **Source**: deep-review
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation
- **Summary**: `vad_speech_pad_ms` is not range-checked where whisper.ts sends it; only its one caller bounds it.

> Defense in depth at the wire boundary: a future caller with NaN or a huge value would turn every transcription into TranscriptionFailed.

### voice-streaming-text

- **Source**: brainstorm
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation (brainstorm 01-voice-post-roll)
- **Summary**: Dictated text could appear word by word while you speak, instead of all at once after the silence window.

> Whisper cannot stream, so this likely needs a streaming-capable model (see voice-more-models). Hex shows partial text only when the loaded model can stream, and sends segments plus a final text otherwise. Open questions: show partials only in the voice UI or type them into the pane and correct them, and how a later correction replaces text already typed.

### voice-more-models

- **Source**: brainstorm
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation (brainstorm 01-voice-post-roll)
- **Summary**: Support transcription models beyond Whisper, as Hex (https://github.com/anomalyco/hex) does: Parakeet as the fast default, plus Moonshine and Qwen3-ASR.

> Hex runs them through `transcribe-cpp` (GGUF, Metal on macOS, Vulkan on Linux). Its default ParakeetUnifiedEnglish runs about 188x realtime at 5.91% WER. Today Corgi depends on an external whisper-server, so a second engine raises the questions of how it is installed, how `corgi voice setup` checks it, and whether the model catalog grows per engine.

### voice-speech-end-model

- **Source**: brainstorm
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation (brainstorm 01-voice-post-roll, approach C; deferred again in 02-threshold-gauge, approach C)
- **Summary**: Let a speech model (Silero on Corgi's side) decide where an utterance ends, instead of loudness against a threshold.

> Loudness cannot tell speech from music, so a raised threshold still loses soft words beyond the post-roll. Running the speech model in voice mode adds a runtime dependency, so it fits with voice-more-models. Check the post-roll diagnostics (`kept=`, `pad=`, `speech_end=` in voice.log) first to see whether it is needed.

### voice-filter-threshold-music

- **Source**: brainstorm
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation (brainstorm 01-voice-post-roll; deferred in 02-threshold-gauge as approach B)
- **Summary**: The speech filter still uses whisper-server's default speech probability (0.5); under music, soft final words may score below it even with the larger padding.

> whisper-server reads `vad_threshold` per request, like the padding, so it could become an option or follow the post-roll. Decide from voice.log after real use over music: if `speech_end` stops short of the kept audio while words are missing, the filter is the cut.

### voice-gauge-log-start-cancel

- **Source**: deep-review
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation (review of 31299099)
- **Summary**: With `--verbose`, voice.log has no line when a gauge starts or is cancelled, and none for the utterance a starting gauge drops; only finished or failed gauges log `gauge:`.

> A cancelled gauge leaves up to 10 s in which speech was ignored, and the log cannot tell whether a gauge swallowed a lost sentence. Mute's discard has the same gap, so a `gauge: started` / `gauge: cancelled after Nms` line (and the dropped utterance's id) would cover both.

### voice-gauge-glide-under-help

- **Source**: deep-review
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation (review of 31299099)
- **Summary**: A gauge that ends while the help overlay is open plays its marker glide and `T:` count-up behind the overlay, so the user only sees the final value.

> FR-038 lets the help open during a gauge. Starting the glide at the first frame drawn without the help (instead of on the first sync after the gauge) would keep the FR-041 animation visible.

### voice-gauge-cleanup

- **Source**: deep-review
- **Date**: 2026-11-11
- **Reference**: 001-voice-dictation
- **Summary**: Behavior-neutral cleanup of the threshold gauge left after review: the demo's own meter drawing and six refactors.

> - The `anim gauge` demo (`writeGauge` in corgi_animation.ts) draws its own meter (braille fills, gradient, marker, tick, glide, countdown) and walks the corgi over it; a browser-safe meter-row helper shared with `VoiceUi.draw`, and a two-row clip with the corgi under the meter, would keep the preview true to the UI.
> - One source for the threshold: read `segmenter.percent` through the session instead of keeping `VoiceUi.threshold` in step via `sync()`, and start a glide only when the threshold changed rather than matching outcome names.
> - One 20 ms frame constant: export `frame_ms` and derive `listen_frames`, the countdown and the corgi's timing from it instead of `* 50`, `* 20` and frames-per-second math.
> - Compute `loudest` once (the session's running value), and let `gauge.choose` return the threshold or null for too loud instead of an `"applied"` outcome the caller replaces.
> - A private `dropRecording()` for the abort-and-drop sequence that `startGauge` and `availability` repeat.
> - Rename the session's `gauge` field (for example `gauging`) so it no longer shares the `gauge` module's name.
> - Trim `session.gauges` with the 500-entry history, tracking the last seen gauge in `VoiceUi` by time rather than index.
