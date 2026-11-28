# Deep Review Findings

**Date:** 2026-10-28
**Branch:** 002-pane-click-selection
**Rounds:** 1
**Gate Outcome:** PASS
**Invocation:** quality-gate (ship pipeline stage 7)

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 7 | 5 | 2 (out of scope or need a human decision, see below) |
| Minor | 17 | 9 | 8 |
| Notable | 1 | - | 1 |
| **Total** | **25** | **14** | **11** |

The two remaining Important findings are SEC-1, where the spec mandates the behaviour so it needs a human decision, and TEST-4, a native-level test gap deferred to a follow-up. Neither is a code defect.

**Agents completed:** 5/5 internal (Goal Alignment skipped: no PR) + 1 re-review round
**External tools:** CodeRabbit completed (2 findings, both outside this change); Codex failed (usage limit); Copilot disabled in config

## Findings

### FINDING-1 (ARCH-1): exported type `Pick` shadows TypeScript's built-in `Pick<T, K>`
- **Severity:** Important · **Confidence:** 90 · **Category:** architecture · **Source:** architecture-agent
- **File:** src/protocol.ts:674, src/pane/terminal.ts:10, src/controller.ts:76
- **Resolution:** fixed (round 1)

**What is wrong:** `export type Pick` in protocol.ts shadowed the global utility type in that module and in every module that imported it. That is why an unrelated line (`Partial<Pick<Theme, ...>>`) had been rewritten as a mapped type, and why the controller imported it under an alias.

**Why this matters:** Any later `Pick<X, "a">` in those files fails with a confusing arity error.

**How it was resolved:** Renamed the type to `PickResult` in protocol.ts, pane/terminal.ts, mirror.ts and controller.ts, and restored the original `Partial<Pick<Theme, ...>>` line.

### FINDING-2 (PROD-1): word/line drag sent one `viewer.pick` per cell crossed, unbounded
- **Severity:** Important · **Confidence:** 80 · **Category:** production-readiness · **Source:** production-agent
- **File:** src/controller.ts (`dragGesture`, `pickGesture`, `finishGesture`)
- **Resolution:** fixed (round 1)

**What is wrong:** Each drag step started a new pick even while earlier ones were still out. Stale answers were dropped on arrival, but the daemon did every one of them synchronously, and word picks borrow the viewport and re-render twice. On release, `finishGesture` waited for the whole backlog, which stalled the viewer and every other client of the daemon.

**How it was resolved:** A gesture now keeps one ask in flight (`asking`). A drag only moves `g.to`. When an answer arrives and `g.to` has changed, the callback asks once more for the latest cell. Release waits for at most one extra round trip. New unit test: "a drag keeps one pick out and copies the answer for where it ended". It fails on the original code.

### FINDING-3 (TEST-1): link drag-cancel assertions had become vacuous
- **Severity:** Important · **Confidence:** 85 · **Category:** test-quality · **Source:** test-agent
- **File:** tests/links.test.ts (`test_plain_terminal_link_click_and_drag`, `test_double_click_on_a_link_copies_it_and_never_opens_it`)
- **Resolution:** fixed (round 1)

**What is wrong:** A plain link click now opens on a later tick, not on release. Checking only the release reply for `open_url` could therefore never fail. The "dragged off the link" case also stayed inside the URL.

**How it was resolved:** Each drag case now also asserts there is no open after `viewer.advance(0.31)`. The drag-off case now drags onto "for".

### FINDING-4 (TEST-2): no test for a double-click on a link followed by a drag (FR-013)
- **Severity:** Important · **Confidence:** 85 · **Category:** test-quality · **Source:** test-agent
- **File:** tests/links.test.ts
- **Resolution:** fixed (round 1)

**How it was resolved:** Added three cases to the link test: a drag within the link keeps the link target, a drag onto "for" copies `https://example.com/a for`, and a drag back onto "see" copies `see https://example.com/a`. Each case checks the copy, the highlight and that no link opens.

### FINDING-5 (TEST-3): FR-014 "the user clicks" clearing had no test
- **Severity:** Important · **Confidence:** 90 · **Category:** test-quality · **Source:** test-agent
- **File:** src/controller.test.ts
- **Resolution:** fixed (round 1). The highlight-lifetime test now clicks another cell and asserts the pick is cleared.

### FINDING-6 (SEC-1): an OSC 8 link copies its hidden target, not the visible text
- **Severity:** Important · **Confidence:** 72 · **Category:** security · **Source:** security-agent
- **File:** native/zig/pane/terminal.zig (`pick`, `linkIn`)
- **Resolution:** remaining, **needs human decision**

**What is wrong:** Double-clicking an OSC 8 hyperlink puts the URI on the clipboard, and that URI can differ from what the user sees. Untrusted pane output could show `https://example.com/install.sh` while the target carries shell metacharacters.

**Why it was not fixed:** FR-010 and US3 scenario 4 explicitly require copying the target (visible `docs` copies `https://example.com/docs`). Changing this would deviate from the spec. Options for the maintainer:
- copy the visible text when it differs from the target
- restrict copied URIs to a conservative URL character set
- name the copied URI in the confirmation

### FINDING-7 (TEST-4): no native-level test that `pick` restores the daemon viewport, selection and render state, or clamps coordinates
- **Severity:** Important · **Confidence:** 75 · **Category:** test-quality · **Source:** test-agent
- **File:** src/pane/terminal.test.ts (missing)
- **Resolution:** remaining, deferred

**Why it was deferred:** The behaviour mirrors `surface.captureView` (verified by the correctness and production agents), and the integration tests exercise it indirectly. A direct test against the native terminal would need a fixture with scrollback and a selection. It is recommended as a follow-up, but it is not a defect.

### FINDING-8 (ARCH-9 / CORR-candidate): wheel scroll during a held gesture did not end it
- **Severity:** Minor · **Confidence:** 70 · **Category:** architecture · **Resolution:** fixed. `scroll()` now calls `dropGesture()`.

### FINDING-9 (PROD-3): a lost release kept the pane frozen until the next press
- **Severity:** Minor · **Confidence:** 70 · **Category:** production-readiness · **Resolution:** fixed. Typing (`sendInput`) and a focus change (`sweepPicked`, run each sync) now drop a held gesture. New unit test: "a held double-click ends on a scroll, a key or a focus change". It fails on the original code.

### FINDING-10 (ARCH-4): FR-008a match check duplicated inline in `pickGesture`
- **Severity:** Minor · **Resolution:** fixed. Added `Terminal.shows(text)` in mirror.ts. `pinnedMatches` and `pickGesture` both use it.

### FINDING-11 (ARCH-5): redundant `click_series = null` in `countClick` for Alt/Ctrl presses
- **Severity:** Minor · **Resolution:** fixed. Removed it and corrected the comment. The press path already resets the series, and the re-review confirmed this.

### FINDING-12 (ARCH-7): `mirror.pick` doc comment wrong about when it returns null
- **Severity:** Minor · **Resolution:** fixed. The comment now separates `match: null` from a null result.

### FINDING-13 (TEST-8): new tests advanced the module clock without `clock.reset()`
- **Severity:** Minor · **Resolution:** fixed. Added `clock.reset()` to every new `finally` block and `done()` helper.

### Remaining Minor findings (not fixed, judged acceptable)
- **SEC-2:** `viewer.pick` has no `NotAttached` or interest check. It follows the precedent of `viewer.search`, and `pane.read` already exposes the text.
- **ARCH-2:** the http(s)/4096-byte link rule exists in both TS (single-click open) and Zig (pick).
- **ARCH-3:** the viewport borrow/restore in `linkAt` duplicates `surface.captureView`.
- **ARCH-6:** the pane rect lookup is repeated in `dragGesture` and `sweepPicked`.
- **ARCH-8:** the `link` reply field has no reader. The contract defines it.
- **PROD-2:** a triple-click on a huge soft-wrapped line returns the whole line on each drag ask.
- **TEST-5:** after the first case in each loop, the copy confirmation assertion is vacuous.
- **TEST-6:** no test that clicks in different panes don't extend a series.
- **TEST-7:** the drag clamp to the pane edge is untested. Supersession is now covered by the new test.
- **TEST-9:** no test for the `viewer.pick` NoPane error.

## Notable Observations

### NOTABLE-1
- **File:** src/controller.ts (`picked`), src/mirror.ts (`pinned`)
- **Category:** architecture · **Source:** architecture-agent
- **Description:** The state of a copied pick is split between the controller (`picked {pane, w, h}`) and the mirror (`pinned`, `selection`). It is only reconciled at the next sync by `sweepPicked`.
- **Rationale:** It works because every consumer checks `term.pinned !== null`. A single owner would remove the reconciliation step if more pick state is added.

## External Tools

- **CodeRabbit** (`coderabbit review --agent --committed --base main`): 2 findings, in `scripts/zig` and `src/corgi_setup.ts`. This commit touches neither file, so both are out of scope.
- **Codex** (`codex review --base main`): failed (usage limit reached). Zero findings were recorded.
- **Copilot:** disabled in config.

## Post-Fix Spec Coverage

The fix round removed no functionality. It only replaced the request counter with one-in-flight asks and removed one redundant assignment. All FR-001 to FR-017 and FR-008a remain implemented. The selection and links integration suites pass.

## Test Suite Results

| Round | Command | Result |
|-------|---------|--------|
| baseline | `bun typecheck.ts` / `bun test src` | typecheck clean; 1790 pass, 2 skip, 6 fail (all known baseline) |
| 1 | `bun typecheck.ts` | clean |
| 1 | `bun test src` | 1794 pass, 2 skip, 4 fail. The fails are known baseline: discovery "install too old" plus 3 review-panel 5 s timeouts |
| 1 | `bun build.ts --test && bun integration.ts selection links` | selection 13/13 pass, links 6/6 pass |
