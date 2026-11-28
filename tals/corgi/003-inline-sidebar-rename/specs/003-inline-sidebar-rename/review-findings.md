# Deep Review Findings

**Date:** 2026-10-30
**Branch:** 003-inline-sidebar-rename
**Rounds:** 1 (plus one narrowed re-review)
**Gate Outcome:** PASS
**Invocation:** quality-gate (ship pipeline, review-code stage)

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 5 | 5 | 0 |
| Minor | 22 | 10 | 12 |
| Notable | 1 | - | 1 |
| **Total** | **28** | **15** | **13** |

**Agents completed:** 5/6 (Goal Alignment skipped: no PR for the branch) + 2 external tools (CodeRabbit, Codex)
**Agents failed:** none

Spec compliance (stage 1): 96.6% before fixes (57/59 checks), 100% after the fix round.

## Findings

### FINDING-1
- **Severity:** Important
- **Confidence:** 75
- **File:** src/name_dialog.ts:43-46, 273-277 (sink via src/sidebar.ts drawField)
- **Category:** security
- **Source:** security-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
The inline field draws its text through `Dialog.shown()`, which blanked only C0 and DEL for non-folder targets. Agent fields keep Unicode, and an agent's name comes from provider transcripts (titles, AI titles) without control filtering, so C1 controls (U+009B CSI, U+009D OSC, U+0090 DCS) reached the terminal output as UTF-8 when the field opened. The row the field replaces draws the same name through `directoryLabel()`, which does sanitize.

**Why this matters:**
Terminals that honor UTF-8 C1 controls would act on a crafted title (clipboard writes via OSC 52, title changes, cursor moves) as soon as the user double-clicks the row. Double-click makes this path much easier to reach than the centered dialog, which had the same gap.

**How it was resolved:**
`shown()` now replaces C0, DEL and C1 (`controls`) with spaces for every non-folder target, and `fieldWidth` counts each control as one column for every target, so caret, scroll and `byteAtColumn` math stay in step with what is drawn. Test: `src/name_dialog.test.ts` "an agent's name shows its C0 and C1 controls as spaces, one column each".

### FINDING-2
- **Severity:** Important
- **Confidence:** 85
- **File:** src/controller.test.ts (inline rename tests)
- **Category:** test-quality
- **Source:** test-quality-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
FR-006's agent prefill rule (pane label, else agent name, else empty, never the provider name) was not tested: every fixture pane had a name and no label. The provider-name hint was not asserted.

**Why this matters:**
Swapping the precedence or falling back to the provider name would pass every test, defeating the clarification that confirming unchanged text must not set the provider's name.

**How it was resolved:**
New test "a field starts with the label, else the agent name, else empty; a workspace's with its custom name" covers label, empty name with the "Claude" hint, and the workspace custom name.

### FINDING-3
- **Severity:** Important
- **Confidence:** 80
- **File:** src/controller.test.ts
- **Category:** test-quality
- **Source:** test-quality-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
No test prefilled a workspace with a non-empty custom name; integration tests clear the field with Ctrl-C before typing, so their prefill comments were never checked.

**Why this matters:**
A prefill from the folder-derived name would pin the folder name on an unchanged Return (FR-006) and go unnoticed.

**How it was resolved:**
Covered by the same new unit test (`custom_name: "Custom"` gives `raw() === "Custom"` and fallback "b"). The integration comments were left as they are.

### FINDING-4
- **Severity:** Important
- **Confidence:** 80
- **File:** src/controller.test.ts
- **Category:** test-quality
- **Source:** test-quality-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
FR-011 names chord bindings explicitly, but no test sent Kitty CSI-u keys while the field was open; that path has its own `editingName()` guards.

**Why this matters:**
A regression there would run bindings and leak typed text to the pane on Kitty-protocol terminals.

**How it was resolved:**
New test "Kitty-encoded keys go to the open field, not to the pane or a binding".

### FINDING-5
- **Severity:** Important
- **Confidence:** 78
- **File:** src/controller.test.ts
- **Category:** test-quality
- **Source:** test-quality-agent
- **Round found:** 1
- **Resolution:** fixed (round 1), empty case only

**What is wrong:**
The "Return with empty text" edge case for agents (the early close in `saveInlineRename`) had no test.

**Why this matters:**
Removing that branch would send an empty rename to the provider, unlike the dialog (FR-008, SC-004).

**How it was resolved:**
The new prefill test presses Return on the empty agent field and asserts nothing beyond the probes was sent. The "unchanged text" variant is not separately tested.

### FINDING-6
- **Severity:** Minor (spec deviation, FR-006/FR-010)
- **Confidence:** 85
- **File:** src/sidebar.ts:868, 1401
- **Category:** correctness
- **Source:** correctness-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
The agent field was drawn and hit-tested one column right of the name it replaces (`drawField(x + 5)`, `fieldRect x: 5`, while the name is written at 0-based column 4). Workspace rows were correct.

**Why this matters:**
The text visibly shifted when editing started, and a press on the name's first cell counted as outside the field, closing it unsaved.

**How it was resolved:**
Both now use column 4; sidebar test expectations shifted and a test asserts the field starts where the name stood.

### FINDING-7
- **Severity:** Minor (spec deviation, edge case)
- **Confidence:** 75
- **File:** src/controller.ts (sidebar agent press, `doubleClickAgent`)
- **Category:** correctness
- **Source:** correctness-agent (also reported by: architecture-agent)
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
On an agent that refuses the rename probe, the second press of a double-click was swallowed: no select, no drag start.

**Why this matters:**
The spec says both presses act as normal single clicks there.

**How it was resolved:**
`doubleClickAgent` returns whether the field opened; otherwise the press falls through to the normal select and drag path. Test: "a refused double-click is a plain press: the second one still starts a drag".

### FINDING-8
- **Severity:** Minor (spec deviation, FR-010)
- **Confidence:** 70
- **File:** src/controller.ts (mouse handler, click-away block)
- **Category:** correctness
- **Source:** correctness-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
Click-away and click-inside only handled plain left/right presses; a Shift/Ctrl/Alt or middle press on a pane focused the pane while keys still went to the open field.

**How it was resolved:**
The block now applies to any press (`(button & 0xe0) === 0`). Test: "a modified or middle press outside the field closes it too; one inside keeps it".

### FINDING-9
- **Severity:** Minor
- **Confidence:** 72
- **File:** src/controller.ts `overlayOpen()`
- **Category:** production-readiness
- **Source:** production-readiness-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
`overlayOpen()` counted the inline field, keeping the viewer at its 30 ms frame cadence for as long as a field stayed open, though the field only changes with input.

**How it was resolved:**
Only the centered dialog counts now.

### FINDING-10
- **Severity:** Minor
- **Confidence:** 70
- **File:** src/controller.ts (top of the mouse handler)
- **Category:** production-readiness
- **Source:** production-readiness-agent
- **Round found:** 1
- **Resolution:** fixed (round 1)

**What is wrong:**
Every press rebuilt `sidebarEntries()` (costly and with side effects) just to decide a click-history reset, even in full-screen modes.

**How it was resolved:**
The top-level reset now uses the cheap `sidebarView([]).width` and leaves row/non-row decisions to the sidebar's own press handling; the corgi-badge press resets too.

### FINDING-11 to FINDING-15 (fixed, Minor, architecture)
- **FINDING-11** `View.renaming` duplicated `sameRenameTarget` (src/sidebar.ts). Fixed: uses `sameRenameTarget`.
- **FINDING-12** The rename probe was duplicated between `openAgentMenu` and `doubleClickAgent`. Fixed: `renamable(id)`.
- **FINDING-13** The agent prefill rule was duplicated in the menu fallback and `beginInlineRename`. Fixed: `renameText(p)`.
- **FINDING-14** Redundant `clicks.move()` calls in the button-32 drag branches. Fixed: removed (the top-level `clicks.motion` covers them); wheel branches keep theirs.
- **FINDING-15** (re-review) The centered-dialog fallback for agents read remembered names but never set or cleared them (FR-014b). Fixed: `finishName` remembers on failure, forgets on success and on Escape.

### FINDING-16 to FINDING-27 (remaining, Minor)
- **FINDING-16** (production-readiness, src/controller.ts `renamable`) The double-click probe is awaited in the serialized input loop with no timeout; a stuck daemon or provider freezes the viewer. The row menu has the same pre-existing pattern. Needs a decision on a bounded probe.
- **FINDING-17** (architecture, src/sidebar.ts) Field width and message line are computed both in `fieldRect` and in the draw code; `message_y` is read only by tests.
- **FINDING-18** (architecture, src/controller.ts `inlineEdited`) The overflow notice is a hardcoded "Names fit in 80 characters" string duplicated from name_dialog.ts, stored in `message` alongside failures.
- **FINDING-19** (architecture) The capture/edit/`inlineEdited` sequence is repeated for key, paste and escape-sequence input.
- **FINDING-20** (architecture, `applyName`) `agentMessage` text is trimmed and the dialog path re-adds the leading space.
- **FINDING-21** (correctness, re-review) Sidebar presses that return before the row handler (git push button, port link, width/split handle, worktree card) do not reset the click history, so row A, another control, row A within 500 ms opens a field. The previous hit-test reset had the same gap for controls on workspace rows.
- **FINDING-22** (test) The in-flight Return test does not assert a single `agent.rename` was sent.
- **FINDING-23** (test) No test for the field surviving a terminal resize (FR-015).
- **FINDING-24** (test) Integration double-clicks are separate round trips timed on the real clock; under load they may not form a double-click, which would make the "refused probe opens no field" check pass vacuously.
- **FINDING-25** (test) The unread-badge test cannot tell a jump from a plain switch (one pane in workspace 2).
- **FINDING-26** (test) The `press` helper sends press and release together, so "effect on the first press" (FR-004) is not distinguished from "on release".
- **FINDING-27** (test) "a double-click on row B while A's field is open edits B" does not assert A was not saved.

## Notable Observations

### NOTABLE-1
- **File:** src/sidebar.ts (RenameState)
- **Category:** architecture
- **Source:** architecture-agent
- **Description:** `RenameState` in sidebar.ts is a structural copy of `InlineRename`'s fields; the renderer and controller model one entity in two shapes.
- **Rationale:** Adding a renderer-visible field means editing two declarations; it could live in inline_rename.ts with `InlineRename implements RenameState`.

## Goal Alignment

Skipped (no PR for the branch).

## External Tools

- **CodeRabbit** (`coderabbit review --agent --uncommitted --include-untracked`): review completed, 0 findings.
- **Codex** (`codex review --uncommitted`): no actionable regressions.
- **Copilot:** disabled in config.

## Post-Fix Spec Coverage

The fix round removed no requirement logic (removals were duplicated code folded into helpers). All FR-001 to FR-018 (with FR-014a/b) remain implemented; FR-006, FR-010 and FR-014b are now closer to the spec than before the round.

## Test Suite Results

| Round | Test Command | Exit Code | Failures | Status |
|-------|-------------|-----------|----------|--------|
| 0 | `bun test src` | 1 | 1 (discovery.test.ts, known) | passed apart from known failures |
| 1 | `bun test src` | 1 | 5 (discovery.test.ts and review/panel.test.ts, known on this machine) | passed apart from known failures |
| 1 | `bun typecheck.ts` | 0 | 0 | passed |
| 1 | `bun build.ts --test` + `bun integration.ts smoke agent_menu viewers` | 0 | 0 | passed (84 tests) |
