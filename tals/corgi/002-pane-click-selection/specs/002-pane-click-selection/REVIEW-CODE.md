# Code Review: Pane Click Selection

**Spec:** specs/002-pane-click-selection/spec.md (+ contracts/viewer-pick.md)
**Commit reviewed:** 26aa7e2 (fixes amended, now edb338a)
**Date:** 2026-10-28
**Reviewer:** Claude (speckit-spex-gates-review-code, deep review enabled)

## Compliance Summary

**Overall Score: 100%**

- Functional Requirements: 18/18 (FR-001 to FR-017, FR-008a)
- Edge Cases: 12/12
- Contract (viewer.pick): compliant
- Spec-declared constants: none (no `## Constants` section)

## Functional Requirements

| FR | Implementation | Status |
|----|----------------|--------|
| FR-001 click series, Shift counts, Ctrl/Alt end | controller.ts `countClick`, press reset in `mouse()` | Compliant |
| FR-002 300 ms window shared with link delay | `double_click_ms`, `pending_open.due` | Compliant |
| FR-003 select on 2nd press, copy on release, one confirmation | `startGesture` / `finishGesture` / `copyText` | Compliant |
| FR-004 boundary set minus `:` | terminal.zig `word_boundaries` | Compliant |
| FR-005 trailing `. : ! ?` trimmed, highlight equals copy | `trimWord` | Compliant |
| FR-006 soft wraps yes, hard ends no | Ghostty `selectWord` | Compliant |
| FR-007 logical line, prompt boundary | `pickLine` via `selectLine` | Compliant |
| FR-008 resolved on daemon terminal at viewer offset | `viewer.pick`, `Terminal.pick(offset)` | Compliant |
| FR-008a match check before highlight/copy | mirror `shows` / `pinnedMatches` | Compliant |
| FR-009 plain link click opens after window; Ctrl immediate; sidebar unchanged | `pending_open`, `expireInput` | Compliant |
| FR-010 link target and full range from daemon | `linkAt` / `linkIn` | Compliant |
| FR-011 mouse apps keep plain clicks | `app_mouse` gate | Compliant |
| FR-012 Shift picks in mouse apps, app gets none | Shift bypasses `app_mouse`; gesture intercepts drag/release | Compliant |
| FR-013 drag extends by words/lines (incl. link) | `dragGesture`, `pickWord`/`pickLine` with `to` | Compliant |
| FR-014 highlight lifetime | `pinned` check in `receive`, `clearPicked`, `sweepPicked` | Compliant |
| FR-015 empty/whitespace never copied | `finishGesture`, native null result | Compliant |
| FR-016 existing interactions unchanged | unchanged paths; existing tests pass | Compliant |
| FR-017 every terminal pane, sign-in overlay excluded | pane loop; signin handled earlier | Compliant |

## Extra Behaviour (not in spec)

- A copied pick's highlight also clears when its pane loses focus (`sweepPicked`). This is consistent with "clicks/types" in FR-014 and is minor. It is a spec evolution candidate.
- A held gesture is dropped on scroll, typing or focus loss (added in this review as a robustness fix).

## Code Review Guide

For a human reviewer, the parts most worth reading:
1. `native/zig/pane/terminal.zig` `pick`, `linkAt`, `trimWord`, `pickWord`, `pickLine`: the range logic and the viewport borrow (it mirrors `surface.captureView`).
2. `src/controller.ts` `countClick`, `startGesture`/`pickGesture`/`dragGesture`/`finishGesture`, `clearPicked`/`sweepPicked`, and the `pending_open` handling in the `port_click` release branch and in `expireInput`.
3. `src/mirror.ts` `pin`/`shows`/`pinnedMatches` and the pinned check in `receive`.
4. The protocol addition `viewer.pick` (no version bump: additive op, and an error from an older daemon is treated as no selection).

## Deep Review Report

**Gate: PASS** (fix round 1; re-review found no issues)

| Agent | Found | Fixed | Remaining | Status |
|-------|-------|-------|-----------|--------|
| Correctness | 0 | 0 | 0 | completed |
| Architecture & Idioms | 10 (1 Imp, 8 Min, 1 Notable) | 5 | 5 | completed |
| Security | 2 (1 Imp, 1 Min) | 0 | 2 | completed |
| Production Readiness | 3 (1 Imp, 2 Min) | 2 | 1 | completed |
| Test Quality | 9 (4 Imp, 5 Min) | 4 | 5 | completed |
| Goal Alignment | - | - | - | skipped (no PR) |
| CodeRabbit (external) | 2 | 0 | 0 in scope | completed (both findings in files outside this change) |
| Codex (external) | 0 | 0 | 0 | failed (usage limit) |
| Copilot (external) | - | - | - | skipped (disabled in config) |
| Test suite (regression) | 0 | - | - | passed (only known baseline failures) |

MVP: Architecture & Idioms (10 findings)

**Key fixes applied**
1. Drag keeps one `viewer.pick` in flight and re-asks for the latest cell (production)
2. TS type `Pick` renamed to `PickResult`, no longer shadowing the built-in (architecture)
3. A held gesture now ends on wheel scroll, typing or focus loss (architecture, production)
4. Match check factored into `Terminal.shows`; redundant series reset removed; doc comment corrected (architecture)
5. Link tests: drag-cancel assertions wait past the 300 ms window; a real drag-off case; new link double-click-drag cases (test quality)
6. Unit tests: click clears the highlight; held gesture ends; drag coalescing; `clock.reset()` isolation (test quality)

**Needs human decision**
- SEC-1: an OSC 8 link double-click copies the hidden target URI, which can differ from the visible text. The spec mandates this (FR-010, US3-4). Decide whether to keep it, copy the visible text when it differs, or restrict the copied URI's character set.

**Deferred**
- TEST-4: a native-level test that `pick` restores the viewport, selection and render state and clamps coordinates.

Details: review-findings.md

## Tests

- `bun typecheck.ts`: clean
- `bun test src`: 1794 pass, 2 skip, 4 fail. All 4 are known baseline: discovery, plus 3 review-panel timeouts.
- `bun build.ts --test && bun integration.ts selection links`: selection 13/13, links 6/6
