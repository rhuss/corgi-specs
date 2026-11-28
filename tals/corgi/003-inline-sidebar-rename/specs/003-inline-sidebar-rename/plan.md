# Implementation Plan: Inline Sidebar Rename

**Branch**: `003-inline-sidebar-rename` | **Date**: 2026-10-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/003-inline-sidebar-rename/spec.md`

## Summary

Workspace and agent rows in the sidebar can be renamed in place. A double-click (two left presses on the same item within 500 ms, no drag between) or the row menu's "Rename" turns the row's name into a text field. The field reuses the centered dialog's text model and save path, so limits and outcomes match today's dialog. Failures keep the field open with a message line, and a failed agent name is remembered for the next attempt. Single clicks and drags keep acting on the first press. With the sidebar closed, the keyboard route to a workspace rename opens the workspaces drawer with the field on the row; sidebar rows never use the centered dialog (a window too narrow for any sidebar is the one fallback). Details: [research.md](research.md), [data-model.md](data-model.md), [contracts/ui-interaction.md](contracts/ui-interaction.md).

## Technical Context

**Language/Version**: TypeScript on Bun (viewer process); native layer untouched

**Primary Dependencies**: existing modules only: `name_dialog.Dialog` (text model), `sidebar.View` (drawing, hit testing), `controller.ts` (input routing, save), `render.ts` (cursor, overlays), `clock.milliTimestamp`

**Storage**: N/A (in-memory viewer state; no checkpoint or schema change)

**Testing**: `bun test src` (unit, beside the code), `bun integration.ts` suites under `tests/`, `bun typecheck.ts` (also checks formatting)

**Target Platform**: macOS and Linux terminals with SGR mouse reporting

**Project Type**: terminal application (daemon + viewer + CLI)

**Performance Goals**: no added latency on the first press of any click; double-click check is O(1) per press

**Constraints**: viewer-only module (register in `src/main.test.ts` boundary list); colors from `palette.ts` tokens; one save path shared with the dialog; no display text read back as state

**Scale/Scope**: one new module (~150 lines) plus focused changes in `controller.ts`, `sidebar.ts`, `render.ts`, and tests

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is the unfilled template, so there are no ratified principles to gate on. The project rules in `AGENTS.md` serve as the working constraints and the design follows them:

- One file per concern with tests beside it: `src/inline_rename.ts` + `src/inline_rename.test.ts`. PASS
- Closed sets as string unions / tagged objects (`RenameTarget`), no display text as state (messages derived from error names via `agentMessage`). PASS
- UI colors from `palette.ts` tokens. PASS
- Nothing serialized, so no schema snapshot changes. PASS

Post-design re-check: unchanged, PASS.

## Design

### New module `src/inline_rename.ts` (viewer-only)

- `RenameTarget`, `sameRenameTarget`.
- `ClickHistory` with `press(target, now)`, `move()`, `reset()`; constant `double_click_ms = 500`.
- `InlineRename` holding `target`, `field: Dialog`, `message`, `fallback`, `saving`; `open(target, text, fallback)` creates the `Dialog` with the dialog's target kind, clears select-all, moves the caret to the end; `edited()` clears `message` and `field.overflow`.

### Controller (`src/controller.ts`)

1. **State**: `inline_rename: InlineRename | null`, `clicks: ClickHistory`, `remembered_names: Map<number, string>`.
2. **`editingName()`** predicate used wherever input ownership checks `name_dialog !== null` today (bindings gate, key ownership, bare ESC, `expireInput`, paste target, copy/cut field, `overlayOpen`, `hoverIdle`, `validTabDrag`, review panel clicks, tab right-click). Keys, sequences and paste bytes go to `inline_rename.field` from the same branches as the dialog; any text change calls `edited()`; overflow sets the message `Names fit in 80 characters`. The inline field's key, sequence and paste branches sit before the sidebar focus branches (`key()` ~3758, sequences ~4423), since the workspaces drawer keeps the sidebar focused while its field is open.
3. **Double-click** in the sidebar press dispatch: for a left press on a pane agent entry (not exiting) or a workspace row, compute the target and call `clicks.press(target, milliTimestamp())`. On true: `beginInlineRename(target)` and skip drag start and select/switch for that press. Drag `dragging` transitions call `clicks.move()`. Right presses, key presses and presses outside sidebar rows call `clicks.reset()`.
4. **Click-away**: before normal dispatch, if `inline_rename` is open, a left or right press inside `fieldRect` is consumed; anywhere else closes the field (`closeInlineRename()`) and dispatch continues.
5. **`beginInlineRename(target): boolean`**: closes menus/selection like `prepareName()`; for a workspace target with the sidebar closed, opens the workspaces drawer with `enterSidebar("workspaces")` and marks the session `drawer = true`; reveals the row; returns false when `fieldRect` is still null (no sidebar can be shown). Otherwise picks the prefill (remembered name, else agent label/name, else workspace `custom_name`), the fallback hint (provider name or folder basename), and opens the field.
6. **Save**: extract `applyName(target, name): Promise<string | null>` from `finishName` for the agent, workspace and tab branches. Dialog behavior is unchanged. Inline Return: ignore while `saving`; empty agent name closes; on success close and drop the remembered name; on failure set `message` (agent: `agentMessage(...).trim()` with fallback `Could not rename this agent`; workspace: `Could not rename this workspace`) and remember the agent name.
7. **Escape**: close, drop the remembered name for an agent target.
8. **Menus**: agent `"rename"` and workspace `"rename"` (`beginWorkspace` with an id) call `beginInlineRename`; only when it returns false (window too narrow for any sidebar) do they open the centered dialog as today (agent prefill from `remembered_names`). The tab rename (`beginRename`) and the new-workspace dialog are untouched.
9. **Closing**: `reconcile()` closes the field when its pane/workspace is gone and deletes remembered names for gone panes. The per-frame validity step (next to the drag checks) closes it when `fieldRect` is null. Opening a menu, the centered dialog, or another overlay closes it. `closeInlineRename()` puts the drawer away (`leaveSidebar()`) when the session opened it.

### Sidebar (`src/sidebar.ts`)

- `View.withRename(state | null)` and `fieldRect(target, workspaces)` (view built with entries) using the same row geometry as `hit` (workspace rows at `2 + slot*workspaceRows()`, agent rows from `middle()+2` with `View.height`), translated through `lists()`.
- `drawWorkspaces` / `drawAgent`: when the row matches, draw the field (via `writeField` and `View.scroll`) over the name area instead of the name; draw the message line below (or above on the last visible line) in the error token; draw the fallback in the muted token while empty.
- `renameCursor()` returns the terminal cursor escape for the caret, like `searchCursor`.

### Render (`src/render.ts`)

- Pass the inline state into the sidebar view (`Ui` gets an `inline_rename` field); `noOverlay` treats an open field like the agent search so the pane cursor is hidden; place the caret with `renameCursor()` after the sidebar draws.

### Renamable check on double-click

A double-click on a pane agent awaits the same rename probe the agent menu uses (`agent.rename` with no name) and opens the field only when it succeeds (FR-001). The first press is never delayed; only the field opening waits for the probe.

### The workspaces drawer

With the sidebar closed, prefix W then `r` opens the workspaces drawer (`enterSidebar("workspaces")`, the folded sidebar's boxed list over the panes) and the field on the current workspace's row. `drawWorkspaces` already draws the drawer's rows, so the field and message draw there unchanged; `fieldRect` follows the drawer view's geometry (its list runs to the box's bottom edge). The drawer keeps sidebar focus, so the field's key branches run before the sidebar focus branches. Closing the field for any reason also puts the drawer away when the field opened it; a failed save keeps both. A press on a drawer row with no field open behaves as today (it opens the row and closes the drawer), so no double-click exists there.

## Project Structure

### Documentation (this feature)

```text
specs/003-inline-sidebar-rename/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── ui-interaction.md
├── checklists/
│   └── requirements.md
└── tasks.md             # /speckit-tasks
```

### Source Code (repository root)

```text
src/
├── inline_rename.ts          # new: RenameTarget, ClickHistory, InlineRename
├── inline_rename.test.ts     # new
├── controller.ts             # input routing, double-click, save split, menus, reconcile
├── controller.test.ts        # double-click, save/failure, click-away, remembered names
├── sidebar.ts                # withRename, fieldRect, field + message drawing, caret
├── sidebar.test.ts           # drawing and geometry
├── render.ts                 # Ui field, noOverlay, caret placement
├── viewer_test.ts            # expose inline state in the test viewer state if needed
└── main.test.ts              # register inline_rename as viewer-only
tests/
├── smoke.test.ts             # update dialog expectations; double-click rename
├── viewers.test.ts           # update prefix W r expectations
└── agent_menu.test.ts        # busy rename keeps the field and remembered name
```

**Structure Decision**: Single project. The feature is viewer-only and follows the existing one-file-per-concern layout in `src/`, with integration coverage in `tests/`.

## Complexity Tracking

No violations to justify.
