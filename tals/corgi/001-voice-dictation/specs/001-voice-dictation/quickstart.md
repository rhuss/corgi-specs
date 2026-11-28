# Quickstart: Validate Voice Dictation

This guide checks the feature end to end. It covers the automated suites first, then the manual checks that need a real microphone and Whisper.

The behavior details live in [contracts/](contracts/) and [data-model.md](data-model.md).

## Prerequisites

- Bun and the pinned Zig toolchain (see `HACKING.md`).
- For manual checks:
  - macOS: `brew install whisper-cpp ffmpeg`.
  - Linux: a `whisper-server` with `--vad` support, plus `ffmpeg` with PulseAudio input.
- A microphone.
  - On macOS, the terminal app must have microphone permission (System Settings, Privacy and Security, Microphone).
- For the remote checks, a second host reachable by `ssh HOST` that has this Corgi build installed (`~/.local/bin/corgi` or on `PATH`).

## 1. Automated checks

```sh
bun test src/voice src/sidebar.test.ts src/bindings.test.ts src/protocol.test.ts src/core_schema.test.ts
bun typecheck.ts
bun build.ts --test
bun integration.ts voice voice_bridge
```

Expected:
- Everything passes.
- The integration suites run with fake `ffmpeg`, `whisper-server` and `ssh` from `tests/fixtures/voice/` and need no microphone. Together they cover SC-008.

Then run the full unit suite (`bun test src`) before finishing.

## 2. Setup (US2)

```sh
./go.ts --env voice            # terminal A: an isolated runtime
dist/corgi voice setup         # terminal B
```

Expected:
- A readiness report for `whisper-server` and `ffmpeg`.
- Progress lines for `base.en` and the speech filter.
- Exit status 0. The files are in `~/.cache/corgi/voice/`.

Then check these variations:

| Step | Expected |
| --- | --- |
| Rerun setup | Nothing is downloaded |
| `dist/corgi voice setup --model tiny.en` | Only `tiny.en` is downloaded |
| `--model nope` | Exit status 2, listing the supported names |
| `PATH=/usr/bin:/bin dist/corgi voice setup` | Reports `whisper-server` missing with the install hint, exit status 1 |

## 3. Local dictation (US1, US5, US6)

In terminal B, point at the runtime from terminal A (`CORGI_SOCKET` as `go.ts --env voice` prints it) and run `dist/corgi voice`. In Corgi, focus a pane running `claude` or a shell.

| Do | Expect |
| --- | --- |
| Say "refactor the parser module", pause 3 s | The text appears in the focused pane, not submitted. History shows "delivered" (SC-002: under 2 s after the pause) |
| Say "um, uh, let's add tests" | "let's add tests" is typed |
| Type on the keyboard, breathe and move the chair for 10 minutes without speaking | Nothing is typed (SC-004; see section 5) |
| Say "send" | "send" is typed as text, joined to the line with a space; nothing is submitted |
| Press `prefix M` in Corgi | The sidebar shows `♪`, and the voice UI shows muted within 1 s |
| Speak while muted | Nothing is transcribed |
| Press `m` in the voice UI | The sidebar shows `♫` |
| Click `♫` | Mute toggles |
| Start speaking, then mute mid-sentence | History: "discarded (muted)" |
| `+`/`-`, and the wheel anywhere in the window | The threshold moves by 2 per step |
| `d`, then pick another input | The meter follows the new device; the header updates |
| Speak continuously for 35 s | The first 30 s are delivered and listening continues |
| Focus the pane that runs `corgi voice` (if it runs inside Corgi) and speak | "focused pane is the voice pane" |
| Run a second `dist/corgi voice` | Refused: "another voice session is already attached" |
| `kill -9` the `whisper-server` process | The utterance fails; the UI says to restart voice mode; the sidebar shows muted |
| `q` | The server stops (`pgrep whisper-server` is empty), the microphone is released, and the sidebar indicator disappears within 5 s |

## 4. Remote dictation (US4)

```sh
ssh -t HOST corgi                  # terminal A
dist/corgi voice --ssh HOST        # terminal B, on the laptop
```

Expected:
- The header shows `HOST`.
- Repeat the dictation and mute rows from section 3; they behave the same (SC-003: under 0.5 s added at < 100 ms RTT).

Failure cases:

| Do | Expect |
| --- | --- |
| Drop the network (for example `sudo ifconfig en0 down` briefly) and speak | History "failed: not connected"; the UI shows retrying every 5 s; it reconnects afterwards; nothing queued is typed later |
| Run against a host with an older Corgi | "Corgi on HOST has no voice support; install Corgi <version> or newer there" |
| Watch the network during dictation | Only small JSON lines cross the SSH session; no audio |

## 5. Measurement procedures (SC-001 to SC-006)

Run voice mode with `--verbose` and read `~/.local/state/corgi/voice.log`.

| Criterion | Procedure | Pass |
| --- | --- | --- |
| SC-001 | A fresh user account with whisper-server and ffmpeg installed. Time from `corgi voice setup` to the first delivered text, minus the download time that setup prints | < 5 min |
| SC-002 | 10 utterances of 3 to 10 s, base.en, Apple Silicon. Per utterance: `transcribe_ms + deliver_ms` from voice.log (time after the silence window ends) | All ≤ 2000 ms |
| SC-003 | The same 10 utterances against `--ssh HOST` with `ping` RTT < 100 ms. Compare the median `deliver_ms` with the local run | Difference < 500 ms |
| SC-004 | 10 minutes of typing, breathing and chair noise, filter on. Count `delivered` entries in voice.log | 0 |
| SC-006 | 10 toggles from `prefix M` and 10 from `m`, watching the other side | All visible ≤ 1 s |
| SC-009 | Play steady music. Raise the threshold to the lowest value at which 30 s of music alone starts no utterance. Dictate 20 sentences whose last word or two is spoken softly, under the threshold, ending within 1 s of the last loud word. Count sentences whose last word was delivered | ≥ 19 of 20 |
| SC-010 | As SC-002 with the default post-roll (1 s): `transcribe_ms + deliver_ms` per utterance | All ≤ 2300 ms |

## 5a. Post-roll (US7)

1. Open the voice UI. The first options line reads `silence 2.5 s  burst 0.1 s  post-roll 1 s  filter on`.
2. Click `post-roll`: the menu lists 0.3 s to 2 s and `whole pause`. Pick `whole pause`; the line reads `pause`.
3. With `--verbose`, each utterance's log line shows `post_roll=`, `kept=`, `dropped=` and, from a real whisper-server, `speech_end=`. With `whole pause`, `post_roll=` shows the silence window and `dropped=0s`.
4. Put `"post_roll": "pause"` in voice.json and restart: the option starts at `pause`. Put `"post_roll": 12`: one notice says it must be 0..10 or "pause", and 1 s is used.

## 5b. Threshold gauge (US8)

1. Play steady music. In the voice UI press `t` and stay quiet: for 10 s the corgi sniffs along the meter under it, a tick marks the loudest level, and `T:` counts down the seconds. Nothing is recorded.
2. At the end the marker glides to the new threshold, and the history shows `threshold 44 → NN (gauged)`. 30 s of the same music then start no utterance (SC-012: repeat 10 times, at least 9 clean).
3. Press `t` again and then Esc: the threshold stays and no row is added. Press `t` with the microphone unplugged: the microphone problem shows and nothing starts.
4. Stop the music and gauge again: the threshold goes back down to 44, not lower.
5. `bun tools/anim.ts gauge` plays the animation on its own; `--width 12` shows the countdown without the corgi.
6. With `--verbose`, voice.log has one `gauge:` line with the old and new threshold, the loudest level, the outcome and `took_ms=` (SC-013: at most 11000).

## 6. Docs

- `corgi --help` lists `corgi voice`.
- `corgi keys` lists "Mute / unmute voice" (`prefix M`) in every preset.
- `docs/reference.md` documents the voice command, settings, cache and log paths.
