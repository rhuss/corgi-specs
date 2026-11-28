# Quickstart: Validate Inline Sidebar Rename

## Prerequisites

- Bun and the pinned Zig toolchain (see `AGENTS.md`).
- Run from the repository root of this worktree.

## Automated checks

```bash
bun test src/inline_rename.test.ts src/sidebar.test.ts src/controller.test.ts
bun test src              # full unit suite
bun typecheck.ts          # types and formatting
bun build.ts --test && bun integration.ts smoke agent_menu viewers
```

Expected: all pass. The updated rename tests in `tests/smoke.test.ts` and `tests/viewers.test.ts` expect the inline field instead of the "Rename workspace" dialog.

## Manual scenarios

Start a seeded world with fake agents: `./go.ts --sandbox <name>` (see `tools/sandboxes/`), or `./go.ts --temp`.

1. **Double-click an agent row**: double-click the name of an agent row. The name turns into a field with the caret at the end. Type `api-fix`, press Return. The row shows `api-fix`.
2. **Double-click a workspace row**: same on a workspace row; Escape restores the old name.
3. **Single click stays instant**: click different agent rows and workspace rows; selection and switching happen on the press. Drag a row; it reorders and no field opens.
4. **Different item on the second click**: click a workspace that reorders the list, then quickly click where it was. No field opens.
5. **Menu Rename**: right-click a row, choose Rename. The field opens on the row; no centered dialog. Close the sidebar, press prefix W then `r`: the workspaces drawer opens with the field on the current workspace; Escape closes both.
6. **Busy agent**: type text into an agent's prompt without sending. Double-click its row, type a name, Return. The field stays with the busy message below. Click the pane, clear the prompt, double-click the row again: the field holds the typed name; Return applies it.
7. **Click-away**: open the field, click another row. The field closes unsaved and the other row is selected.
8. **Long name**: type past the row width; the field scrolls. Type past 80 characters; input stops and "Names fit in 80 characters" appears.

Scripted variant: `bun tools/ui_driver.ts run current -e 'click X Y; click X Y; snap'` (two `click`s back to back form a double-click).
