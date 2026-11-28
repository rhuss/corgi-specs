# Deep Review Findings

**Date:** 2026-11-11
**Branch:** 001-voice-dictation
**Scope:** commit 31299099 (threshold gauge extension), parent e770923a
**Rounds:** 1 fix round, whose re-review found one more Minor issue, fixed in the same round (fix commit b562b417); then the author's decisions on the three ambiguous findings (commit d1d3782a)
**Gate Outcome:** PASS
**Invocation:** quality-gate (ship pipeline, autonomous)

The deep reviews of the whole voice feature (2026-10-26) and of the post-roll extension (22079752, gate PASS) still stand for code this commit does not touch.

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 6 | 5 | 0 (1 reclassified to Minor, see FINDING-15) |
| Minor | 17 (+1 reclassified) | 11 | 7 (deferred by the author to the idea inbox) |
| Notable | 3 | - | 3 |
| **Total** | **26** | **16** | **7 Minor + 3 Notable** |

Counts are after merging duplicates: 30 raw findings (27 from the internal agents and Codex in the first pass, 2 in the re-review, 1 overlap in the docs) became 26.

**Agents completed:** 5/5 internal (Goal Alignment skipped: no PR for this branch), plus Codex (initial review, and a re-review of fix commit b562b417 with no findings) and one focused re-review agent.
**External tools:** CodeRabbit failed (`reauthentication_required`; `coderabbit auth login` needs an interactive session). Copilot is disabled in `deep-review-config.yml` and not installed.

## Findings

### FINDING-1 (Important, fixed in round 1): User Story 8 AS2 "speech is dictated as before" was untested
- **Confidence:** 90
- **File:** src/voice/session.test.ts (gauge test "a gauge listens 10 s ...")
- **Category:** test-quality
- **Source:** test-quality agent

**What is wrong:** AS2 says that after a gauge the same music starts nothing and speech above the new threshold is dictated as before. Only the music half was asserted (`expect(s.history).toEqual([])`). In a mutation run, adding `this.muted = true` or `this.viewer = false` to `endGauge` stopped dictation for good and still passed all voice tests.

**Why this matters:** an empty history also passes when voice mode has stopped listening.

**How it was resolved:** the test now speaks after the gauge and asserts the text is delivered and voice mode is not muted. Both mutations now fail it.

### FINDING-2 (Important, fixed in round 1): FR-037's "and every higher value" rule was untested
- **Confidence:** 90
- **File:** src/voice/gauge.test.ts
- **Category:** test-quality
- **Source:** test-quality agent

**What is wrong:** every fixture started utterances at every threshold up to a point and at none above it, so an upward scan (stop at the first value that starts nothing) passed all tests. Non-monotonic audio exists. In a clip with a short click at 50.5 and two notes at 70.5, a low threshold opens the utterance early, the short note no longer resets the pause, and the utterance ends with too little speech. That clip starts utterances only at 51 to 70.

**Why this matters:** under the upward scan the gauge returns 44, a threshold at which that audio does start utterances. This is the core rule behind SC-014.

**How it was resolved:** a new test pins the clip's band (50 no, 51 and 70 yes, 71 no) and the result 73. The upward-scan mutant now fails.

### FINDING-3 (Important, fixed in round 1): FR-040's "delivered" filter was untested
- **Confidence:** 85
- **File:** src/voice/session.test.ts, src/voice/session.ts:270
- **Category:** test-quality
- **Source:** test-quality agent

**What is wrong:** failed, dropped and backlog utterances also carry a `peak`, but the only warning test had only delivered utterances, so removing `u.status === "delivered"` survived.

**Why this matters:** quiet utterances that Whisper heard as nothing would trigger false "turn the music down" warnings.

**How it was resolved:** new test "only delivered utterances count against a gauge's result": one loud delivered utterance, two quiet ones Whisper returns empty, gauge at 58, outcome `applied`.

### FINDING-4 (Important, fixed in round 1): the floor min(44, old) was tested only against silence
- **Confidence:** 80
- **File:** src/voice/gauge.test.ts
- **Category:** test-quality
- **Source:** test-quality agent

**What is wrong:** with silence the computed value sits below both bounds, so a mutant that applied the floor whenever the result was under 44 survived. Under that mutant, a user at threshold 30 gauging music at about 35 kept 30 and the music started utterances.

**How it was resolved:** new test: old 30, tone at 35.5, result 38.

### FINDING-5 (Important, fixed in round 1): the session's use of the live timings was untested
- **Confidence:** 75
- **File:** src/voice/session.test.ts, src/voice/session.ts:267
- **Category:** test-quality
- **Source:** test-quality agent

**What is wrong:** all session gauge tests fed a steady tone, which gives the same result under any timing, so passing `default_timing` instead of `segmenter.timing` survived.

**How it was resolved:** new test sets `min_speech` to 1 s live and gauges `music(10, 7)`. The result is 61, where the helper's timings alone give 63 and the defaults 81.

### FINDING-6 (Minor, fixed): the tick's "loudest so far" was untested
- **Source:** test-quality agent. **File:** src/voice/ui.test.ts
- **Resolution:** new UI test feeds 1 s at 70.5 and then 2 s at 50.5. It asserts `gauge.loudest` and the tick at cell 14. Two mutations that made the tick follow the current level now fail.

### FINDING-7 (Minor, fixed): the voice UI's true minimum size (37×14) was untested
- **Source:** test-quality agent. **File:** src/voice/ui.test.ts
- **Resolution:** new test draws at 37×14 with a notice on the first history row and asserts the countdown, then `threshold 44 → 64`.

### FINDING-8 (Minor, fixed): the peak's 90th-percentile index was not pinned
- **Source:** test-quality agent. **File:** src/voice/segmenter.test.ts
- **Resolution:** added the 9-of-100 loud frames case next to the 10-of-100 one. An off-by-one index now fails.

### FINDING-9 (Minor, fixed): `took_ms` assertion could never fail; SC-013 unchecked
- **Source:** test-quality agent. **File:** src/voice/session.test.ts
- **Resolution:** the gauge test runs on a fake clock that advances 20 ms per frame. It asserts `took_ms` is exactly 10000 in the row and in the `gauge:` log line.

### FINDING-10 (Minor, fixed): quitting during a gauge was untested
- **Source:** test-quality agent. **File:** src/voice/session.test.ts
- **Resolution:** new test closes the session 4 s into a gauge and feeds 6 s more. It asserts there is no gauge, no row, the threshold is 44 and there is no `gauge:` line.

### FINDING-11 (Minor, fixed): `gauge.choose` doc comment off by one
- **Source:** architecture agent. **File:** src/voice/gauge.ts:19-21
- **Resolution:** the comment said "one key step above the highest at which frames start an utterance" (top + 2), but the code and FR-037 give top + 3. It now reads "one key step above the lowest at which frames, and every higher one, start no utterance".

### FINDING-12 (Minor, fixed): docs said the gauge adds "two steps"
- **Source:** architecture agent, also Codex [P2], and the re-review agent. **File:** docs/voice.md
- **Resolution:** the text now reads "one step (2) over the lowest value at which those 10 seconds, and every higher value, would start no utterance". Codex proposed changing the code to `top + 5` (two key steps of 2). That was rejected: FR-037 says "plus 2 (one key step)", and the code matches it.

**External tool analysis (Codex):**
> The lowest integer threshold that starts no utterance is `top + 1`, and each manual threshold step is 2 points (`level.step`). Two steps above that boundary would be `top + 5`, but this expression sets `top + 3`, leaving only one step of headroom.

### FINDING-13 (Minor, fixed): `choose` blocked the frame callback up to ~85 ms
- **Source:** production-readiness agent (the correctness agent and stage 1 measured the same). **File:** src/voice/gauge.ts
- **What was wrong:** a quiet room never starts an utterance, so all 101 thresholds were replayed synchronously, 500 frames each. That stalls the 20 Hz repaint and shifts pending timers, such as a delivery's 2 s bound, by the same amount.
- **Resolution:** the scan starts at `ceil(loudest)`, since nothing is loud above the loudest frame, and stops at `max(0, floor - 2)`, where the floor decides the result anyway. A comparison against the full scan over 1101 cases found no differences. Silence now takes 2.4 ms instead of 85 ms.

### FINDING-14 (Minor, found by the re-review, fixed in the same round): bounded scan went below 0
- **Source:** re-review agent. **File:** src/voice/gauge.ts
- **What was wrong:** the first version of FINDING-13's fix stopped at `floor - 2`. With an old threshold of 0 or 1 that replays the off-scale thresholds -1 and -2 and returns 0 or 1, where the full scan returns 2 (28 of 1101 cases).
- **Resolution:** the bound is clamped to 0. A regression test checks old 0 and 1 against silence (both give 2).

### FINDING-15 (reported Important, reclassified Minor, deferred by the author): the standalone gauge clip duplicates the UI's meter
- **Confidence:** 80
- **File:** src/corgi_animation.ts:1062-1166 with src/voice/ui.ts (meter drawing)
- **Category:** architecture
- **Source:** architecture agent

**What is wrong:** `writeGauge` re-implements the meter: braille fills, gradient, marker and tick cells, glide stepping and countdown. Its one-row clip walks the corgi over the meter cells, where the UI draws it on the row underneath.

**Why reclassified:** only the developer preview (`bun tools/anim.ts gauge`) differs. FR-041 and AS6 ask that the animation plays on its own like Corgi's other animations, and it does. No user-facing behavior is wrong. Sharing the drawing is a refactor across the browser- and QML-safe module and the voice UI, which is a design call.

**Author's decision:** code left as is; recorded with the six refactors below in brainstorm/idea-inbox.md as `voice-gauge-cleanup` (a meter-row helper in corgi_animation.ts shared by `VoiceUi.draw` and a two-row `writeGauge`).

### FINDING-16 (Minor, fixed in d1d3782a by the author's decision): the warning row was cut off at 80 columns
- **Confidence:** 80
- **File:** src/voice/ui.ts:312-313
- **Category:** correctness
- **Source:** correctness agent

**What is wrong:** a history label gets `cols - 2 - x` cells, which is 66 at 80 columns. The `applied_quiet_speech` label is 79 characters, so it shows `... (gauged; your speech was mostly quieter, turn t…` and the advice to turn the music down is lost. At the 37-column minimum every gauge label is cut after `(gau…`.

**How it was resolved:** the label is now `threshold 44 → 58 (gauged; music ≈ your speech, turn it down)` (63 cells at most, with `100 → 100`; the room at 80 columns is 66). A UI test draws both widths at 80 columns and checks the whole row shows, with no ellipsis. docs/voice.md only paraphrases the warning and needed no change.

### FINDING-17 (Minor, fixed in d1d3782a by the author's decision): `t` was silent when the microphone and the server were both down
- **Confidence:** 70
- **File:** src/voice/ui.ts:735-737, src/voice/session.ts:145-147
- **Category:** correctness
- **Source:** correctness agent (also the stage 1 FR-038 note)

**What is wrong:** `t` drops the `MicProblem` that `startGauge()` returns and relies on the status line. That line follows `session.unavailable`, where `server_down` outranks the microphone. So with both down, `t` does nothing visible and the screen points at `f`, which does not help a gauge.

**How it was resolved:** `problem()` now builds the status line from the problem states (`session.mic_problem`, a new getter, and `session.server`), not from one ranked value. A single problem reads as before. Both together read `<microphone problem>, and the Whisper server stopped: <microphone fix>; press f for a fresh server, or restart voice mode`, microphone first because it is why `t` starts nothing, clipped like any row (at 80 columns both are still named). A UI test covers microphone only, server only and both (missing, busy, denied on macOS and Linux), and that `t` starts nothing then. This closes the FR-038 gap: compliance is 100%.

### FINDING-18 (Minor, deferred by the author to `voice-gauge-cleanup`): two sources of truth for the threshold
- **Source:** architecture agent. **File:** src/voice/ui.ts:376-402, 464, 769-773
- **Description:** `VoiceUi.threshold` and `Segmenter.percent` are both written. The UI catches up through `sync()`, which `draw()` and `key()` must call first, and filters outcomes by name (`too_loud`, `mic_failed`) where `g.threshold !== g.old` would do.
- **Recommended resolution:** read the threshold from the session (a getter over `segmenter.percent`), and start a glide only when the threshold changed.

### FINDING-19 (Minor, deferred by the author to `voice-gauge-cleanup`): the 20 ms frame length is spelled out in four places
- **Source:** architecture agent. **Files:** src/voice/segmenter.ts (`frame_ms`), src/voice/gauge.ts (`* 50`), src/voice/ui.ts (`* 20`, frames per second)
- **Recommended resolution:** export `frame_ms` and derive `listen_frames` from it, with `secondsLeft`/`elapsedMs` helpers in gauge.ts.

### FINDING-20 (Minor, deferred by the author to `voice-gauge-cleanup`): `loudest` computed twice; `choose`'s `"applied"` outcome always replaced
- **Source:** architecture agent. **Files:** src/voice/gauge.ts:22-35, src/voice/session.ts:262-271
- **Recommended resolution:** take `loudest` from the session's running value, and have `choose` return the threshold or null for too loud.

### FINDING-21 (Minor, deferred by the author to `voice-gauge-cleanup`): the "drop the recording" sequence is repeated
- **Source:** architecture agent. **File:** src/voice/session.ts:239-245 and 453-457
- **Recommended resolution:** a private `dropRecording()` used by `startGauge` and `availability`.

### FINDING-22 (Minor, deferred by the author to `voice-gauge-cleanup`): module `gauge` and field `gauge` share a name
- **Source:** architecture agent. **Files:** src/voice/session.ts, src/voice/ui.ts
- **Recommended resolution:** rename the field (for example `gauging`); AGENTS.md fixes the namespace name.

### FINDING-23 (Minor, deferred by the author to `voice-gauge-cleanup`): `session.gauges` is not trimmed with the history
- **Source:** production-readiness agent. **File:** src/voice/session.ts:107, 277
- **Description:** history keeps 500 entries; gauge rows are never dropped. Each gauge needs 10 s of listening, so memory is no concern. Old gauge rows stack above the oldest kept utterance.
- **Recommended resolution:** trim gauges older than `history[0].captured_at`, and track the last seen gauge in `VoiceUi` by time rather than index.

## Notable Observations

### NOTABLE-1
- **File:** src/voice/session.ts:239-256
- **Category:** architecture / production-readiness
- **Source:** architecture agent, production-readiness agent
- **Description:** with `--verbose`, voice.log gets no line when a gauge starts or is cancelled, nor for the utterance a starting gauge drops.
- **Rationale:** a lost sentence cannot be traced to a gauge from the log. FR-042 asks only for finished or failed gauges, so this meets the spec.

### NOTABLE-2
- **File:** src/voice/ui.ts:394-417
- **Category:** correctness
- **Source:** correctness agent
- **Description:** a gauge that ends under the help overlay plays its glide and count-up hidden.
- **Rationale:** FR-041's animation is lost in that case. The threshold and row are right.

### NOTABLE-3
- **File:** src/corgi_animation.test.ts:701, 714
- **Category:** test-quality
- **Source:** test-quality agent
- **Description:** two assertions recompute the demo's own formulas (`floor(loudest) + 3`, the clip duration).
- **Rationale:** they would follow a wrong formula. The other assertions in those tests are concrete, and only the demo is affected.

## Post-Fix Spec Coverage

No fix removed code paths: the scan was narrowed (the comparison shows the same results) and the status line gained the combined case. Spot check of the gauge requirements after d1d3782a:

| Requirement | Implementation | Status |
|-------------|---------------|--------|
| FR-037 choice | gauge.ts `choose` (bounded scan, +1 +2, floor, clamp) | ✓ |
| FR-038 keys and states | session.ts `frame`/`startGauge`/`cancelGauge`/`setAvailable`/`close`, ui.ts `gaugeKey`, `problem()` naming every problem | ✓ |
| FR-039 session only | no settings write | ✓ |
| FR-040 warning | gauge.ts `warn`, segmenter `peak`, session delivered filter | ✓ |
| FR-041 animation | ui.ts draw, corgi_animation.ts `writeGauge`, tools/anim.ts | ✓ |
| FR-042 row and log | ui.ts `gaugeRow`, session.ts `endGauge` | ✓ |

All spec requirements verified after the fix loop and the author's decisions. Compliance: 100% (28/28).

## Test Suite Results

| Round | Command | Exit | Failures | Status |
|-------|---------|------|----------|--------|
| baseline | `bun format.ts --check`, `bun typecheck.ts` | 0 | 0 | passed |
| 1 (b562b417) | `bun format.ts --check`, `bun typecheck.ts` | 0 | 0 | passed |
| 1 (b562b417) | `bun test src` | 0 | 0 | 3522 pass, 0 fail (3528 tests, 351 files) |
| 1 (b562b417) | `bun build.ts --test` | 0 | 0 | passed |
| 1 (b562b417) | `bun integration.ts --jobs 1 voice voice_bridge` | 0 | 0 | 27 pass |
| decisions (d1d3782a) | `bun format.ts --check`, `bun typecheck.ts` | 0 | 0 | passed |
| decisions (d1d3782a) | `bun test src` | 0 | 0 | 3524 pass, 0 fail (3530 tests, 351 files); a first run had 1 load flake in src/hook_sender.test.ts, which passes alone (9/9) |
| decisions (d1d3782a) | `bun build.ts --test` | 0 | 0 | passed |
| decisions (d1d3782a) | `bun integration.ts --jobs 1 voice voice_bridge` | 0 | 0 | 27 pass |

Mutation check (b562b417): 11 of 11 mutations that survived before the round now fail a test.

## Remaining Findings

No Critical or Important findings remain. The author decided the three ambiguous ones: FINDING-16 and FINDING-17 are fixed in d1d3782a; FINDING-15 and the six behavior-neutral refactors (FINDING-18 to FINDING-23) are deferred, collected in brainstorm/idea-inbox.md as `voice-gauge-cleanup`.
