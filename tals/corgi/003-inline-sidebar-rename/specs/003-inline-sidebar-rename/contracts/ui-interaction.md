# UI Contract: Inline Sidebar Rename

The feature has no new wire protocol, CLI or daemon operation. It reuses `agent.rename` and `workspace.edit` exactly as the centered dialog sends them. This contract fixes the user-visible interaction so tests can assert it.

## Starting a rename

| Input | Condition | Result |
|-------|-----------|--------|
| Left press, left press on the same agent row | < 500 ms apart, no drag between, row is a pane agent and not exiting | First press: select as today. Second press: field opens on that row, no drag |
| Left press, left press on the same workspace row (including its unread badge) | < 500 ms apart, no drag between | First press: switch (or jump to unread) as today. Second press: field opens on that row |
| Second press on a different item, or after 500 ms, or after a drag | any | Normal single click, no field |
| Double-click on a headless agent row, or an agent whose rename probe fails (menu greys out Rename) | any | Normal clicks, no field |
| Row menu "Rename" (agent or workspace) | sidebar shown | Field opens on that row |
| Prefix W, then `r` (workspace menu from the keyboard) | sidebar closed, window wide enough for a sidebar | The workspaces drawer opens with the field on the current workspace's row |
| Prefix W, then `r` | window too narrow for any sidebar | Centered dialog as today |
| Press on a drawer row while no field is open | any | As today: opens the row and puts the drawer away; no double-click forms |
| `rename-tab` binding | any | Unchanged (renames the tab with the centered dialog) |

## While the field is open

| Input | Result |
|-------|--------|
| Printable keys, paste, arrows, editing keys | Edit the text like the centered dialog; nothing reaches the terminal pane; bindings inactive |
| Input past 80 bytes | Refused; message line shows `Names fit in 80 characters` until the next edit |
| Return, success | Same daemon call as the dialog; field closes; row shows the new name once applied |
| Return, empty agent name | Field closes, nothing sent (as the dialog) |
| Return, agent fails | Field stays open with text; message line shows the `agentMessage` text (busy: `<Provider> is busy: rename it once its input box is empty`), or `Could not rename this agent`; name remembered |
| Return, workspace fails | Field stays open; message `Could not rename this workspace` |
| Escape | Field closes, no change; remembered name for that agent dropped |
| Press inside the field | No effect |
| Press anywhere else (including the message line) | Field closes without saving, then the press acts as usual |
| Item removed, row scrolled out of view, sidebar hidden, menu/dialog/overlay opened | Field closes without saving |
| Field closes for any reason and it opened the drawer | The drawer goes away too; a failed save keeps both |

## Drawing

- The field replaces the row's name text in place, scrolls horizontally to keep the caret visible, and shows the terminal caret.
- Empty field: the fallback name (folder name or provider name) in the muted style.
- Message line: directly below the row, or above it when the row is the last visible line of its list; error style; clipped to the sidebar width.
