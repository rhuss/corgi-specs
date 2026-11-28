# Research: Inline Sidebar Rename

All references are to files under `src/` unless noted. Line numbers are from the branch point and only orient the reader.

## R1. Where double-click detection lives

- **Decision**: A small pure tracker (`ClickHistory`) in a new viewer module `src/inline_rename.ts`. The controller feeds it from the sidebar press dispatch (`controller.ts` ~5289-5386) with the pressed item identity (`{agent: pane}` or `{workspace: id}`) and `milliTimestamp()`, and marks it moved when an `AgentDrag`/`WorkspaceDrag` sets `dragging` (~4840/4871). A press is a double-click when the previous left press was on the same item, less than 500 ms ago, and not moved.
- **Rationale**: No click-timing code exists. Mouse input arrives as raw SGR presses (`mouse(seq)` ~4559), so Corgi must detect double-clicks itself. A pure tracker is unit-testable with explicit timestamps; identity comparison (not coordinates) is what FR-003 asks for after a workspace switch reorders rows.
- **Alternatives**: Delaying the first click until the interval passes (rejected: FR-004 forbids added delay). Comparing screen coordinates (rejected: rows reorder after a switch).

## R2. Second press of a double-click must not start a drag

- **Decision**: When the tracker reports a double-click, the controller starts the inline rename and skips `AgentDrag.init` / `WorkspaceDrag.init` and the selection/switch side effects for that second press (the first press already did them).
- **Rationale**: A drag object would otherwise swallow following motion and the release. The second press re-selecting the same item is a no-op anyway.

## R3. Reusing the text model

- **Decision**: The inline field wraps a `name_dialog.Dialog` created with the same targets the centered dialog uses (`{agent: pane}` for agents, `{workspace_name: id}` for workspaces). That keeps the 80-byte limit, the ASCII-only rule for workspace names and all editing keys. After `Dialog.init` the controller clears the select-all and puts the caret at the end. Drawing uses `writeField` and `View.scroll` for horizontal scroll.
- **Rationale**: `Dialog` is already reused without its centered `View` by the agent search (`agent_navigation.ts:37`), the agent manager and the launcher. Matching targets give identical validation and save outcomes (FR-007, FR-008).
- **Alternatives**: A new text widget on `TextArea` (rejected: duplicates editing and limit rules).

## R4. Keyboard routing and bindings

- **Decision**: Add `editingName()` to the controller, true while `name_dialog` or the inline field is open, and use it at the places that today check `name_dialog !== null` for input ownership: chord bindings gate (~4326), key ownership (~4338), bare ESC (~4258), `expireInput` (~5679), paste target (~4005), text field for copy/cut (~4034), and `overlayOpen` (~1171). Bytes and sequences go to the inline field from the same branches that feed the dialog (~3865, ~4489), placed before the sidebar focus branches (`key()` ~3758, sequences ~4423): the workspaces drawer keeps the sidebar focused while its field is open.
- **Rationale**: FR-011 asks for exactly the dialog's key behavior. Routing through one predicate keeps both modal editors consistent.

## R5. Saving and failures

- **Decision**: Split the save part of `finishName` (~1610) into `applyName(target, name)` that returns `null` on success or an error message string. The dialog keeps its current handling of the result; the inline field keeps itself open and shows the message (FR-012, FR-013, FR-014a). Agent messages come from `agentMessage` (~6785), trimmed of the leading space used by `notice`. Workspace failures show "Could not rename this workspace"; unknown agent errors "Could not rename this agent". An empty agent name keeps today's behavior (no call, field closes).
- **Rationale**: One save path guarantees SC-004 (same outcome as the dialog).

## R6. Remembered names after a failed agent rename

- **Decision**: `Controller.remembered_names: Map<number, string>` keyed by pane id. Set on an agent save failure. Read by `beginInlineRename` as the prefill. Deleted on success, on Escape in a field for that pane, and in `reconcile()` when the pane is gone.
- **Rationale**: FR-014b. Pane ids are stable for the life of a pane and the map is viewer memory only, never serialized (no checkpoint schema change).

## R7. Click-away and clicks on the field

- **Decision**: At the top of the sidebar branch of `mouse()` (before the sidebar hit test, the drawer press branch ~4620, and any earlier handler that would consume the press), a press while the inline field is open is checked against the field rectangle from the sidebar view. Inside: consumed, no effect. Outside: close without saving, then continue normal dispatch so the click keeps its usual effect (FR-010). The message line counts as outside.
- **Rationale**: The centered dialog swallows outside presses (`name_dialog` block ~5215); the inline field must not.

## R8. Closing on disappearance, scroll or hidden sidebar

- **Decision**: `reconcile()` (~5566) closes the field when its pane or workspace is gone (it also adds the missing `workspace_name` check for the centered dialog only if trivially safe; not required). A per-frame check next to the drag validity checks (~6393) closes it when the sidebar width is 0 or the edited row is not in the visible part of its list (`fieldRect` returns `null`).
- **Rationale**: FR-015 and edge cases. Same pattern as `Drag.valid`.

## R9. Drawing

- **Decision**: `sidebar.View` gets `withRename(state | null)` where state holds the target, the dialog, and the message. `drawWorkspaces` and `drawAgent` draw the field over the name area of the matching row (workspace: column 2 of the name line, width up to the right-hand badges; agent: from the name column to the end of the name room). The message line goes on the next line of the sidebar list, or the line above when the row is the last visible one, in `palette` error style, clipped. An empty field shows the fallback name (folder basename or provider name) in the muted token. The caret is the real terminal cursor, placed like `searchCursor` (~802), and `noOverlay` in `render.ts` also checks the inline field so the pane cursor is hidden.
- **Rationale**: Mirrors the agent search field precedent; keeps colors on palette tokens (AGENTS.md).

## R10. Menu "Rename" and the keyboard-opened workspace menu

- **Decision**: In `tabMenuAction`, agent `"rename"` (~1349) and workspace `"rename"` (~1435, `beginWorkspace` with an id) start the inline field after revealing the row. With the sidebar closed (the workspace menu opened by prefix W, `openCurrentWorkspaceMenu` ~1271), `beginInlineRename` first opens the workspaces drawer with `enterSidebar("workspaces")` (~511) and puts the field on the current workspace's row; the drawer goes away with the field. Only when no sidebar can be shown (`enterSidebar` finds width 0 and reverts, so `fieldRect` stays null) does the centered dialog open as today. Prefix W then `r` therefore always edits inline (FR-005 governs; FR-017 covers only the `rename-tab` binding, which renames a tab, not a sidebar row). Existing tests that expect the dialog on that path are updated: `controller.test.ts` ~675, `tests/smoke.test.ts` ~276, `tests/viewers.test.ts` ~754/~758/~816, and `tests/smoke.test.ts` sidebar menu rename cases (~332, ~724).
- **Rationale**: User decision in the plan review: no centered dialog for sidebar rows. The drawer already exists as the folded sidebar's list view and `drawWorkspaces` draws its rows, so the field needs no new drawing. The agent menu only opens from a visible row, so agents always edit inline.
- **Alternatives**: Keeping the centered dialog for the keyboard route with the sidebar closed (rejected by the user). Opening the full sidebar for the rename (rejected: changes the user's layout for one edit).

## R11. Rows that cannot be renamed

- **Decision**: Double-click on a `{headless}` row or a row with `exit !== null` does nothing extra. For pane agents, the second press awaits the menu's rename probe (`agent.rename` with no name) and opens the field only on success.
- **Rationale**: FR-001 is a MUST for renamable agents only. The probe runs after the first press already acted, so FR-004 (no first-press delay) holds.

## R13. The drawer and its presses

- **Decision**: A drawer press is handled before the sidebar dispatch (~4620) and opens the pressed row or puts the drawer away, so no double-click can form there and that branch stays as it is. The click-away check (R7) runs before it: a press outside an open field closes the field, which puts the drawer away, and the press then acts on what is under it as today. `closeInlineRename()` calls `leaveSidebar()` only when the session opened the drawer (its `drawer` flag), so a sidebar the user opened is never closed by a field.
- **Rationale**: `giveKeyboard` already closes a drawer whenever the keyboard leaves the sidebar (~506), so putting the drawer away is one call, and the per-frame `fieldRect` check covers every other way the drawer can vanish (for example the narrow-resize `leaveSidebar()` in `reconcile()` ~5569).

## R12. Testing approach

- **Decision**: Unit tests in `src/inline_rename.test.ts` (tracker, field state), `src/controller.test.ts` (double-click via `s.input` SGR presses with `setSystemTime`, save/failure, click-away, remembered names, reconcile), `src/sidebar.test.ts` (field drawing, message line placement, muted hint, `fieldRect`). One integration test in `tests/smoke.test.ts` or `tests/agent_menu.test.ts` for double-click rename and the busy case, using the existing `mouse()` helper. Register the new module in the viewer-only list in `src/main.test.ts`.
