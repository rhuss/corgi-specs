# Feature Specification: Workspace Section Tint

**Feature Branch**: `004-workspace-section-tint`

**Created**: 2026-11-02

**Status**: Draft

**Input**: Brainstorm `brainstorm/08-workspace-section-tint.md`. Add an optional, user-tunable background tint to the sidebar's workspace section so it reads as its own area, apart from the agent list.

## Clarifications

### Session 2026-11-02

- Q: With two sliders on the Visual flourishes page, which one do the arrow keys change? → A: The slider under the cursor; up/down moves between them, left/right/Home/End step it by 5 percent like the corgi slider.
- Q: What background does a hovered workspace row get inside the tinted section? → A: Halfway between the tinted section background and the selected tint.
- Q: What does 100 percent on the slider equal? → A: A fixed maximum blend toward the text color (a design constant set in planning), verified by tests on every built-in theme plus a dark and a light terminal background.
- Q: Does the agent list's scope header row (below the rule) belong to the tinted area? → A: No, it is the agent section's header and keeps today's background.
- Q: (plan review) Does the focus outline box inside the section get the tint? → A: Yes, behind the outline glyphs; the outline keeps its color.
- Q: (plan review) Must tiny values (1 to 5 percent) always be visible? → A: Yes, any value above Off changes the color by at least one unit.
- Q: (plan review) Which text colors does a hovered workspace's readings row use? → A: The same as an unhovered plain row. (Superseded in code review: while the tint is on, readings and the status separator use muted instead of faint, hovered or not, to keep at least 4.5:1 contrast. Tint off is unchanged.)
- Q: Workspace rows have no hover highlight today; should they get one? → A: Yes, at every slider value including Off (user decision). At Off it uses the same hover color agent rows already use.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Tell workspaces and agents apart at a glance (Priority: P1)

A user with many workspaces and agents opens setup and goes to the Visual flourishes page. They move the new workspace tint slider up from Off. The background of the whole workspace section in the sidebar changes while they move the slider. On a dark background it gets a little lighter, and on a light background a little darker. The agent section below the split rule keeps its usual background. The user stops at the contrast they like and closes setup. The choice stays in effect the next time Corgi starts.

**Why this priority**: This is the whole feature. Without it the user gets no extra separation beyond the split rule.

**Independent Test**: Set the slider to a nonzero value and check that every workspace section row has a background that differs from the agent section's, and that it shifts lighter on a dark background and darker on a light one.

**Acceptance Scenarios**:

1. **Given** the tint is Off, **When** the user moves the slider to a nonzero value, **Then** the workspace section's background changes to a tinted shade and the agent section's background does not change.
2. **Given** a dark sidebar background, **When** the tint is above Off, **Then** the workspace section is lighter than the agent section.
3. **Given** a light sidebar background, **When** the tint is above Off, **Then** the workspace section is darker than the agent section.
4. **Given** the user is dragging or stepping the slider, **When** its value changes, **Then** the sidebar shows the new tint right away, before setup is closed.
5. **Given** the user set a tint and closed setup, **When** the viewer restarts, **Then** the same tint is in effect.
6. **Given** a higher slider value, **When** compared with a lower one, **Then** the contrast between the workspace and agent sections is at least as large (the slider runs in one direction only).

---

### User Story 2 - Keep the active and hovered workspace easy to spot (Priority: P1)

With the tint at any value, including the maximum, the user can still pick out the active (or selected) workspace and the workspace under the pointer immediately.

**Why this priority**: The anti-goal from the brainstorm. A tint that hides the active workspace makes the sidebar worse, even if it separates the sections.

**Independent Test**: At the maximum slider value, compare the background of the selected row, the hovered row and a plain tinted row. All three must be distinct, and the selected row must stand out from the tinted section at least as much as the hovered row does.

**Acceptance Scenarios**:

1. **Given** the tint is at its maximum, **When** a workspace is active or selected, **Then** its row background differs from the surrounding tinted rows, and by more than a hovered row's does.
2. **Given** the tint is at its maximum, **When** the pointer hovers a workspace, **Then** that row's background differs from both the plain tinted rows and the selected row.
3. **Given** the tint is at any value, **When** a workspace is being dragged, **Then** the dragged row keeps the look it has today (the selected tint and its strong bar).

---

### User Story 3 - Leave it off and see no change (Priority: P2)

A user who never opens the setting, or sets it back to Off, sees the sidebar as it looks today. The one difference is the new workspace row hover (FR-018), which only shows under the pointer.

**Why this priority**: The feature is optional. Existing users must not be surprised by a changed sidebar.

**Independent Test**: With the setting at its default and the pointer away from the workspace rows, render the sidebar and compare it with today's rendering: the output is identical.

**Acceptance Scenarios**:

1. **Given** a user with no saved tint value, **When** the sidebar is drawn, **Then** it is identical to today's sidebar whenever the pointer is not over a workspace row.
2. **Given** the tint is above Off, **When** the user sets the slider back to 0, **Then** the slider reads "Off" and the sidebar is identical to today's whenever the pointer is not over a workspace row.
3. **Given** the tint is Off, **When** the pointer hovers a workspace that is not active, **Then** its rows take the same hover color agent rows use today.

---

### User Story 4 - Try it in a sandbox (Priority: P3)

A developer or reviewer runs `./go.ts --sandbox sidebar` and gets a seeded world with enough workspaces and agents to judge the tint, apart from their own Corgi and settings. The sandbox intro tells them what to try.

**Why this priority**: Requested by the user for testing, and it supplies screenshots for the pull request. It does not change what end users see.

**Independent Test**: Run the sandbox, follow its intro, and confirm the workspace section fills with several workspaces (one active, one with ports, the readings row shown) and the agent section shows several fake agents in different states.

**Acceptance Scenarios**:

1. **Given** a fresh checkout, **When** `./go.ts --sandbox sidebar` runs, **Then** a sandboxed Corgi opens with at least four workspaces and at least four agents in different states, and the user's own Corgi and settings are untouched.
2. **Given** the sandbox is open, **When** the user reads the intro, **Then** it says how to open setup, find the tint slider on Visual flourishes, drag it, hover a workspace, and compare the active row at the maximum.
3. **Given** the sandbox exists, **When** `bun tools/ghostty_screenshot.ts --sandbox sidebar` runs, **Then** it captures that world like any other sandbox.

---

### Edge Cases

- **Workspaces drawer** (the workspace list fills the whole sidebar height): the list area gets the same tint as in the split view.
- **Agents drawer** (only agents shown): no tint is visible, because the workspace section is not drawn.
- **Hidden sidebar** (zero width): nothing to tint; nothing else changes.
- **Framed sidebar layout** (the lists drawn inside a box): the workspace list area inside the frame gets the tint. The frame, its margin and the right border keep today's colors.
- **Split rule**: the rule row between the sections, including its grip, keeps today's background. It marks the edge between the tinted and untinted areas.
- **Right border column**: the border line and the workspace scrollbar drawn in it keep their colors and today's background, so the outline of a focused list still reads the same.
- **Rows that span the section edge** (a workspace's resource row giving way to the rule, empty rows below the last workspace): every cell of the workspace section above the rule is tinted, including empty space, so the section reads as one block.
- **Row animations** (glide and fade of a moving row): these exist only in the agent list, which is untinted, so they are unaffected. Workspace rows do not glide between sections.
- **Theme changes while tinted** (switching between Corgi's theme and the terminal's, or a terminal that changes its background): the tint follows the new background on the next redraw and keeps the direction rule (lighter on dark, darker on light).
- **Terminals without truecolor**: the tint degrades the same way the existing hover and selected tints already do.
- **Invalid saved values** (hand-edited preferences): a value that is not an integer from 0 to 100 falls back to Off, the way corgi brightness falls back to its default.
- **Hovering the active workspace**: it keeps its selected background; hover does not change it.
- **Hover over readings cells and port links**: their existing hover feedback keeps working on top of the row hover.
- **Several viewers on one runtime**: each viewer uses its own saved setting, like the corgi brightness setting.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Setup MUST offer a "Workspace tint" slider on the Visual flourishes page, below the corgi brightness slider.
- **FR-002**: The slider MUST range from 0 to 100 percent. At 0 it MUST read "Off"; above 0 it MUST show the percentage, like the corgi brightness slider.
- **FR-003**: The slider MUST support the same keyboard steps (5 percent per left/right, Home for 0, End for 100) and mouse dragging as the corgi brightness slider. With both sliders on the page, the keys change only the slider under the cursor, and up/down moves the cursor between the sliders.
- **FR-004**: The default value MUST be 0 (Off).
- **FR-005**: At 0 the sidebar MUST render exactly as it does without this feature, except for the workspace row hover of FR-018 under the pointer.
- **FR-006**: Above 0, every cell of the workspace section that today shows the plain sidebar background MUST take a tinted background. Cells that already have a background of their own keep it (see FR-010). The section runs from the sidebar's top row down to, but not including, the split rule. In the workspaces drawer it covers the full list area. This covers empty rows.
- **FR-007**: The agent section (including its scope header row, the New button row and the search row just below the rule), the split rule row, the right border column (including the workspace scrollbar drawn in it) and the frame/margin of the framed layout MUST keep today's background. The keyboard focus outline drawn inside the workspace section keeps its color but sits on the tinted background.
- **FR-008**: The tinted background MUST be a blend of the sidebar background toward the theme's text color. The direction then follows the background on its own: lighter on dark backgrounds, darker on light ones.
- **FR-009**: The strength of the blend MUST grow monotonically with the slider value, and 100 percent MUST map to a fixed maximum blend (a design constant). At every value, measured as color distance: the tinted background MUST be closer to the plain sidebar background than the selected tint is, and the selected row's background MUST be farther from the tinted background than the hovered row's is. This is verified on every built-in theme plus a dark and a light terminal background.
- **FR-010**: The selected/active workspace row and a dragged row MUST keep their own backgrounds on top of the section tint. A hovered workspace row MUST take the color halfway between the tinted section background and the selected tint, so hover stays between the two at every value.
- **FR-011**: Text and markers inside the tinted section (names, status, resource readings, ports, badges) MUST keep their foreground colors and stay readable.
- **FR-012**: The sidebar MUST show the new tint while the slider is being adjusted, before setup closes.
- **FR-013**: The chosen value MUST be saved with the viewer's other preferences and restored at the next start.
- **FR-014**: A saved value that is not an integer from 0 to 100 MUST be read as 0 (Off), matching how the corgi brightness setting falls back to its default.
- **FR-015**: All new user-facing text (slider label, any short description) MUST be translatable through the existing translation catalogs.
- **FR-016**: The project MUST ship a sandbox world named `sidebar` for `./go.ts --sandbox sidebar`. It seeds at least four workspaces (one active, one with listening ports, the readings row on) and at least four fake agents. The world itself drives the fake agents into different states (for example working, blocked, done, idle) and starts a real listener for the ports workspace, so the reviewer does not have to. Its intro describes how to try the tint.
- **FR-017**: The user-facing reference documentation for setup options (the "Settings and troubleshooting" section of `docs/reference.md`) MUST mention the new slider.
- **FR-018**: Every workspace row group (name, status and readings rows) MUST get a hover background while the pointer is over it, at every slider value including Off. It uses the color halfway between the section background (tinted or plain) and the selected tint; at Off this equals the hover color agent rows use today. The active/selected row and a dragged row are not changed by hover.
- **FR-019**: The value shown next to Visual flourishes in setup's list MUST keep showing the corgi brightness as it does today.

### Key Entities

- **Workspace tint preference**: a per-viewer setting holding an integer percentage from 0 to 100. 0 means Off. Stored and restored like the corgi brightness setting.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: With the default setting and the pointer not over a workspace row, the rendered sidebar is byte-for-byte identical to the rendering before this feature, on every layout (split, workspaces drawer, agents drawer, framed).
- **SC-002**: At every slider value above 0, the workspace section background differs from the agent section background, and it is lighter on a dark background and darker on a light background in 100 percent of tested themes (Corgi's own themes plus at least one dark and one light terminal background).
- **SC-003**: At 100 percent, the selected row's background is farther from the plain tinted background than the hovered row's is, and the hovered row's background differs from the plain tinted background, on the same tested themes.
- **SC-004**: Changing the slider value updates the sidebar on the next frame, with no restart needed.
- **SC-005**: A reviewer following the `sidebar` sandbox intro can compare Off and maximum tint within two minutes of starting the sandbox.

## Assumptions

- "Lighter on dark, darker on light" is achieved by blending toward the theme's text color, which contrasts with the background in every supported theme.
- The maximum blend is a design constant chosen in planning, not a user setting.
- Light-background testing uses a terminal profile with a light background. The sandbox itself does not have to fake a light background; automated tests cover the light case by rendering with a light palette.
- The tint is a viewer-side preference only. Other clients and the daemon are not involved.
- Translations for non-English catalogs can follow the project's existing process for new strings (the build warns about missing translations).
