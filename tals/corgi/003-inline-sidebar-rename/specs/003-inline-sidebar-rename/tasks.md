---
description: "Task list for Inline Sidebar Rename"
---

# Tasks: Inline Sidebar Rename

**Input**: Design documents from `specs/003-inline-sidebar-rename/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ui-interaction.md, quickstart.md

**Tests**: Included. The spec gives an independent test per story and the project keeps unit tests beside the code (`foo.ts`, `foo.test.ts`).

**Conventions**: Read `AGENTS.md` first. Run `bun test <file>` while iterating, `bun format.ts` before finishing a task, `bun typecheck.ts` to check types and formatting. Line numbers below refer to the branch point and only orient; search for the named function.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1..US4)

---

## Phase 1: Setup

- [x] T001 Create `src/inline_rename.ts` (empty module with a one-line doc comment, matching the style of nearby modules) and `src/inline_rename.test.ts`, and add `inline_rename` to the viewer-only module list in `src/main.test.ts` (~line 163) so the daemon/viewer import boundary test covers it.

---

## Phase 2: Foundational (blocks all stories)

- [x] T002 [P] In `src/inline_rename.ts` add `type RenameTarget = { agent: number } | { workspace: number }`, `sameRenameTarget(a, b)`, `export const double_click_ms = 500`, and class `ClickHistory` with fields `target: RenameTarget | null`, `at: number`, `x: number`, `y: number`, `moved: boolean` and methods `press(target, now, x, y): boolean` (true when same target, `now - at < 500` and not moved; resets history after a double-click so a third press starts fresh; otherwise records the press and its cell), `motion(x, y)` (sets `moved` when the held pointer reaches a cell other than the recorded one), `move()`, `reset()`. Tests in `src/inline_rename.test.ts`: same target at 0/499 ms → true, at 500 ms → false, different target → false, moved → false, motion to another cell → false, motion on the same cell → still true, third press after a double-click → false.
- [x] T003 [P] In `src/inline_rename.ts` add class `InlineRename` with `target: RenameTarget`, `field: Dialog` (from `./name_dialog`), `message: string | null`, `fallback: string`, `saving: boolean`. Static `open(target, text, fallback)` creates the Dialog with the same target kind the centered dialog uses (`{ agent: pane }` for agents, `{ workspace_name: id }` for workspaces, so the "80-byte" `name_limit` and the ASCII-only workspace rule apply), clears the select-all that `Dialog.init` sets, and puts the caret at the end. Method `edited()` clears `message` and `field.overflow`. Tests: prefill text kept, caret at end and nothing selected, workspace target refuses non-ASCII bytes, `edited()` clears message and overflow.
- [x] T004 In `src/controller.ts` extract the save part of `finishName` (~1610) for the `agent` and `workspace_name` (existing workspace, `id !== null`) branches into `private async applyName(target: RenameTarget, name: string): Promise<string | null>`: returns `null` on success; for an agent failure the trimmed `agentMessage(err, " Could not rename this agent", agent)` text; for a workspace failure `"Could not rename this workspace"`. Leave the tab (`rename`) branch and the workspace create flow (`workspace_name === null`, `follows_folder`) as they are. Keep `finishName` behavior identical for the centered dialog (agent failure still dismisses and calls `notice` with the untrimmed text, workspace failure still sets `dialog.failed`, empty agent name still skips the call). Run `bun test src/controller.test.ts`.
- [x] T005 In `src/controller.ts` add `inline_rename: InlineRename | null = null`, `clicks = new ClickHistory()`, `remembered_names = new Map<number, string>()`, and `private editingName(): boolean` (true when `name_dialog !== null || inline_rename !== null`). Replace the input-ownership checks that use `name_dialog !== null` with `editingName()`: chord bindings gate (~4326), key ownership `owned` (~4338), bare ESC (~4258), `expireInput` (~5679), `overlayOpen` (~1171), `hoverIdle` (~6180), `validTabDrag` (~4543), review panel clicks (~4906), tab right-click (~5167), `pollMenuHover` (~792). Leave the places that draw or feed the centered dialog untouched.
- [x] T006 [P] In `src/sidebar.ts` add `View.withRename(state)` where `state` is `{ target: RenameTarget, field: Dialog, message: string | null, fallback: string } | null`, and `fieldRect(target: RenameTarget, workspaces: WorkspaceEntry[]): { x, y, width, message_y } | null` (workspace ids are mapped to slots through `workspaces`; agent rows through the view's own `entries`, so callers must build the view with `withEntries`, i.e. `controller.sidebarView(this.sidebarEntries())`, never `sidebarView([])`) using the same geometry as `hit` (workspace name line at `2 + slot * workspaceRows()` from `workspace_offset`; agent rows from `middle() + 2` using `View.height` and the agent offset), translated through `lists()`. Return `null` when width is 0, the item is not in the list, or its row is outside the visible part of its list. `message_y` is the next line, or the line above when the row is the last visible line of its list. Workspace field width runs from the name start to the right-hand badges; agent field from the name column (`x + 5`) through the name room. Tests in `src/sidebar.test.ts` for visible rows, scrolled-out rows, last-visible-line message placement, width 0, and the drawer view (`drawer = "workspaces"`, where `middle()` is `rows`): a visible workspace row's rect is found.
- [x] T007 In `src/sidebar.ts` draw the field in `drawWorkspaces` (~1010) and `drawAgent` (~1238) when the row matches `rename.target`: write the field text with `writeField` and `View.scroll` from `src/name_dialog.ts` over the name area instead of the name; while empty, write `fallback` in the muted palette token; draw `message` on `message_y` in the error token (the one `name_dialog` uses for failures, `"hot"`), clipped to the sidebar width. Add `renameCursor()` returning the terminal caret escape like `searchCursor` (~802). Tests in `src/sidebar.test.ts` with `draw(...)`/`hostText(...)`: field text replaces name, muted hint on empty, message below/above, a name longer than the field shows its tail with the caret at the end (FR-016).
- [x] T008 In `src/render.ts` add an `inline_rename` field to `Ui` (default `null` in the `Ui` defaults ~243; built from the controller state when the frame is assembled, ~6473 in controller), pass it to the sidebar view via `withRename` (~604-620), treat an open field like the agent search in `noOverlay` (~451) so the pane cursor is hidden, and place the caret with `renameCursor()` after the sidebar draws (next to the `searchCursor` call ~988). In `src/viewer_test.ts` (~69, next to `dialog`) add `renaming: view.inline_rename !== null` and `drawer: view.sidebar_drawer` to the test viewer state. Run `bun test src/render.test.ts`.
- [x] T009 In `src/controller.ts` add `beginInlineRename(target): boolean` and `closeInlineRename()`. `beginInlineRename` closes menus and selection like `prepareName()` (~1581), dismisses the centered dialog; for a workspace target with `sidebar_open === false` after that cleanup it calls `enterSidebar("workspaces")` (~511, opens the drawer) and records `drawer = true` on the session; reveals the row (`revealWorkspace()` / `reveal()`); returns false when `fieldRect` is still null (no sidebar can be shown, for example `enterSidebar` reverted on width 0). Otherwise it picks the prefill (agent: `remembered_names.get(pane)` ?? `p.label || p.agent.name`; workspace: `runtime.workspaces.items[index].custom_name`) and the fallback (agent: `providerName(p.agent)` from `src/mirror.ts`, which handles a null provider; workspace: `basename(cwd) || "/"` as in `src/workspace.ts` ~35), and opens `InlineRename`. Route input to `inline_rename.field` from the same branches that feed `name_dialog`: bytes in `key()` (~3865; 27 → Escape, 13 → Return, 3 → clear, others edit), sequences (~4489), paste (`pasteTarget` ~4005 / `pasteByte` ~4205), copy/cut text field (`textField` ~4034). Put the inline branches before the sidebar focus branches (`key()` ~3758 `if (this.sidebar_focus && !this.prefix)`, sequences ~4423): the drawer keeps the sidebar focused while the field is open, and its keys must not move the sidebar cursor. Compare `field.raw()` before and after each input: if the text changed call `edited()`; then, if `field.overflow` is set, set `message = "Names fit in 80 characters"` (so the flag set by a refused insert is not wiped by `edited()`). Escape closes. Return calls `applyName` (ignored while `saving`): capture `const r = this.inline_rename` before the await and act on the result only if `this.inline_rename === r` afterwards; success closes; an empty agent name closes without a call. Set `dirty = true` on every change. `closeInlineRename()` takes no arguments, never saves, and calls `leaveSidebar()` (~531, which puts the drawer away through `giveKeyboard`) when the session's `drawer` flag is set.

**Checkpoint**: an inline field can be opened from code and edited, saved and cancelled.

---

## Phase 3: User Story 1 - Double-click a row to rename it in place (P1) MVP

**Goal**: Double-click a workspace or agent row, type, Return saves with the dialog's outcome; Escape and click-away cancel.

**Independent Test**: Double-click an agent row, type a name, Return: row and provider get the name. Same for a workspace row.

- [x] T010 [P] [US1] Tests in `src/controller.test.ts` (use `steering()`/`pair()` fixtures, `s.input(bytes("\x1b[<0;X;YM\x1b[<0;X;Ym"))` twice, `setSystemTime`, `recording`): double-click on an agent row opens the field with `p.label || p.agent.name`, caret at end; typing then Return sends `agent.rename` with the typed name; double-click on a workspace row prefills `custom_name` and Return sends `workspace.edit`; Escape sends nothing; keys typed while open do not reach `sendInput`; a press elsewhere closes without sending and still selects the clicked row; a press inside the field changes nothing; a press on the message line closes the field (FR-014a); double-click on a `{headless}` row opens nothing; double-click on an agent whose rename probe is rejected opens nothing (FR-001); double-click on row B while A's field is open opens B; double-click on a workspace's unread badge renames the workspace; while open, the prefix byte and a chord binding do not set `s.prefix` or run an action (FR-011); pasting `"a\nb"` inserts `ab` (FR-007). The rename probe and saves need the extended `recording` from T020's first step; write that extension here if T020 has not run yet.
- [x] T011 [US1] In the sidebar press dispatch of `src/controller.ts` (~5289-5386): for a left press on an agent entry with a `pane` target and `exit === null`, or on a workspace row (including its unread badge), call `clicks.press(target, milliTimestamp(), x, y)` after computing the target. On a double-click, skip the select/switch and the `AgentDrag.init` / `WorkspaceDrag.init` for that press, then: for a workspace call `beginInlineRename(target)`; for an agent first await the same rename probe `openAgentMenu` uses (`call(this.connection, "session.command", { command: { "agent.rename": { target: id } } })`, ~1211) and call `beginInlineRename` only if it succeeds and the pane still exists, otherwise do nothing more (the first press already selected it). The probe never delays the first press (FR-004). Headless and exiting rows call `clicks.reset()`.
- [x] T012 [US1] Click-away in `mouse()` of `src/controller.ts`: when `inline_rename` is open, check every left or right press against `this.sidebarView(this.sidebarEntries()).fieldRect(inline_rename.target, this.workspaceEntries())` before the other handlers that could consume it, including the drawer press branch (~4620 `if (this.sidebar_focus?.drawer && ...)`). Inside the field: consume it, no effect. Elsewhere (including the message line): `closeInlineRename()` without saving, then continue normal dispatch.
- [x] T013 [US1] Close on disappearance in `src/controller.ts`: in `reconcile()` (~5566) close the field when its pane or workspace no longer exists; next to the per-frame drag validity checks (~6393) close it when `fieldRect(target, workspaces)` (view built with the frame's entries) is `null` (sidebar hidden, row scrolled out) or when `this.hasMenu() || this.name_dialog !== null` (a menu, the centered dialog or another overlay opened). Tests in `src/controller.test.ts`: pane removed by snapshot closes field; workspace removed closes field; scrolling the agent list with the wheel until the row is hidden closes it; a snapshot that reorders rows keeps the field on the same item; `sidebar_open = false` closes it; opening a menu closes it.
- [x] T014 [US1] Integration tests: in `tests/smoke.test.ts` double-click a workspace row, send `\x03` (clears the prefilled custom name) then `Edited\r`, the sidebar shows `Edited`. In `tests/agent_menu.test.ts`, using the codex fixture from `test_codex_without_its_daemon_takes_rename_typed_into_an_empty_box` (~235), double-click the agent row, type a name, Return, and assert `/rename <name>` is submitted and the row shows the name (smoke agents are `sleep` processes that cannot be renamed). Use the existing `mouse(button, x, y, release)` helper.

**Checkpoint**: US1 works end to end.

---

## Phase 4: User Story 2 - Single click and drag stay exactly as they are (P1)

**Goal**: No added delay, no rename on a different item, drags unaffected.

**Independent Test**: Click and drag rows; effects happen on the first press; no field opens.

- [x] T015 [P] [US2] Tests in `src/controller.test.ts`: a single left press on an agent row selects it immediately (assert state right after the press, no time advance); a single press on a workspace row switches immediately; two presses 500 ms apart open nothing; press workspace A, the list reorders, a second press within 500 ms at the same coordinates on workspace B opens nothing; press, drag (motion `\x1b[<32;X;YM` to another cell), release, press again quickly on the same row opens nothing and the drag still reorders.
- [x] T016 [US2] In `src/controller.ts` call `clicks.move()` where `AgentDrag`/`WorkspaceDrag` set `dragging = true` (~4840, ~4871, and the wheel-during-drag case), call `clicks.motion(x, y)` for every held-left motion event (button 32) so rows without a drag object (worktree agents, rows that scrolled on the first press, the unread-badge path) also count movement, and call `clicks.reset()` on right presses, key presses (`key()` ~3803 where drags are cancelled) and presses outside sidebar rows.

**Checkpoint**: US1 + US2 pass together.

---

## Phase 5: User Story 3 - "Rename" in the row menu edits the row inline (P2)

**Goal**: Menu Rename and the keyboard route both edit inline; with the sidebar closed, prefix W then `r` opens the workspaces drawer with the field on the current workspace.

**Independent Test**: Right-click a row, Rename: field opens on the row. Close the sidebar, prefix W then `r`: the drawer opens with the field on the current workspace; Escape closes both.

- [x] T017 [P] [US3] Tests in `src/controller.test.ts`: `tabMenuAction("rename")` on an agent context and on a workspace context opens the inline field; prefix W then `r` with the sidebar shown opens the inline field (update the existing test ~675 that expected the dialog); with `s.sidebar_open = false`, `perform({ name: "edit-workspace" })` then `key(114)` sets `s.sidebar_focus?.drawer` to `"workspaces"` and `s.sidebar_open` to true and opens the field on the current workspace (`inline_rename.target` equals `{ workspace: current id }`, `drawer` true); Escape closes the field, `sidebar_open` is false again and `sidebar_focus` is null; Return with a new name sends `workspace.edit` and closes both; a failing `workspace.edit` (recording that throws) keeps field and drawer open with the message; a press on a pane closes both; the field's keys do not move the sidebar cursor; with a controller too narrow for any sidebar (resize so `sidebarView([]).width === 0`), `r` opens the centered dialog (`name_dialog` set, no drawer).
- [x] T018 [US3] In `src/controller.ts` change the agent `"rename"` branch of `tabMenuAction` (~1349) and the workspace `"rename"` path (`beginWorkspace` ~1547 with an id, called ~1435) to call `beginInlineRename(target)` and open today's centered dialog only when it returns false (agent prefill uses `remembered_names` first). Do not change the `rename-tab` binding path (`beginRename` ~1574) or the new-workspace dialog (`beginWorkspace(null)`).
- [x] T019 [US3] Update integration tests that expect the "Rename workspace" dialog for a sidebar row: `tests/smoke.test.ts` (~276 `\x02Wr`, replace `frame_with("Rename workspace")` with a `test.settle` round trip; ~332 `test_workspace_sidebar_create_edit_switch_and_agents`; ~724 `test_workspace_context_menu_rename_close_and_last_workspace`) and `tests/viewers.test.ts` (~754, ~758, ~816 `"\x02Wr"`). They now assert the inline field (the typed name appears on the workspace row; `a.state.renaming` instead of `a.state.dialog` at ~816-821) and keep asserting the same saved result. The inline prefill is not selected, so send `\x03` before typing the new name (otherwise "Edited" is appended to "Project"). Add one case in `tests/viewers.test.ts` that closes the sidebar (the `sidebar` action, prefix `b`), sends `"\x02Wr"`, asserts `state.renaming` and `state.drawer === "workspaces"` (from T008), sends `"\x03Drawer\r"` and asserts the saved name, `state.renaming` false and `state.drawer` null. After this task no test expects the "Rename workspace" dialog for a sidebar row.

**Checkpoint**: menus and double-click share one editing experience.

---

## Phase 6: User Story 4 - A failed agent rename keeps the typed name and says why (P2)

**Goal**: Failures keep the field open with a message; failed agent names are remembered for the next attempt.

**Independent Test**: Busy agent: Return shows the busy message, field stays; click pane, clear prompt, double-click again: field holds the name; Return applies it.

- [x] T020 [P] [US4] First extend the `recording(snapshot)` fixture in `src/controller.test.ts` (~1272) to `recording(snapshot, fail?: (command) => string | undefined)`, throwing `Error(name)` for matching commands (skip if T010 already did). Then add tests with a `recording` that throws `AgentBusy` / `RenameUnavailable` / `NoConversation` / `InvalidName` / an unknown error for `agent.rename` and an error for `workspace.edit`: field stays open with the typed text; `message` equals the trimmed `agentMessage` text (busy: `"<Provider> is busy: rename it once its input box is empty"`), `"Could not rename this agent"` for unknown errors, `"Could not rename this workspace"` for workspace failures; typing clears the message; Return again retries; click-away keeps the remembered name and the next double-click prefills it; Escape drops it; success drops it; pane removal drops it; typing past 80 bytes refuses input and sets `"Names fit in 80 characters"`; Escape while a save is still in flight closes the field, and the late failure neither reopens it nor remembers the name. Add drawing assertions in `src/sidebar.test.ts` if not covered by T007.
- [x] T021 [US4] In `src/controller.ts` implement the inline failure path: on `applyName` failure, if the field is still the same one (see T009), keep it, set `message` to the returned text, and for agents `remembered_names.set(pane, name)`. Delete the remembered name on success, on Escape in a field for that pane, and in `reconcile()` for panes that no longer exist. Never serialize the map.
- [x] T022 [US4] Integration test in `tests/agent_menu.test.ts` next to the existing busy rename case (~235-256): with text in the agent's prompt, double-click its row, type a name, Return: the busy message is shown under the row and the field still holds the name; click the agent's pane (closes the field), clear the prompt, double-click the row again and assert the field is prefilled with the remembered name; Return: the row shows the new name. Also add a "no field opens" assertion to the struck-out Rename case (~258-274): double-clicking that agent's row opens no field.
  - Deviation from plan R11, decided during implementation: a rename probe that fails with `AgentBusy` counts as renamable (a full input box is a passing state), so the double-click opens the field and the agent menu keeps "Rename" enabled; Return then shows the busy message as US4 describes. Other probe errors still open nothing and grey "Rename" out.

**Checkpoint**: all stories work.

---

## Phase 7: Polish & Cross-Cutting

- [x] T023 Run `bun format.ts`, `bun typecheck.ts` and the full `bun test src`; fix failures.
- [x] T024 Run `bun build.ts --test` then `bun integration.ts smoke agent_menu viewers` (rerun a failing suite with `--jobs 1` before investigating); fix failures.
- [x] T025 Walk the manual scenarios in `specs/003-inline-sidebar-rename/quickstart.md` with `bun tools/ui_driver.ts` (two back-to-back `click x y` form a double-click) and record any deviation in the task notes.
  - Walked with `bun tools/ui_driver.ts run current -e ...` on a fresh world (one workspace, one shell pane): double-click on the workspace row shows the field with the folder name as the muted hint, `Edited` + Return renames the row; double-click then Escape keeps the name; double-click then a press on the pane closes the field unsaved; right-click, `r` renames inline (no centered dialog); with the sidebar closed, prefix W then `r` opens the workspaces drawer with the field, Return saves and puts the drawer away (the reopened sidebar shows the new name), Escape puts both away. The agent scenarios (double-click, busy agent with the remembered name, refused probe) need a provider and are covered by `tests/agent_menu.test.ts`. No deviation from the quickstart found.

---

## Dependencies & Execution Order

- Phase 1 → Phase 2 → stories.
- In Phase 2: T002, T003, T006 are parallel; T004 and T005 touch `controller.ts` and run in order; T007 after T006; T008 after T007; T009 after T003-T005, T008.
- US1 (T010-T014) after Phase 2. US2 (T015-T016) after T011. US3 (T017-T019) after T009 and T012. US4 (T020-T022) after T009 and T011.
- Polish after all stories.

## Parallel Opportunities

- Phase 2: `T002`, `T003` (inline_rename.ts sections can be written by one agent; tests separate) and `T006` (sidebar.ts).
- Test-writing tasks marked [P] (T010, T015, T017, T020) can be drafted in parallel with each other, but all edit `src/controller.test.ts`, so merge them one at a time.
- Most implementation tasks edit `src/controller.ts`; run them sequentially.

## Implementation Strategy

- **MVP**: Phases 1-3 (double-click rename with save/cancel) plus Phase 4 to guarantee single clicks are untouched.
- **Then**: US3 (menu inline) and US4 (failure handling, remembered names).
- Commit after each phase with a short message in the repo's style (`area: what changed`).
