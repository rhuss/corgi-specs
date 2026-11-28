# Feature Specification: Trick title-row items

**Feature Branch**: `011-tricks-title-item`

**Created**: 2026-11-22

**Status**: Draft

**Input**: Brainstorm `corgi-voice/brainstorm/03-sidebar-voice-icon.md`, approach A, Corgi deliverable only: a general Tricks feature that lets any trick place one short item, optionally pressable, in the sidebar title row, left of `[ + ]`. Stacked on `tals/corgi:tricks` (#74).

## Context

Tricks (#74) can decorate agent rows, popovers and panes, and draw independent overlay cards inside the pane area. Nothing lets a trick show a small, always-visible status in Corgi's own chrome. The sidebar title row (corgi badge, "workspaces" title, optional workspace scope selector, `[ + ]`, `<`) is the one fixed spot every viewer shows. #36 once drew a voice indicator there (`♫` left of `[ + ]`, accent and bold while listening, faint while muted, a click toggled mute). That code was removed with the rest of voice support.

This feature gives that spot to Tricks in a general form. Corgi learns about "a trick's title-row item" and nothing else: no knowledge of voice, sockets or any particular program. The first consumer is an external voice trick, built separately against this API.

## Clarifications

### Session 2026-11-22

- Q: How does a keyboard-focused title item show its focus, given it has no bracket chrome? → A: Reverse video over the item's cells, the same focus style trick buttons use.
- Q: May a title item be pressed while a built-in menu, dialog or the dimmed-sidebar `[ + ]` call to action is open? → A: No. Items stay drawn so the row does not shift, but they take no clicks or keyboard focus while built-in UI has input, as covered trick buttons do today.
- Q: May the title shorten for items while the workspace scope selector is shown? → A: Yes, as without the selector; the selector keeps its width and moves left with the title (default width 28 with `all ▾` otherwise leaves no room).
- Q: What does the title row show while the viewer's home daemon is disconnected or reconnecting? → A: No items; they reappear from the daemon's next drawing list after it reconnects. Items from other daemons never stand in.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A trick shows a status glyph in the title row (Priority: P1)

A trick author wants a lasting, glanceable status (a recording dot, a sync state, a build light) without covering terminal content. The trick draws a title item with one or two glyphs and a color. Every viewer of that daemon shows it in the sidebar title row, just left of `[ + ]`, and updates it when the trick redraws.

**Why this priority**: The status display is the core value; a press action is useless without it.

**Independent Test**: Install a trick that draws a title item `●` in the `hot` color; open a viewer and see `●` left of `[ + ]`; have the trick redraw it in `faint`; the color changes without any other title-row change. Remove the item; the title row looks exactly as before the trick ran.

**Acceptance Scenarios**:

1. **Given** no trick draws a title item, **When** a viewer draws the sidebar, **Then** the title row is identical, cell for cell, to the row before this feature.
2. **Given** a running trick, **When** it draws a title item `♫` with color `accent` and bold, **Then** every viewer attached to that daemon shows `♫` in that style left of `[ + ]` within one redraw.
3. **Given** a shown title item, **When** the trick replaces it with different text or color under the same key, **Then** viewers show the new item in the same place.
4. **Given** a shown title item, **When** the trick clears it, or the trick exits, crashes, is disabled, removed or reloaded, **Then** the item disappears and the title row returns to its normal layout.

---

### User Story 2 - Pressing the item runs the trick's action (Priority: P1)

The trick author wants a click on the item to do something (toggle mute, open a card, refresh). The item carries an action. A click on its cells, or keyboard activation through the existing trick-button focus (`prefix U`, Tab, Enter), delivers the existing press event to the owning trick, with the viewer that pressed it.

**Why this priority**: The first consumer (voice mute toggle) needs it, and it is what distinguishes the item from decorative text.

**Independent Test**: A raw JSONL trick draws a pressable title item and logs every `ui.press` it receives; click the item and see exactly one press with the drawing's action ID and the pressing viewer's ID. A code trick does the same with a callback.

**Acceptance Scenarios**:

1. **Given** a pressable title item, **When** the user clicks any of its cells, **Then** the owning trick receives one press for that item's action and no other trick receives anything.
2. **Given** a pressable title item, **When** the user focuses trick controls with `prefix U` and moves focus to the item, **Then** the item shows a visible focus state, and Enter or Space presses it.
3. **Given** a non-pressable item, **When** the user clicks it, **Then** nothing is delivered and the click does not fall through to the title, scope selector or `[ + ]`.
4. **Given** the viewer shows a remote machine, **When** the user presses a title item owned by the home daemon's trick, **Then** the press reaches that trick and the viewer keeps showing the remote machine.
5. **Given** a press on an item that was replaced or removed since the frame was drawn, **When** the press arrives, **Then** it is ignored, as stale presses are for other trick controls.

---

### User Story 3 - The title row stays usable when space is tight (Priority: P2)

A user with a narrow sidebar, a workspace scope selector, or several tricks with title items still needs the title, the scope selector, `[ + ]` and `<` to work. Title items yield space first and are dropped whole, never cut in half and never drawn over Corgi's own controls.

**Why this priority**: Crowding the title row breaks Corgi's own controls; this protects them but only matters once items exist.

**Independent Test**: With two tricks drawing items, shrink the sidebar column by column and watch the row: the title shortens first to its minimum, then the last item in the order disappears, then the other, while `[ + ]` and `<` remain in place and clickable at every width.

**Acceptance Scenarios**:

1. **Given** a title item and enough room, **When** the sidebar narrows, **Then** the title shortens with an ellipsis down to its minimum (four cells plus the ellipsis, "work…" in English) before any item is dropped.
2. **Given** the title is at its minimum and the row is still too narrow, **When** the sidebar narrows further, **Then** items are dropped whole in reverse order, and no item is ever truncated.
3. **Given** the workspace scope selector is shown (for example `all ▾` at the default sidebar width), **When** items are drawn, **Then** they sit between the scope selector and `[ + ]`, the title shortens to make room while the selector keeps its width and moves left with it, and items that still do not fit are dropped.
4. **Given** any sidebar width or layout, **When** items are present, **Then** `[ + ]` and `<` occupy the same cells and respond to clicks exactly as without items, and the scope selector keeps its width and responds to clicks where it is drawn.
5. **Given** the framed sidebar layout, **When** items are present, **Then** they follow the same placement and drop rules relative to the framed title row, including when the row is redrawn over a dimmed sidebar.

---

### User Story 4 - Raw JSONL and code tricks use the same model as overlays (Priority: P2)

A trick author who already knows overlays finds the title item where they expect it: a new drawing kind set and cleared by key, through `ui.set`/`ui.remove` for raw programs and `corgi.draw`/`corgi.clear` for code tricks. `docs/tricks.md` explains it with an example.

**Why this priority**: Upstream acceptance depends on a small API that matches #74's existing shapes.

**Independent Test**: Follow `docs/tricks.md` to write a code trick and a raw trick that each draw a pressable title item; both work without reading Corgi's source.

**Acceptance Scenarios**:

1. **Given** a raw program, **When** it sends `ui.set` with a view of kind `title`, spans and an optional action, **Then** the item appears; `ui.remove` with the same key clears it.
2. **Given** a code trick, **When** it calls `corgi.draw(key, { kind: "title", text, color, press })`, **Then** the item appears and `press` runs on activation in the trick's serial queue, like a button callback; `corgi.clear(key)` clears it.
3. **Given** a malformed title view (too wide, newlines, nested layout, unknown field, a second title item from the same trick), **When** the trick sends it, **Then** the command fails with `TitleTooWide`, `InvalidTitle` or `TitleExists` and the trick's prior drawings stay intact.

### Edge Cases

- The sidebar is collapsed, hidden, or shows only the agents drawer: no title row is drawn, so no items are shown or hit-tested.
- The sidebar is so narrow that even the minimum title leaves no room for the first item and its gap: all items are dropped.
- An item contains a bundled brand icon: it counts as two cells and follows the same fit rules; it is never half-drawn.
- An item is redrawn identically: no update is sent to viewers.
- Two tricks draw items: both show, in a stable order that does not change when either redraws or reloads.
- A trick tries to draw a second title item under another key while its first exists: rejected, the first stays.
- An older viewer that does not know the `title` kind: it omits the item and keeps working; nothing else in the trick's drawings is lost.
- A viewer showing a remote machine: the title row shows the home daemon's items, not the remote daemon's.
- The `[ + ]` call-to-action highlight (`create` mode) is active, or a built-in menu or dialog is open: items keep their own style, stay in place, and take no input.
- The home daemon disconnects: its items disappear until it reconnects and resends its drawings.
- Theme change or resize: items recolor and re-fit without calling trick code.

## Requirements *(mandatory)*

### Functional Requirements

**Drawing model**

- **FR-001**: Tricks MUST be able to draw a *title item*: a new drawing kind `title`, set and replaced by key and removed by key, alongside the existing `overlay` and `decorate` kinds.
- **FR-002**: A title item MUST consist of one line of styled spans (text with optional color, bold, italic, or a bundled brand icon) and an optional press action. It MUST NOT accept rows, columns, nested buttons or multiple lines.
- **FR-003**: A title item's display width MUST be between 1 and 4 cells, measured when the item is set with Corgi's standard display-width rules (Ghostty codepoint widths; a brand icon counts as two). Wider or empty items MUST be rejected when set, not truncated when drawn. A viewer whose own measurement exceeds the room it has drops the item rather than truncating it.
- **FR-004**: Each trick MUST hold at most one title item at a time. Setting a title item under a different key while one exists MUST fail and leave the existing item unchanged; replacing it under the same key MUST succeed.
- **FR-004a**: Invalid title items MUST fail with named errors: `TitleTooWide` (wider than 4 cells), `TitleExists` (a second title item from the same trick), and `InvalidTitle` (an empty item, or title-specific shape errors such as layouts or nested buttons). Span and field errors shared by all drawing kinds (unknown fields, control characters, invalid spans) keep their existing names. Raw programs receive them as command errors; code tricks get them thrown synchronously from `corgi.draw`. Prior drawings stay intact.
- **FR-005**: Raw JSONL programs MUST set the item with `ui.set` (`view.kind = "title"`, `spans`, optional `color` as the default for uncolored spans, optional `action` and `slot`) and clear it with `ui.remove`. The action ID rules (length, characters, per-revision uniqueness, daemon namespacing) MUST match those for buttons, and every place that collects, namespaces or checks a drawing's actions (stale-press checks, owner lookup) MUST include a title item's action.
- **FR-006**: Code tricks MUST set the item with `corgi.draw(key, { kind: "title", text | spans, color?, press? })`, where `text` is the same bounded inline Markdown as other trick text and `press` is a callback. `color` is the default for spans without their own color, as in FR-005. `corgi.clear(key)` MUST clear it.
- **FR-007**: Title items MUST count toward the trick's existing drawing count and total UI state budget, and MUST obey the existing per-span and markup limits.

**Placement and fitting**

- **FR-008**: Viewers MUST draw title items in the sidebar title row left of `[ + ]`. Each shown item takes its width plus one mandatory blank cell on its `[ + ]` side; the title (or scope selector) keeps at least one blank cell before the first item. Gaps never shrink: an item whose cells and gap do not fit is dropped.
- **FR-009**: With several items, the order MUST be stable and deterministic: by trick ID, the first nearest the title and the last nearest `[ + ]`. The daemon MUST send title items to viewers in that order, so viewers need no owner information. Redrawing an item, or reloading a trick, MUST NOT change the order.
- **FR-010**: Without the workspace scope selector, the title MAY shorten with an ellipsis to make room for items, down to a minimum of at most four cells, never splitting a wide character, plus the ellipsis (or the whole title when shorter), in every corgi badge variant (none, emoji, image) and every locale. Items are dropped whole, last in the order first, only once the title is at that minimum; when even the minimum title leaves no room for the first item and its gap, all items are dropped.
- **FR-011**: With the workspace scope selector shown, items MUST go between the selector and `[ + ]`. The title MAY shorten as in FR-010 (to the same minimum) and the selector moves left with it, keeping its full width; items that still do not fit MUST be dropped whole, last in the order first.
- **FR-012**: The cells and click targets of the corgi badge, `[ + ]` and `<` MUST be identical with and without items, and the scope selector MUST keep its width and stay clickable where it is drawn, at every sidebar width, in the plain and the framed sidebar layouts.
- **FR-013**: No title items MUST be drawn or hit-tested while the title row itself is not shown (collapsed or hidden sidebar, agents-only drawer).
- **FR-014**: When no item is shown (none drawn, all dropped, or none received), the title row MUST render exactly as it does without this feature.
- **FR-015**: A title item's text color MUST default to a muted text color when the trick gives none; trick colors MUST resolve through the viewer's theme as other trick colors do.

**Press handling**

- **FR-016**: A pressable item's full width MUST be its click target, without added bracket chrome. It MUST join the existing trick-control keyboard focus cycle (`prefix U`, Tab/Shift-Tab, arrows, Enter/Space, Esc), ahead of other trick controls and in FR-009 order, and show reverse video over its cells while focused, as trick buttons do.
- **FR-016a**: While a built-in menu or dialog has input, or the title row is redrawn over a dimmed sidebar, items MUST stay drawn but MUST NOT accept clicks or keyboard focus.
- **FR-017**: Pressing an item MUST deliver the existing press event (`ui.press` with `action` and `viewer`) to the owning trick process only, sending it straight to the home daemon; code tricks MUST run the `press` callback in their serial queue with the same deadline and limits as button callbacks.
- **FR-018**: Pressing a title item MUST NOT change which machine, workspace, agent or pane the viewer shows. This deliberately differs from overlay and decoration buttons, whose press switches the viewer to the owning machine.
- **FR-019**: A click on a non-pressable item, or on the blank cells between items, MUST do nothing and MUST NOT be routed to the title, scope selector or `[ + ]`.
- **FR-020**: Presses on items that have since been replaced or removed, or whose trick has stopped, MUST be ignored.

**Lifetime, machines and compatibility**

- **FR-021**: A trick's title item MUST be cleared when the trick clears it, exits, crashes, exceeds a budget, is disabled, is removed, or is reloaded, in the same way as its other drawings.
- **FR-022**: A viewer's title row MUST show the title items of its home daemon (the daemon it attached to first), regardless of which machine it currently shows. Title items drawn by tricks on other daemons MUST NOT appear in that viewer's title row. When the home daemon's connection drops, the viewer MUST clear that daemon's title items, so the row shows no items while it is disconnected or reconnecting; they return with the daemon's next drawing list.
- **FR-023**: Title items MUST travel on the existing viewer trick-drawing channel as an additive drawing kind, and on an optional additive `tricks` list in `session.snapshot` replies so a viewer gets its home daemon's items while it shows another machine. Viewers that do not understand the kind MUST ignore it without failing and without dropping the daemon's other drawings. No runtime, viewer, checkpoint or handoff protocol version changes; no saved-state change.
- **FR-024**: Theme changes, resizes, hover and redraws MUST NOT call trick code; identical redraws MUST send no update.

**Documentation and tests**

- **FR-025**: `docs/tricks.md` MUST document the title item for code and raw tricks (fields, limits, placement, drop order, press behavior, home-daemon rule) with a short example, and the bundled tricks authoring skill MUST mention it.
- **FR-026**: Unit tests beside the changed modules MUST cover validation, placement and drop order across widths with and without the scope selector, the framed layout, hit testing, and the unchanged title row when no item exists.

### Key Entities

- **Title item**: a drawing owned by one trick, keyed like other drawings; one line of spans, width 1 to 4 cells, optional action (and keyboard slot). Lives only while its trick runs.
- **Home daemon**: the daemon a viewer attached to first; the source of the title items that viewer shows.
- **Title row**: Corgi's sidebar header (corgi badge, title, optional scope selector, items, `[ + ]`, `<`), in the plain or framed sidebar layout.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A trick's title item appears in, changes in, and disappears from every attached viewer within one second of the trick setting, replacing or clearing it.
- **SC-002**: At every width the sidebar can take, up to 60 columns, with 0, 1 and 2 items and with and without the scope selector, `[ + ]`, `<` and the scope selector keep the same cells and click behavior as with no items (verified across all widths by tests).
- **SC-003**: No item is ever drawn partially: at every tested width each item is either complete or absent.
- **SC-004**: One click on a pressable item delivers exactly one press to its trick, and zero presses to any other trick; a click on a non-pressable item delivers none.
- **SC-005**: With no trick drawing a title item, the rendered title row is byte-for-byte identical to the row before the feature, in plain and framed layouts.
- **SC-006**: A trick author can add a pressable title item to a code trick or a raw trick by following `docs/tricks.md` alone, in under 15 lines of trick code.
- **SC-007**: The whole existing unit test suite passes unchanged; the change adds no protocol or saved-state version bump.

## Assumptions

- The work branches from `tals/corgi:tricks` (#74, head `2f0c206d`) and is offered upstream as a PR with that base; the Tricks API may still move before #74 merges.
- The first adopted machine of a viewer is its home daemon; tricks on remote daemons keep their overlays and decorations but do not reach the title row. Showing remote items is a possible later extension.
- "One item per trick" is enough for known uses; tricks needing more can compose glyphs in the 4-cell budget.
- The press mechanism, action namespacing, stale-press checks and keyboard focus cycle from #74 are reused, except that a title-item press does not switch machines (FR-018).
- #36's indicator (branch `005-voice-transcripts`: `voiceLabel()`, the `voice_on`/`voice_off` styles and the `voice` hit tag) is the visual and layout reference; none of its voice-specific code returns.
- Hover tooltips, animation, per-viewer items and items in other chrome (tab bar, status line) are out of scope.
- The corgi-voice trick that consumes this API is out of scope and lives in the corgi-voice repo.
