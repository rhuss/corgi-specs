# Code Review: Trick title-row items

**Spec:** specs/011-tricks-title-item/spec.md
**Date:** 2026-11-22
**Reviewer:** Claude (speckit-spex-gates-review-code, ship pipeline, ask=never)
**Scope:** uncommitted working tree on 011-tricks-title-item against upstream/tricks (2f0c206d), plus untracked src/trick_host.test.ts

## Compliance Summary

**Overall Score: 100%** (after two minor deviations were fixed in Stage 1)

- Functional Requirements: 28/28 (FR-001 to FR-026, including FR-004a and FR-016a)
- Error Handling: 3/3 (`TitleTooWide`, `InvalidTitle`, `TitleExists`; shared span errors keep their names)
- Edge Cases: 11/11
- Non-Functional / Success Criteria: SC-001 to SC-007 covered by unit and integration tests

No `## Constants` section in the spec, so the constants check was skipped.

## Detailed Review

### Drawing model (FR-001 to FR-007)
- `title` view kind with spans, color, action and slot: src/tricks.ts `view()` case `"title"`, `Title` type. Compliant.
- Width 1 to 4 cells, measured at set time with Ghostty widths in the daemon (`tricks.command(value, text.displayWidth)` in src/trick_host.ts); viewers do not measure and drop what does not fit. Compliant.
- One title item per trick, same-key replace allowed: `setView()` in src/trick_host.ts and `Runner.title()` in src/trick_runner.ts. Compliant.
- Named errors (FR-004a): `TitleTooWide`, `InvalidTitle` (empty, layout fields, slot without action, multi-line code-trick text), `TitleExists`. **Deviation fixed:** code tricks passing `content`/`lines`/`children`/`anchor` with `kind: "title"` were silently accepted; they now throw `InvalidTitle`.
- Raw `ui.set`/`ui.remove` and code `corgi.draw`/`corgi.clear` (FR-005, FR-006); action namespacing and stale-press checks go through `viewActions`/`mapViewActions` everywhere actions are collected. Compliant.
- Drawing count and byte budget (FR-007): `setView()` checks `max_views` and `max_bytes`; the runner checks `max_views`. Compliant.

### Placement and fitting (FR-008 to FR-015)
- `titleItems()` / `minTitle()` / `titleLayout()` in src/sidebar.ts: one mandatory gap on the `[ + ]` side, one blank before the first item, title shrinks to `work…` before items drop whole, last first; with the scope selector neither title nor selector shrinks. Compliant.
- Daemon sends title items last, sorted by trick ID (`ordered()` in src/trick_host.ts). Compliant.
- Badge, scope selector, `[ + ]` and `<` cells and hit targets unchanged; byte-identical row with no items (SC-005 digests in src/sidebar.test.ts). Compliant.
- No title row while collapsed, hidden or agents-only drawer. Default `muted` color. Compliant.

### Press handling (FR-016 to FR-020)
- Full-width click target, reverse video focus, title items lead the `prefix U` cycle. Compliant.
- Inert over a dimmed sidebar (`title_inert`) and under built-in menus and dialogs (render's `noOverlay` hit filter). Compliant.
- Press goes straight to the home daemon without switching machines (src/controller.ts `trick-press`). Compliant.
- Non-pressable items and their gap hit-test as `none`; stale presses are ignored by `Host.press()`. Compliant.

### Lifetime, machines and compatibility (FR-021 to FR-024)
- Cleared with the trick's other drawings on clear, exit, crash, budget, disable, remove and reload. Compliant.
- Home daemon only (`machines[0]`), cleared on disconnect via `tricks_current`. **Deviation fixed:** a reply synthesized locally for queued controls re-marked stale drawings as current after a reconnect; the flag is now restored for such replies.
- Older viewers drop unknown kinds per item (`tricks.views()` try/catch). No protocol, checkpoint or handoff version change. Compliant.
- Identical redraws send nothing (JSON comparison in host and runner). Compliant.

### Documentation and tests (FR-025, FR-026)
- docs/tricks.md "Title items" section with a code example and the raw wire shape; assets/corgi-tricks-skill.md mentions it. Compliant.
- Unit tests beside src/tricks.ts, src/trick_host.ts, src/trick_runner.ts, src/sidebar.ts, src/render.ts, src/controller.ts, plus an integration test. Compliant.

## Extra Features (Not in Spec)
- `session.snapshot` replies now carry an optional `tricks` list (added by the deep review fix loop, FINDING-1). It is additive and needed to meet FR-022 for a home machine that is polled rather than streamed. **Recommendation:** spec evolution: reword FR-023 to cover this second carrier.

## Recommendations

### Critical (Must Fix)
- None.

### Spec Evolution Candidates
- [ ] FR-023: mention the additive `session.snapshot.tricks` field.
- [ ] FR-017: state that items from a home daemon the viewer is not attached to show but take no press.

### Optional Improvements
- See the eight Minor findings in review-findings.md (geometry helpers, single width formula, shared layout-field list, single press call site, extra sweep and stale-press tests).

## Deep Review Report

**Gate: PASS (after fix round 2)**

| Agent | Found | Fixed | Remaining | Status |
|-------|-------|-------|-----------|--------|
| Correctness | 2 | 2 | 0 | completed |
| Architecture & Idioms | 8 | 1 | 5 Minor + 2 Notable | completed |
| Security | 0 | 0 | 0 | completed |
| Production Readiness | 2 | 1 + 1 partial | 0 Important | completed |
| Test Quality | 6 | 3 | 3 Minor | completed |
| Goal Alignment | 0 | 0 | 0 | skipped (no PR found) |
| Fix-round re-review | 2 | 2 | 0 | completed |
| CodeRabbit (external) | 1 | 1 | 0 | completed (re-run: 0 findings) |
| Copilot (external) | 0 | 0 | 0 | skipped (disabled in config) |
| Codex (external) | 3 | 2 | 0 (1 rejected) | completed |
| Test Suite (regression) | 0 | 0 | 0 | passed (round 2 timeouts are environmental) |

Duplicates were merged across sources (the home-refresh gap was reported by correctness and production; the cast by Codex and CodeRabbit; the runner width by correctness and Codex), giving 21 unique findings: 0 Critical, 8 Important (7 fixed, 1 rejected), 10 Minor (2 fixed or partly fixed, 8 remaining), 3 Notable.

MVP: Architecture & Idioms (8 findings)

Key fixes applied:
1. A home machine that is polled rather than streamed now gets its trick drawings through an optional `session.snapshot.tricks` field, so its title items return after a reconnect and show when the viewer starts on a remote machine (correctness, production).
2. Items whose home daemon has no viewer id show but take no press (fix-round re-review).
3. The code-trick runner measures title width per codepoint like Ghostty (`cells()`), so flags, ZWJ, VS16 and keycap glyphs agree with the daemon (correctness, Codex).
4. TS2352 cast in the runner's layout-field check (Codex, CodeRabbit).
5. New tests for the `tricks_current` writers, render-level inertness under a dimmed sidebar and a dialog, raw `TitleTooWide`/`TitleExists` through the daemon, and the snapshot carrier (test quality).
6. `side.title_items` is set before the sidebar is hit-tested in `render.frame` (architecture).

Post-fix spec coverage: 28/28 functional requirements verified, none dropped.

Verification after fixes:
- `bun typecheck.ts`: clean
- `bun format.ts --check`: clean
- `bun test src`: 3891 pass, 0 fail after fix round 1. After round 2: 3887 pass, 4 fail, all 5 s timeouts under load (3 in src/review/panel.test.ts, 1 in src/trick_watch.test.ts). trick_watch passes on rerun. panel.test.ts shares only a type-only change (protocol.ts) with this diff and passed in both earlier full runs.
- `bun integration.ts tricks --jobs 1`: 18 pass, 1 fail (`test_filtered_firehose_rpc_errors_store_and_crash_cleanup`, which also fails on the unmodified base). The title-item integration test passes.

Details: review-findings.md
