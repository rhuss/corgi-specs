# Code Review: Voice Dictation, threshold gauge extension

**Spec:** specs/001-voice-dictation/spec.md (2026-11-11 threshold gauge extension)
**Scope:** commit 31299099 (`voice: gauge the threshold against background music`), parent e770923a
**Date:** 2026-11-11
**Reviewer:** Claude (speckit.spex-gates.review-code, ship pipeline, autonomous)

Earlier reviews still stand for everything this commit does not touch: the whole voice feature (2026-10-26, 100%) and the post-roll extension (commit 22079752 with fixes 53814d1a and e770923a, 100%, gate PASS).

## Compliance Summary

**Overall Score: 100% (28/28 checks in scope)** after the author's decisions (commit d1d3782a); the first pass scored 96% (27/28)

- Functional requirements: 8/8 gauge requirements (FR-024 and FR-027 amendments, FR-037 to FR-042); FR-038's corner case closed in d1d3782a
- User Story 8 acceptance scenarios: 6/6
- Gauge edge cases: 6/6
- Success criteria: SC-014 covered by automated tests; SC-013 by construction and a fake-clock test (500 frames of 20 ms, `took_ms` 10000; the replay takes a few ms since b562b417, ~85 ms before); SC-012 covered synthetically (music fixture, three seeds, 30 s after the gauge), the real-music measurement is manual
- Shared behavior touched by the commit: FR-002, FR-021, FR-025, FR-031 and User Story 7 post-roll, 5/5 compliant (the status line change in d1d3782a keeps FR-022's "the voice UI shows the reason")
- Spec-declared constants: the spec has no `## Constants` section; check skipped

The first pass found one minor deviation (FR-038, below). At 96% it was above 95%, so the deep review ran; the author's decision on it brought the score to 100%.

## Functional Requirements

| Requirement | Implementation | Evidence | Status |
| --- | --- | --- | --- |
| FR-024 (amended): a history row per finished or failed gauge; discarded rows not for gauge drops | `ui.gaugeRow`, `historyRows` merges `session.gauges` by time; a gauge-dropped utterance is `dropped` (no row) | ui test "gauge rows join the history by time" | Compliant |
| FR-027 (amended): `q` cancels a running gauge instead of quitting | `VoiceUi.gaugeKey` | ui test "while a gauge listens only esc, q, ctrl+c, ? and m act" (`calls.quit` stays 0) | Compliant |
| FR-037: `t` starts it; footer `t gauge` and help; 10 s; lowest whole value at which it and every higher one start nothing, with current silence, burst, min speech; +2; clamp 100; floor min(44, old); open utterance with enough speech counts; never on its own | `gauge.choose` scans 100 down to the highest that starts one (`Segmenter.counts` for an open one), `top + 1 + 2`, `max(min(44, old), ...)`, `min(100, ...)`; `segmenter.timing` passed in; `help_entries` "gauge"; footer | gauge tests (tone, music, timings, silence, 100 clamp), segmenter test "counts", ui help and footer tests | Compliant |
| FR-038: no new utterances during a gauge; drop the one being recorded without a row; transcriptions go on; runs muted, without viewer, disconnected, server down; `t` with mic unavailable shows the problem; mute changes keep it running; Esc/q/Ctrl+C cancel (no row); mic failure or quit end it; only Esc/q/Ctrl+C/?/m act; help first; footer `esc cancel` | `VoiceSession.frame` routes to `listen` before the mute/viewer/available checks; `startGauge`, `cancelGauge`, `setAvailable` (mic_failed), `close`; `gaugeKey`; footer branch | session tests (drop, mute/viewer/link/server cases, cancel, mic failure), ui tests (keys, help, footer, "the status line names every problem") | Compliant (corner case closed in d1d3782a) |
| FR-039: session only | gauge calls `segmenter.setThreshold` only; `opts.setThreshold` is not called and nothing writes voice.json | ui test (`calls.thresholds` stays empty) | Compliant |
| FR-040: warn when more than half of the last (up to 10) delivered utterances have a 90th-percentile frame level below the result; "no speech to compare"; too loud leaves the threshold | `Segment.peak` (lowest of the loudest tenth of frames, pre-roll in, kept pause out); `gauge.warn`; `too_loud` path | gauge test "it warns when more than half ...", segmenter peak test, session warning and too-loud tests | Compliant |
| FR-041: corgi along the meter, meter keeps moving, loudest tick, countdown; marker glides and number counts; playable with the anim tool; minimum size keeps countdown and result; standalone narrow width drops the corgi | `ui.draw` (tick, `T:Ns`, `gaugeScene` on the pause row, `glided`), `corgi_animation.writeGauge`, `tools/anim.ts` clip `gauge` | ui tests (draw, glide, 37 columns), corgi_animation tests (countdown, glide, widths, seed) | Compliant |
| FR-042: row with old and new threshold, warning in the same row, reason when unchanged (too loud, mic failure); cancelled leaves none; verbose log with old, new and loudest; `t gauge` right after `+ - threshold` | `gaugeRow`, `endGauge` log line `gauge: threshold A → B loudest=L outcome=... took_ms=...` | ui and session tests | Compliant |

**FR-038 note (resolved in d1d3782a):** the status line now names every current problem, the microphone first (`No microphone found, and the Whisper server stopped: press d to pick another; press f for a fresh server, or restart voice mode`), built from `session.mic_problem` and `session.server`, so the reason `t` starts nothing is always on screen. First-pass finding: `t` with the microphone unavailable calls `startGauge()`, which returns the `MicProblem`, and the UI drops the return value because the status line already names the problem. That holds except when the Whisper server is also down: `VoiceSession.unavailable` lets `server_down` outrank the microphone, so the status line shows the server message and `t` silently does nothing. Spec text: "with the microphone unavailable, `t` shows the microphone problem and starts nothing."

**FR-038 footer (compliant, wording note):** during a gauge the footer is `m mute`, `esc cancel`, `? help`. The spec says the footer shows `esc cancel` "instead of the quit and threshold keys"; the code also hides `t`, `f`, `d` and `j k`, which do nothing during a gauge. This follows the rule "only Esc, q, Ctrl+C, ? and m work" and is counted compliant.

## User Story 8 acceptance scenarios

| Scenario | Evidence | Status |
| --- | --- | --- |
| AS1 `t`, quiet 10 s: nothing recorded, animation with countdown, threshold = lowest no-utterance + 2, floor 44 or lower old | session test "a gauge listens 10 s ...", gauge tests, ui draw test | Compliant |
| AS2 same music starts nothing afterwards; speech above dictated | session test (same hum after the gauge leaves no history); gauge test with 30 s of music for three seeds | Compliant (real music manual) |
| AS3 Esc, q, Ctrl+C cancel, threshold stays, listening resumes | ui and session cancel tests | Compliant |
| AS4 warning when most recent speech peaks below the result | session test "delivered utterances keep their peak ..." | Compliant |
| AS5 history row `threshold 44 → 58 (gauged)`; verbose log old, new, loudest | ui and session tests | Compliant |
| AS6 animation tool plays it | `tools/anim.ts` clip `gauge`; corgi_animation tests | Compliant |

## Edge cases (gauge)

| Edge case | Evidence | Status |
| --- | --- | --- |
| Started while recording: that utterance dropped; ones sent for transcription delivered | session test "a gauge drops what is being said ..." | Compliant |
| Started while muted: runs; stays muted | session test (mute cases) | Compliant |
| Mic fails or voice mode quits during a gauge: stops, threshold stays | session test (mic failure row); `close()` clears the gauge | Compliant |
| User speaks during a gauge: counts as background | `listen` collects every frame; the warning guards | Compliant |
| Too loud for any threshold: says so, threshold unchanged | gauge and session too-loud tests | Compliant |
| Silence: 44, or keeps a lower threshold | gauge test "silence sets the default 44 ..." | Compliant |

## Shared behavior

| Requirement | Effect of the commit | Status |
| --- | --- | --- |
| FR-002 segmentation | Adds `peak`, `counts`, `percent`, `timing` read-backs; cut, start and end unchanged (segmenter suite passes) | Compliant |
| FR-021 mute | Mute still discards via `discard()`; during a gauge mute toggles without touching the gauge | Compliant |
| FR-025 threshold keys and wheel | Ignored only while a gauge runs (FR-038); `nudge` clears the glide; `+` after a gauge starts from the gauged value | Compliant |
| FR-031 logging | New `gauge:` line; utterance lines unchanged | Compliant |
| User Story 7 post-roll | `Segment.post_roll`, `kept`, `dropped` unchanged; peak excludes the kept pause | Compliant |

## Extra behavior (not in spec)

- The `gauge:` log line also carries `outcome=` and `took_ms=`. Helpful for SC-013 and documented in docs/voice.md. No spec change needed.
- The history row for `no_speech_to_compare` reads `(gauged; no speech yet to compare)`, which is how FR-040's "its result MUST say there was no speech to compare" shows. Fine as is.

## Code Review Guide

What a human reviewer should look at first, in order:

1. `src/voice/gauge.ts` `choose`: the scan from the loudest level down to the floor, `top + 1 + 2`, the floor `min(44, old)`, the clamp at 100 and `too_loud`. The test "the result clears every higher threshold" shows why the scan runs downward.
2. `src/voice/session.ts` `frame` → `listen` → `endGauge`: the gauge takes frames before the mute, viewer and server checks (FR-038). Then `startGauge` (drops the recording without a row), `setAvailable` (mic failure row) and `close`.
3. `src/voice/segmenter.ts` `take`: `peak`, the level the loudest tenth of frames reach, over speech up to the end of the last loud stretch (FR-040).
4. `src/voice/ui.ts`: `gaugeKey` (only Esc, q, Ctrl+C, ?, m and mute clicks act), the footer during a gauge, `sync`/`glided` (the marker glide and `T:` count), `gaugeRow` and `historyRows`.
5. `src/corgi_animation.ts` `writeGauge` and `tools/anim.ts`: the standalone clip, browser- and QML-safe.

Try it: `bun tools/anim.ts gauge`, and in `corgi voice` press `t` with music playing (docs/voice.md "Gauge the threshold").

## Deep Review Report

**Gate: PASS** after 1 fix round (fix commit b562b417), then the author's decisions on the three ambiguous findings (commit d1d3782a). Invocation: quality-gate, ship pipeline, autonomous. Details: specs/001-voice-dictation/review-findings.md.

### Review agents

| Agent | Found | Fixed | Remaining | Status |
|-------|-------|-------|-----------|--------|
| Correctness | 3 | 2 (d1d3782a) | 1 Notable | completed |
| Architecture & Idioms | 9 | 2 | 6 Minor deferred (1 reclassified from Important) + 1 Notable | completed |
| Security | 0 | 0 | 0 | completed |
| Production Readiness | 3 | 1 | 1 Minor deferred + 1 Notable (merged) | completed |
| Test Quality | 11 | 10 | 1 Notable | completed |
| Goal Alignment | - | - | - | skipped (no PR for this branch) |
| Re-review (fix round) | 2 | 2 | 0 | completed |
| CodeRabbit (external) | 0 | 0 | 0 | failed (`reauthentication_required`) |
| Copilot (external) | - | - | - | skipped (disabled in config) |
| Codex (external) | 1 | 1 (docs part) | 0 | completed; its +4 proposal rejected against FR-037; re-review of b562b417 clean |
| Test Suite (regression) | 0 | 0 | 0 | passed |
| **Total (after merge)** | **26** | **16** | **7 Minor deferred to the idea inbox + 3 Notable** | |

MVP: Test Quality (11 findings).

### Key fixes

1. Tests now pin FR-037's "every higher value" rule (non-monotonic clip), the floor giving way to a higher result, the delivered-only warning filter (FR-040), the live timings in the replay, dictation after a gauge (AS2), quitting mid-gauge, the loudest-so-far tick, the 37×14 minimum, the percentile index and `took_ms` on a fake clock (test-quality, b562b417). All 11 mutations that survived before now fail.
2. `gauge.choose` scans only from the loudest level down to the floor: same result in 1101 compared cases, worst case 85 ms → 2.4 ms (production-readiness, with the re-review's clamp at 0; b562b417).
3. The `choose` doc comment and docs/voice.md say one step (2) over the lowest value that, with every higher one, starts nothing (architecture, Codex, re-review; b562b417).
4. The status line names every current problem, the microphone first, so `t` never fails silently (FINDING-17, author's decision; d1d3782a).
5. The warning row reads `threshold 44 → 58 (gauged; music ≈ your speech, turn it down)` and fits 80 columns whole, three-digit thresholds included (FINDING-16, author's decision; d1d3782a).

### Author's decisions on the ambiguous findings

- FINDING-17 (`t` silent with two failures): fixed. The status line is derived from `session.mic_problem` and `session.server`: one problem reads as before; both read `<microphone problem>, and the Whisper server stopped: <microphone fix>; press f for a fresh server, or restart voice mode`, clipped like any row. Tests cover microphone only, server only and both (missing, busy, denied on macOS and Linux).
- FINDING-16 (warning cut at 80 columns): fixed with the shorter text above, plus a test that the whole row fits 80 columns.
- FINDING-15 (demo's own meter drawing) and the six behavior-neutral refactors FINDING-18 to FINDING-23: code left as is, collected in one idea-inbox entry, `voice-gauge-cleanup`.

### Remaining findings (all Minor, deferred)

- FINDING-15: the `anim gauge` demo draws its own meter and walks the corgi over it.
- FINDING-18 to FINDING-23: one source for the threshold, a shared frame constant, `loudest` computed once, a shared drop helper, the `gauge` field name, trimming gauges with the history.

All seven are in brainstorm/idea-inbox.md under `voice-gauge-cleanup`. None changes behavior.

### Post-fix spec coverage

No fix removed behavior. FR-037 to FR-042 were verified after d1d3782a; FR-038's corner case is closed and FR-022's "the voice UI shows the reason" still holds. Compliance: 100% (28/28).

### Test results (final code, d1d3782a)

- `bun format.ts` / `--check`: pass
- `bun typecheck.ts`: pass
- `bun test src`: 3524 pass, 0 fail (3530 tests across 351 files). The first run of this round had 1 failure outside voice code, `src/hook_sender.test.ts` "a reply whose status line comes in pieces delivers the event once" (2 s timeout under load); it passes alone (9/9), and the full rerun was clean.
- `bun build.ts --test`: pass
- `bun integration.ts --jobs 1 voice voice_bridge`: 27 pass, 0 fail (run on the committed source; only ui.test.ts changed after it)

Earlier, on b562b417: `bun test src` 3522 pass, 0 fail (3528 tests); integration 27 pass.
