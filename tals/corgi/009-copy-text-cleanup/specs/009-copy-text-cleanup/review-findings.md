# Deep Review Findings

**Date:** 2026-11-13
**Branch:** 009-copy-text-cleanup
**Rounds:** 2
**Gate Outcome:** PASS
**Invocation:** quality-gate (ship pipeline)
**Stage 1 spec compliance:** 96%
**Fix commit:** c6259fc3 (on top of 14d6fe73)

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 10 | 10 | 0 |
| Minor | 17 | 9 | 8 |
| Notable | 7 | - | 7 |

**Agents completed:** 5/5 internal (Goal Alignment skipped: no PR) + CodeRabbit + Codex (Copilot disabled in config). cc-review not detected; built-in review used.

## Important findings (all fixed)

### FINDING-1: FR-007 joins complete paths at an exact fit
- **Source:** correctness, CodeRabbit, Codex, test-quality
- **File:** src/copy_cleanup.ts (flatten)
- **What was wrong:** a row ending exactly at the wrap column on a token containing `/` was always joined with no space unless the next row started with `-`. `cp -r a.txt /tmp/dir` + `&& ls` became `/tmp/dir&& ls`; `cp -r ./src/assets/` + `/var/www/html` fused two paths; `tar ... /tmp` + `extra` became `/tmpextra`.
- **Resolution (round 1, 2):** a new `splits()` also requires that the rejoined token is wider than a row (a greedy harness moves a token that fits down whole), that the next word is not a flag or shell operator, and that it is not a new path after a token ending in `/` (except a scheme separator `:/`, `://`). Fixtures: exact_fit_path_then_and, exact_fit_path_then_word, exact_fit_two_paths, exact_fit_length_boundary, url_split_at_scheme, url_then_pipe.

### FINDING-2: a token split over 3+ rows broke at the middle row
- **Source:** CodeRabbit
- **Resolution:** `flatten` carries the split token across rows. Fixtures: url_three_rows, url_slashless_middle_row.

### FINDING-3: a short command over an over-wide output line flattened
- **Source:** security
- **What was wrong:** `rm -rf ./node_modules` above a 72-char path (60-col pane) flattened into one `rm -rf` with an extra target, because an over-wide word "never fits".
- **Resolution:** `isWrap` returns false when the next word plus its indent is wider than the wrap column, and for any row the terminal soft-wrapped (this also removes the `end % width` inconsistency). Fixture: documents/command_then_long_path.

### FINDING-4 to FINDING-10: test gaps (test-quality, re-review)
- Calibration test re-implemented `isWrap` and never checked documents: now calls `isWrap(s, i, margin)` and asserts no document flattens.
- No 4-row wrapped command fixture: documents/four_row_wrap.
- Data guard never decided an end-to-end outcome: documents/command_then_mapping, documents/backslash_then_mapping.
- No reverse-drag test: controller test asserts the snapshot starts at the reading-order first cell.
- Triple-click under with_modifier/off and single-line trim untested: added; plus cleanup-failure fallback on triple-click.
- FR-018 double-click drag over multi-line text untested: added.
- Soft-wrap and length-boundary rules unpinned (mutation-tested): added assertions; four mutations now each fail a test.

## Minor findings fixed
- Escaped trailing backslash (`\\`) counted as continuation (security): odd-run check.
- selectionSnapshot rejected a soft-wrapped first line starting near a full row's end (correctness, production): accepts a row-reaching prefix; `full` uses the trimmed row (re-review).
- No exception guard on the copy path (production): `cleaned()` falls back to the raw selection.
- Duplicated values list, indent helper, column-0 snapshot and copy flow (architecture): `copyCleanup.values`, `indentWidth`, `fromColumnZero`, one `cleaned()` helper.
- `Gesture` name clash with the controller's click-series type (architecture): renamed `Trigger`.
- `fromColumn` built strings per code point (architecture): uses `codepointWidth`; magic 16 named.

## Remaining findings (Minor, need a human decision)

1. **Carried token ending exactly at a row edge** (CodeRabbit major, Codex P2, re-review Minor). src/copy_cleanup.ts:197-218. When a path split over rows ends with a chunk that exactly fills its row, the next row's plain argument is glued on (`cat /aaa…` / `bbb…` / `extra`). This is indistinguishable on screen from a URL continuing over 3+ rows; inserting a space would break every such URL. Same behavior as before the fix. Accepted as a heuristic limit; human to confirm.
2. **Fixture corpus is synthesized, not recorded** (test-quality). src/fixtures/copy_cleanup/README.md. SC-001/FR-003a ask for recorded harness output; fixtures follow Claude Code's greedy layout by hand. `wrap_margin = 0` is calibrated against them only.
3. **Spec text lags the code** (re-review Notable). FR-003a does not mention the soft-wrap and over-wide-word exclusions; FR-007's first sentence (MUST join on `/`) contradicts its last sentence and now the code. Spec evolution candidate.
4. **Scenario 1.4 vs FR-010** (correctness Notable): a single-line `$ cmd` keeps its prompt (FR-010 wins). Spec wording.
5. **A row stopping short of the wrap column on a `/` token** gets a space (security Notable); fails safe only if harnesses wrap at the edge.
6. **SC-003 manual Ghostty Alt/Ctrl-drag check** not done.
7. `Result.kind` is unused in production (architecture Notable).
8. Snapshot inputs are re-derived from rendered text; a native selection op returning start pin and row indent would be sturdier (production Notable).

## Test Suite Results

| Round | Command | Result |
|-------|---------|--------|
| 1 | `bun test src` | 3614 pass, 6 skip, 0 fail |
| 2 | `bun test src/controller.test.ts src/copy_cleanup.test.ts src/corgi_setup.test.ts src/preferences.test.ts` | 344 pass, 0 fail |
| 1, 2 | `bun typecheck.ts` (includes format check) | pass |

## Post-Fix Spec Coverage

No requirement was removed. FR-001 to FR-021 still have code paths in src/copy_cleanup.ts and src/controller.ts; FR-003a and FR-007 are implemented more strictly than their text (item 3 above).
