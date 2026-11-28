# Data Model: Inline Sidebar Rename

All state lives in the viewer (controller) process, in memory only. Nothing is serialized into checkpoints or handoffs.

## RenameTarget

```ts
type RenameTarget = { agent: number } | { workspace: number };
```

- `agent`: pane id of a pane-backed agent row (`sidebar` entry target `{pane}`). Headless rows never become targets.
- `workspace`: workspace id (`workspaceEntries()[i].id`).
- Equality is by kind and id (`sameRenameTarget`).

## ClickHistory (double-click tracker)

| Field | Type | Meaning |
|-------|------|---------|
| `target` | `RenameTarget \| null` | Item of the last left press on a sidebar row |
| `at` | `number` | `milliTimestamp()` of that press |
| `moved` | `boolean` | A drag started (`dragging` became true) after that press |

Operations:
- `press(target, now) -> boolean`: returns true when `target` equals the stored one, `now - at < 500` and `!moved`. After a double-click the history resets (a third press starts a new sequence). Otherwise stores the new press.
- `move()`: sets `moved`.
- `reset()`: clears it (right press, key press, press outside the sidebar).

## InlineRename (the open field)

| Field | Type | Meaning |
|-------|------|---------|
| `target` | `RenameTarget` | Edited item |
| `field` | `name_dialog.Dialog` | Text, caret, overflow; created with `{agent: pane}` or `{workspace_name: id}` so limits and character rules match the dialog |
| `message` | `string \| null` | Last failure or overflow notice; cleared on the next edit |
| `fallback` | `string` | Muted hint shown while the text is empty (folder basename or provider name) |
| `saving` | `boolean` | A save is in flight; further Return presses are ignored until it settles |
| `drawer` | `boolean` | The field opened the workspaces drawer (the sidebar was closed); closing the field puts the drawer away |

Lifecycle:

```text
closed --double-click / menu Rename-------------------> open
closed --prefix W, r, sidebar closed------------------> open (in the workspaces drawer, drawer = true)
open --Return, save ok--------------------------------> closed (remembered name dropped)
open --Return, save fails-----------------------------> open (message set, agent: name remembered)
open --Escape-----------------------------------------> closed (agent: remembered name dropped)
open --press outside field / overlay / item gone /
       row scrolled out / sidebar hidden---------------> closed (remembered name kept)
open --edit---------------------------------------------> open (message cleared)
any close with drawer = true --------------------------> the drawer goes away too
```

At most one `InlineRename` exists. Opening one while the centered dialog is open is not possible (the dialog swallows presses); opening the dialog closes the inline field.

## Remembered names

`Map<number, string>` from pane id to the name whose rename failed.

- Set: agent save fails with any error.
- Read: prefill of the next inline rename for that pane (or of the centered dialog in its narrow-window fallback), instead of label/agent name.
- Deleted: successful rename of that pane, Escape in a field for that pane, pane gone (`reconcile()`).

## Field geometry (from `sidebar.View`)

`fieldRect(target, workspaces) -> { x, y, width, message_y } | null` (the view must be built with the sidebar entries)

- `null` when the sidebar width is 0, the item is not in the list, or its row is outside the visible part of its list.
- `x`, `width`: the row's name area in screen columns (workspace: name start to the right-hand badges; agent: name column to the end of the name room).
- `message_y`: the line below the row, or the line above when the row is the last visible line of its list.
- Works on the drawer view too (`drawer = "workspaces"`), whose workspace list runs to the box's bottom edge.
