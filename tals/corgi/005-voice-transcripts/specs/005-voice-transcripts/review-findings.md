# Code Review: Voice Transcript Recording

**Spec:** specs/005-voice-transcripts/spec.md (FR-014, FR-018, FR-025, FR-026 reworded per the user's decisions)
**Branch:** 005-voice-transcripts (stacked on 001-voice-dictation)
**Diff reviewed:** `git diff 644b306..HEAD` (644b306 is the tip of 001-voice-dictation)
**Date:** 2026-11-02
**Reviewer:** Claude (speckit-spex-gates-review-code, deep review enabled)
**Commits from the review:** d239d14 `voice: apply review findings`, e5c8987 `voice: apply review decisions`

## Compliance Summary

**Overall Score: 100% (48 of 48 functional requirements compliant)**

| Area | Result |
|------|--------|
| Recording lifecycle (FR-001 to FR-007) | 9/9 |
| What gets written (FR-008 to FR-011) | 5/5 |
| Muted recording (FR-012 to FR-015a) | 5/5 |
| Contribution separation (FR-016 to FR-019) | 4/4 |
| Files and location (FR-020 to FR-025) | 6/6 |
| Recording timing (FR-026 to FR-029a) | 5/5 |
| Reading view (FR-030 to FR-037) | 8/8 |
| Settings and flags (FR-038 to FR-039a) | 3/3 |
| Scope boundaries (FR-040 to FR-042) | 3/3 |

Spec-declared constants: the spec has no `## Constants` section, so that check was skipped.

### Changes since the first review (user decisions)

- **FR-018:** a resume breaks by speaking time. `Recorder.pause` stores `paused_at`, `resume` calls `turns.breakAt(paused_at)`, and the first passage whose speech began at or after that moment starts a contribution. A passage said before the pause and written after the resume continues the earlier contribution (src/voice/turns.ts, src/voice/recorder.ts). Tests: turns.test.ts, recorder.test.ts.
- **FR-014:** a recorded passage whose typing got no answer in time keeps the recorded mark with "no answer in time; may have been typed" and the label `TEXT · recorded (…)`, never "not typed" (src/voice/session.ts `maybe_typed`, src/voice/ui.ts). Docs, contract and data model updated. Tests: session.test.ts, ui.test.ts.
- **FR-025:** narrowed in the spec to newly created files; an existing file keeps its permissions. docs/voice.md and the contract say so. No code change.
- **FR-026:** a recording `silence` changed in the window that reaches `pause_break` adds a history notice (src/voice/tuning.ts `warn`, wired to `recorder.notice` in main.ts). Test: tuning.test.ts.

### Extra behaviour not in the spec

- `Recorder.start` refuses a file that a stopping recording is still finishing (src/voice/recorder.ts). Helpful: two writers would get the blank lines wrong.
- Home and End keys were added to the shared key parser (src/terminal_keys.ts); signin.ts ignores the new kinds. No viewer change (FR-040 holds).
- Speech that begins while muted or without a viewer stays untyped if that changes before it ends (mirrors FR-012/FR-015; documented in docs/voice.md and data-model.md).

## Code Review Guide

Where to look, in reading order:

1. **src/voice/segmenter.ts**: each segment carries `speech_start`, `speech_end` (pre-roll and trailing quiet excluded), `capped`, `cut_at` and `continues`. `setCap` lowers the cut for recordings.
2. **src/voice/turns.ts**: contribution rules (FR-016 to FR-018). A list of pending break times implements start and resume breaks by speaking time; a passage skips the pause rule only when it starts exactly at the last written passage's `cut_at`.
3. **src/voice/transcript.ts**: name resolution (FR-021), append-only writer with the blank-line rules (FR-010, FR-020), fsync per passage (FR-010a), modes 0600/0700 for new files and folders (FR-025).
4. **src/voice/recorder.ts**: recording states running, paused, stopping, closed; a passage is claimed when its speech ends (FR-004a) and a stopping recording keeps its own passages (FR-004b); the 10 s bounded wait (FR-004); a failed close is reported.
5. **src/voice/tuning.ts**: dictation and recording value sets, what stop restores (FR-028 to FR-029a), the in-window FR-026 warning.
6. **src/voice/session.ts**: recording keeps listening while muted or without a viewer; `untyped` (a union with one label table) says why a passage is not typed; `maybe_typed` marks a typing timeout; backlog never drops a recorded passage (FR-015a); the link is checked when typing.
7. **src/voice/ui.ts** and **src/voice/reading.ts**: filename prompt (UTF-8 decoding, cached hint), REC indicator, footer keys, reading view with follow, scroll and "N new below"; `+`/`-` step from the threshold in effect.
8. **src/voice/main.ts**: wiring, `--transcripts`, the single `resolveName`, `quitter` (quit waits for the transcript, a second quit ends the wait, late passages go to stderr), signal path closing the transcript first.

Risky areas for a human reviewer: the interaction of mute, viewer loss and link loss with recorded passages (session.ts), contribution breaks around cuts and resumes (turns.ts), and the quit and signal paths (main.ts, ui.ts `run`).

## Deep Review Report

**Rounds:** first review with 3 fix rounds (d239d14), then the user's decisions plus 3 more focused rounds (e5c8987)
**Gate Outcome:** PASS (0 Critical, 0 Important remaining)
**Invocation:** quality-gate (ship pipeline, ask=smart)

### Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 15 | 15 | 0 |
| Minor | 21 | 20 | 1 |
| Notable | 4 | 1 | 3 |
| **Total** | **40** | **36** | **4** |

"Fixed" includes the two Important findings and the FR-025 Minor that were settled by the user's decisions.

### Agents and tools

| Agent | Found | Fixed | Remaining | Status |
|-------|-------|-------|-----------|--------|
| Correctness | 3 | 3 | 0 | completed |
| Architecture & Idioms | 9 | 9 | 0 (1 Notable resolved) | completed |
| Security | 3 | 2 | 0 (+1 Notable) | completed |
| Production Readiness | 6 | 4 | 0 (+2 Notable) | completed |
| Test Quality | 7 | 7 | 0 | completed |
| Fix-round re-review agents (2) | 3 | 3 | 0 | completed |
| Goal Alignment | 0 | 0 | 0 | skipped (no PR for the branch) |
| CodeRabbit (external) | 1 | 1 | 0 | completed (6 runs; the last 4 found nothing; last run on 3db1097, base 644b306) |
| Copilot (external) | 0 | 0 | 0 | skipped (disabled in config) |
| Codex (external) | 12 | 11 | 1 | completed (6 runs; last run on 3db1097, base 001-voice-dictation = 644b306) |
| Test suite (regression) | 0 | 0 | 0 | passed (only the 13 known failures) |

Counts in this table are before deduplication; the summary table is after. 3db1097 was the first version of the decisions commit; e5c8987 amends it with the fix for finding 23 (one condition plus its test), which the external tools did not see again.

### Fixed in d239d14 (first review)

| # | Severity | Finding | Source |
|---|----------|---------|--------|
| 1 | Important | Speech begun while muted was typed in full after an unmute | codex |
| 2 | Important | A dropped continuation after a cut disabled the pause rule (FR-016) | correctness, codex |
| 3 | Important | Round 1 regression: a continuation whose head was dropped skipped the pause rule | re-review, codex |
| 4 | Important | Filename prompt mangled UTF-8 names | codex, stage 1 |
| 5 | Important | Reading view cut off words wider than a line (CJK) | codex |
| 6 | Important | "Not typed" reason was display text read back as state | architecture |
| 7 | Important | Signal during "Finishing transcript…" tore the UI down twice | codex |
| 8 | Important | Reading-view scroll test never checked the down keys | test quality |
| 9 | Important | No test for recording values in the window | test quality |
| 10 | Important | Quit path untested; extracted to `quitter`/`lateMessage` | test quality |
| 11 to 18 | Minor | Unguarded close, link checked at speech end, signal path, per-frame `existsSync`, write-failure log path, control characters in paths, `discard` touching deliveries, `untyped` naming | various |

### Fixed in e5c8987 (decisions and follow-up)

| # | Severity | File | Finding | Source |
|---|----------|------|---------|--------|
| 19 | Important | src/voice/turns.ts, recorder.ts | Resume break taken by a late pre-pause passage; now by speaking time (decision 1, FR-018 reworded) | codex |
| 20 | Important | src/voice/session.ts, ui.ts | Typing timeout of a recorded passage said "not typed" (decision 2, FR-014 reworded) | codex |
| 21 | Important | src/voice/turns.ts, segmenter.ts | A continuation of another, unwritten cut inherited the last written cut; continuity now needs `speech_start === cut_at` | codex |
| 22 | Important | src/voice/ui.ts | `+` right after Enter (same read) stepped from the stale dictation threshold | codex |
| 23 | Important | src/voice/session.ts | Speech begun with no viewer was typed in full when a viewer attached | codex |
| 24 | Minor | specs (FR-025), docs/voice.md | Existing files keep their permissions; decided and documented, no code change (decision 3) | security |
| 25 | Minor | src/voice/tuning.ts | FR-026 notice now also for in-window silence changes | stage 1 |
| 26 | Minor | src/voice/recorder.ts | Unused change listener removed | architecture |
| 27 | Minor | src/voice/recorder.ts | No-op rollback of a failed write removed | architecture |
| 28 | Minor | src/voice/ui.ts, main.ts, settings.ts | One `resolveName` and one `home()` instead of two resolutions | architecture |
| 29 | Minor | src/voice/recorder.ts, ui.ts | `Recording.started_at`, redundant reset and `export { clock }` removed | architecture |
| 30 | Minor | src/voice/recorder.test.ts | Fixture now has pre-roll; a test shows gaps and block times ignore it | test quality |
| 31 | Minor | src/voice/main.test.ts, session.test.ts | `--ssh` test renamed to what it checks; new session test that nothing about a recording reaches the runtime | test quality |
| 32 | Minor | src/voice/session.test.ts | Test for a muted passage cut by pause or stop | test quality |
| 33 | Minor | src/voice/ui.test.ts | UI tests close their recorders and use the system temp folder | test quality |
| 34 | Minor | src/voice/ui.ts | `r` could not pause or resume without the start options; footer advertised it | re-review |
| 35 | Minor | docs/voice.md | History table lacked the FR-026 row; resume bullet now says "after you paused" | re-review |

data-model.md now matches the code (Notable resolved): `untyped`, `maybe_typed`, `cut_at`, `continues`, the Turns break list, the full Recording fields and every state transition.

### Remaining findings

No Critical or Important findings remain.

#### Minor (open, needs a layout decision)

- **src/voice/ui.ts:417**: the `● REC` / `⏸ paused` indicator lives in the Mode row, which narrow windows leave out (about 40 columns) or clip (60 to 64 columns), so a running recording has no visible mark there. FR-005 places it in the Mode row, and `MUTED` has the same limit today, so this is a layout question, not a spec deviation: keep it as specified, or also show it somewhere that always fits (title row or footer). Source: codex (P2, triaged to Minor because FR-005 is met and the limit predates this feature).

#### Notable observations (no action in this PR)

- src/voice/transcript.ts:22: the `..` check is lexical; a symlink inside the transcript folder can point elsewhere. Matches the spec's wording.
- src/voice/session.ts: recorded passages bypass the backlog limit (FR-015a), so a slow Whisper can fall far behind during a long call with no visible indicator.
- src/voice/transcript.ts: write and fsync are synchronous on the event loop; fine on local disks, a stall risk on network folders.

### Test suite results

| Point | Command | Result |
|-------|---------|--------|
| baseline (e3a06f2) | `bun typecheck.ts`, `bun test src` | typecheck clean; 2657 pass, 13 fail (known) |
| d239d14 | same | typecheck clean; 2669 pass, 13 fail (known) |
| e5c8987 (final) | same | typecheck clean; 2680 pass, 6 skip, 13 fail (known: pane picks, plain links, discovery install probe, PR URL) |

### Post-fix spec coverage

Code removed in the fix rounds (the recorder's change listener, the failed-write rollback, `started_at`, `last_capped`) did not implement any requirement. All 48 functional requirements remain implemented and were rechecked against the reworded FR-014, FR-018, FR-025 and FR-026.
