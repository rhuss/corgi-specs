# Feature Specification: Inline Sidebar Rename

**Feature Branch**: `003-inline-sidebar-rename`

**Created**: 2026-10-29

**Status**: Draft

**Input**: User description: "Inline sidebar rename (brainstorm/06-inline-sidebar-rename.md, GitHub issue #42). Double-click a workspace or agent row to rename it in place; menu "Rename" does the same inline edit instead of the centered name dialog; the row text becomes an editable field prefilled with the current name, Return saves, Escape cancels, clicking elsewhere cancels; single-click select and drag unchanged with no added delay (a second click on the same item within the double-click interval and without movement starts the rename); a busy-agent rename failure is shown clearly in the inline field instead of dropping the name; a typed agent name is still sent to the provider as today."

## Clarifications

### Session 2026-10-29

- Q: What should the inline field contain for an agent that has no name yet, where the row shows only the provider name? → A: The same text today's dialog starts with: the pane label, else the agent name, else empty (never the provider name), so confirming without typing cannot set the name to the provider's name.
- Q: What should happen when typing or pasting would make the name longer than the 80-byte limit? → A: The extra input is refused (as in today's dialog) and the field shows "Names fit in 80 characters" on its message line until the next edit.
- Q: What should a click inside the open field do? → A: It keeps the field open and changes nothing (no cursor placement, no new rename, no cancel).
- Q: What should happen to an open field when the sidebar re-lays out (rows reorder, window resizes)? → A: It stays attached to the same item while that item is shown, and closes without saving when the item is removed or the sidebar is hidden.
- Q: Where should a failed-rename message appear, given narrow sidebar rows? → A: On the sidebar line directly below the field, in the error style, clipped to the sidebar width; it clears as soon as the user edits the text.

### Session 2026-10-30

- Q: Where does a workspace rename started from the keyboard (prefix W, then `r`) go while the sidebar is closed? → A: Into the workspaces drawer: it opens with the inline field on the current workspace's row and goes away with the field. Sidebar rows never use the centered dialog; only a window too narrow for any sidebar falls back to it.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Double-click a row to rename it in place (Priority: P1)

A user runs several agents, each in its own worktree. The branch-derived names in the sidebar look alike, so the user tags each workspace and agent with a short name that says what it is for. They double-click the row, the row's text turns into an editable field holding the current name with the cursor at the end, they type the tag and press Return. The row shows the new name as soon as the rename is applied (for providers that rename through a typed command this can take up to about 2 seconds, as today), and the name is the same one a rename through the menu would have set (it reaches the agent's provider for agents and survives a restart).

**Why this priority**: This is the whole point of the feature. Renaming is a frequent action and today it takes a right-click, a menu choice and a centered dialog.

**Independent Test**: Start Corgi with one workspace and one agent. Double-click the agent row, type a new name, press Return, and check the row text and the provider-side session title. Repeat on the workspace row.

**Acceptance Scenarios**:

1. **Given** a sidebar showing an agent row, **When** the user double-clicks that row, **Then** the row becomes an editable field prefilled with the agent's current name (the pane label, else the agent name, else empty), with the cursor at the end of the text.
2. **Given** a sidebar showing a workspace row, **When** the user double-clicks that row, **Then** the row becomes an editable field prefilled with the workspace's custom name (empty when the name follows the folder).
3. **Given** an inline field with edited text, **When** the user presses Return, **Then** the rename is applied with exactly the same outcome as confirming the same text in today's centered rename dialog, and the row shows the new name.
4. **Given** an inline field, **When** the user presses Escape, **Then** the field closes and the row keeps its previous name.
5. **Given** an inline field, **When** the user clicks anywhere outside the field (another row, a pane, empty sidebar space), **Then** the field closes without saving and the row keeps its previous name; the click itself still does what it would normally do.

---

### User Story 2 - Single click and drag stay exactly as they are (Priority: P1)

A user who never double-clicks must not notice anything. Clicking an agent row selects it right away, clicking a workspace row switches to it right away, and dragging rows to reorder them works as before.

**Why this priority**: Double-click detection that delays or breaks the single click would make the most common sidebar interaction worse. The brainstorm lists this as a failure even if the rename works.

**Independent Test**: Click agent and workspace rows and drag them, with and without the feature, and compare: selection, workspace switching and drag reordering happen on the first press with no added delay.

**Acceptance Scenarios**:

1. **Given** a sidebar, **When** the user single-clicks an agent row, **Then** the agent is selected on that press with no waiting for a possible second click.
2. **Given** a sidebar, **When** the user single-clicks a workspace row, **Then** the workspace switches on that press with no waiting for a possible second click.
3. **Given** a sidebar, **When** the user presses a row and drags it, **Then** the drag behaves as it does today and no rename starts.
4. **Given** a user clicks a workspace row and the switch reorders the sidebar, **When** the user clicks again quickly on the screen position where that workspace used to be, but a different item is there now, **Then** no rename starts (the second click acts as a normal single click on whatever is there).
5. **Given** a user clicked one row, **When** they click a different row within the double-click interval, **Then** no rename starts and the second click acts as a normal single click.

---

### User Story 3 - "Rename" in the row menu edits the row inline (Priority: P2)

A user who right-clicks a workspace or agent row and picks "Rename" gets the same inline field on that row instead of the centered dialog. With the sidebar closed, the keyboard route to a workspace rename (prefix W, then `r`) opens the workspaces drawer with the field already on the current workspace's row.

**Why this priority**: Keeps the ways of starting a rename consistent. Lower than P1 because the menu path already works today.

**Independent Test**: Right-click an agent row, choose "Rename", and check that the inline field opens on that row and that Return, Escape and click-away behave as in User Story 1. Repeat for a workspace row. Close the sidebar, press prefix W then `r`: the drawer opens with the field on the current workspace; Escape closes both.

**Acceptance Scenarios**:

1. **Given** the row menu of an agent row, **When** the user picks "Rename", **Then** the inline field opens on that agent's row and no centered dialog appears.
2. **Given** the row menu of a workspace row, **When** the user picks "Rename", **Then** the inline field opens on that workspace's row and no centered dialog appears.
3. **Given** the sidebar is closed, **When** the user opens the workspace menu with prefix W and picks "Rename", **Then** the workspaces drawer opens with the inline field on the current workspace's row.
4. **Given** that field in the drawer, **When** the user presses Return and the rename succeeds, presses Escape, or clicks outside the field, **Then** the drawer goes away with the field; a failed rename keeps both open with the message.

---

### User Story 4 - A failed agent rename keeps the typed name and says why (Priority: P2)

A user renames an agent whose input box currently holds text, so the agent cannot take the rename (it is busy). Instead of the name being dropped, the inline field stays open with the typed text, and a clear message below the field says the agent is busy and the rename can be retried once its input box is empty. To empty the input box the user has to work in the agent's pane, which closes the field. Corgi remembers the typed name for that agent, so the next time the user starts a rename of that agent, the field opens with the remembered name and one Return applies it.

**Why this priority**: Double-click makes renaming more frequent, so this failure comes up more often. Today the dialog closes and the typed name is lost.

**Independent Test**: Type some text into an agent's prompt without sending it, double-click its row, type a name and press Return. Check that the field stays open with the name and shows the busy message. Click the agent's pane, clear its prompt, double-click the row again, and check that the field opens with the typed name and that Return applies it.

**Acceptance Scenarios**:

1. **Given** an agent that cannot take a rename because its input box is not empty, **When** the user confirms a name in the inline field, **Then** the field stays open, keeps the typed text, and shows a message saying the agent is busy and to retry once its input box is empty.
2. **Given** that failed state, **When** the user clicks the agent's pane (the field closes), empties its input box, and starts a rename of that agent again, **Then** the field opens prefilled with the remembered name, and Return applies the rename and closes the field.
3. **Given** that failed state, **When** the user presses Escape, **Then** the field closes, the agent keeps its previous name, and the remembered name is discarded.
4. **Given** that failed state, **When** the user presses Return again while the agent is still busy, **Then** the field stays open with the same message.
5. **Given** a rename that fails for another known reason (the agent cannot be renamed from outside, has no conversation yet, or the name is too long or has more than one line), **When** the user confirms, **Then** the field stays open with the typed text and shows the same explanation the product gives for that reason today.

---

### Edge Cases

- The item being edited goes away while the field is open (the agent exits or is closed, the workspace is closed): the field closes without saving.
- The sidebar layout changes while editing (resize, rows reorder because another agent changes state): the field stays attached to the same item. If the item is removed or the sidebar is hidden, the field closes without saving. It never moves to a different item.
- The name is longer than the visible row width: the field scrolls horizontally so the cursor stays visible; the stored name is not cut to the row width.
- Typing or pasting would exceed the existing name limit (80 bytes): the extra input is refused and the field shows "Names fit in 80 characters" on its message line until the next edit. Line breaks in pasted text are not inserted, as in today's dialog.
- Return with unchanged text: treated like confirming the unchanged name in today's dialog (no visible change).
- Return with empty text: same outcome as confirming empty text in today's centered dialog for that row kind.
- A double-click on a row while another row's inline field is open: the open field closes without saving (click-away), and the double-click then starts editing the new row.
- A click inside the open field (including a third quick click after a double-click): the field stays open and nothing changes.
- Keyboard input while the field is open goes to the field only; nothing reaches the focused terminal pane.
- The edited row is scrolled out of the visible sidebar list (for example with the mouse wheel): the field closes without saving.
- The field is on the last visible line of its list, so there is no line below it for a message: the message appears on the line above the field instead.
- A double-click on a workspace row's unread badge: renames the workspace like a double-click anywhere else on the row (the first press still jumps to the unread agent, as today).
- A double-click on an agent row that cannot be renamed (a headless agent row, or an agent whose menu greys out "Rename"): no field opens; both presses act as normal single clicks.
- A press on a row of the folded sidebar's drawer while no field is open: as today it opens the row and puts the drawer away, so no double-click can form there.
- The window is too narrow for any sidebar: "Rename" from the keyboard-opened workspace menu opens the centered dialog as today, since there is no row to edit.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Double-clicking an agent row in the sidebar MUST start an inline rename of that agent on its row, when that agent can be renamed today (a pane-backed agent whose row menu offers an enabled "Rename"). On any other agent row a double-click MUST NOT open a field.
- **FR-002**: Double-clicking a workspace row in the sidebar MUST start an inline rename of that workspace on its row.
- **FR-003**: A double-click MUST be recognized only for two left-button presses where the second lands on the same item (same workspace or agent identity, not the same screen position) within 500 ms of the first, and no drag movement happened between the two presses.
- **FR-004**: The first press of every click MUST keep its current effect with no added delay: selecting an agent, switching workspace, and starting a drag.
- **FR-005**: Choosing "Rename" in an agent row's menu or a workspace row's menu MUST start the same inline rename on that row instead of opening the centered rename dialog. When the workspace menu was opened by a key binding while the sidebar is closed, "Rename" MUST open the workspaces drawer with the field on that workspace's row, and the drawer MUST go away when the field closes. Only when no sidebar can be shown at all (the window is too narrow for one) MUST "Rename" fall back to the centered dialog as today.
- **FR-006**: The inline field MUST replace the row's name text in place and show a visible cursor at the end of the text. It MUST be prefilled with the same text today's dialog starts with: for a workspace its custom name (empty when the name follows the folder, so confirming unchanged text does not pin the folder name), for an agent the pane label, else the agent name, else empty (never the provider name). While the field is empty it MUST show the name the row falls back to (the folder name for a workspace, the provider name for an agent) as a muted hint.
- **FR-007**: The inline field MUST support the same text editing as today's centered rename dialog (typing, deleting, moving the cursor, pasting single-line text). Input that would exceed the 80-byte name limit MUST be refused, and the field MUST show the notice "Names fit in 80 characters" on the message line from FR-014a, cleared on the next edit.
- **FR-008**: Pressing Return MUST apply the rename with the same outcome as confirming the same text in today's centered rename dialog for that row kind. For agents this includes sending the typed name to the agent's provider exactly as today.
- **FR-009**: Pressing Escape MUST close the field without changing the name.
- **FR-010**: Clicking anywhere outside the field MUST close it without saving. The click MUST still have its usual effect. Clicking inside the field MUST keep it open and change nothing.
- **FR-011**: While the field is open, all keyboard input MUST go to the field: it MUST NOT reach any terminal pane, and key bindings (including prefix and chord bindings) MUST be inactive, as they are while today's dialog is open.
- **FR-012**: When applying an agent rename fails because the agent is busy, the field MUST stay open, keep the typed text, and show a message telling the user the agent is busy and to retry once its input box is empty.
- **FR-013**: When applying a rename fails for any other reason, the field MUST stay open, keep the typed text, and show an explanation: for the known agent reasons (the agent cannot be renamed from outside, it has no conversation yet, the name is invalid) the same text the product gives for that reason today; for any other agent error "Could not rename this agent"; for a failed workspace rename "Could not rename this workspace".
- **FR-014**: After a failed rename, pressing Return again MUST retry with the current text; Escape and click-away MUST still cancel.
- **FR-014a**: The failure message from FR-012 and FR-013 MUST appear on the sidebar line directly below the field, or on the line above it when the field is on the last visible line of its list, in the error style, clipped to the sidebar width. It MUST clear as soon as the user edits the text. A click on the message line counts as a click outside the field.
- **FR-014b**: When an agent rename fails, Corgi MUST remember the typed name for that agent. The next inline rename of that agent MUST be prefilled with the remembered name instead of the current name. The remembered name MUST be discarded when a rename of that agent succeeds, when the user presses Escape in a field for that agent, or when the agent goes away. It is kept only while Corgi runs and is never persisted.
- **FR-015**: If the sidebar re-lays out while editing, the field MUST stay attached to the same item. If that item is removed from the sidebar, scrolled out of the visible list, or the sidebar is hidden, the field MUST close without saving and MUST NOT carry over to another item.
- **FR-016**: Names longer than the visible row width MUST stay fully editable, with the visible part of the field following the cursor.
- **FR-017**: The tab rename binding and command entries that rename a tab MUST keep their current behavior (the centered dialog); this feature does not change them. The workspace menu opened by a key binding follows FR-005.
- **FR-018**: Rows other than workspace and agent rows MUST keep their current rename behavior.

### Key Entities

- **Inline rename session**: the one row being edited at a time. It knows which item is edited (workspace or agent, by identity), the current text and cursor position, the visible scroll offset, an optional error message from the last failed attempt, and whether it opened the workspaces drawer. There is at most one at a time, and it is never persisted.
- **Remembered name**: a name whose rename failed, kept per agent (by identity) so the next rename of that agent starts with it. In memory only; discarded on success, on Escape, or when the agent goes away.
- **Click history**: the previous press on a sidebar row, its item identity, when it happened, and whether the pointer dragged after it. Used only to recognize a double-click.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Renaming a workspace or agent takes one double-click, the typed name and Return (down from right-click, a menu choice, typing and Return in a separate dialog).
- **SC-002**: Single-click select, workspace switching and drag start show no added delay: their effect is visible on the first press, as today.
- **SC-003**: In 100% of test runs where a second click lands on a different item than the first (including after a workspace switch reorders rows), no rename starts.
- **SC-004**: A name set inline is identical, in what the sidebar shows, what the provider receives and what survives a restart, to the same name set through today's dialog.
- **SC-005**: When a rename fails at the moment Return is pressed, the typed name is never lost: 100% of such failed attempts leave the field open with the typed text and a visible explanation.

## Assumptions

- The double-click interval is fixed at 500 ms, close to common desktop defaults. Corgi receives clicks as individual presses, so it recognizes double-clicks itself.
- "No movement" means no drag happened between the two presses: the pointer did not move enough to start a row drag.
- Clicking elsewhere cancels instead of saving, so a half-typed name is never committed by accident (decision from the brainstorm).
- Sidebar rows never use the centered dialog once this ships; the tab rename keeps it. The one exception is a window too narrow for any sidebar.
- The way names are stored, sent to providers and kept stable is unchanged. Typed agent names already outrank automatic provider titles, and typed workspace names do not follow the folder.
- Out of scope: a separate tag shown next to the automatic name (approach B in the brainstorm), and closing the gap where a rename further back than the last 256 KB of a transcript is not seen on reopen.
- Other sidebar row kinds and the fork-naming dialog are not part of this change.
