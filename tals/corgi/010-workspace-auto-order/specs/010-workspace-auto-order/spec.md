# Feature Specification: Auto-order workspaces by activity

**Feature Branch**: `010-workspace-auto-order`

**Created**: 2026-11-17

**Status**: Draft

**Input**: Brainstorm `corgi-specs/brainstorm/15-workspace-auto-order.md`: an opt-in auto-order mode for the sidebar's workspace list. Recently used workspaces stay on top in a stable order, idle ones sink and fade, long-idle ones are archived automatically, and the clocks pause while nobody is working.

## Clarifications

### Session 2026-11-17

- Q: Which user input counts as "typing" in a workspace? → A: Keyboard input and pastes delivered to one of its panes, including voice dictation typed into a pane; mouse clicks, scrolling and text selection do not count.
- Q: Do headless agents (agents without a pane) count toward a workspace's activity? → A: Yes; any agent that belongs to the workspace counts while working, with or without a pane.
- Q: How often must groups and the fade follow the clocks? → A: Group changes appear within 2 seconds of a threshold crossing; the fade advances in a small fixed number of discrete gray steps (5 steps) rather than continuously, so rows are redrawn only when a step changes.
- Q: Must the darkest gray stay readable? → A: Yes, but it may go below the palette's `faint` text: the darkest step is the dim gray Corgi already uses for napping agents (`faint` blended halfway toward the background), so a workspace about to be archived reads as very dark gray (decided after plan review).
- Q: Should automatic archiving leave a trace for troubleshooting? → A: Yes; the daemon log records every auto-archive, and records a blocked auto-archive once per workspace and reason, not on every check.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Active workspaces stay on top in a stable order (Priority: P1)

A user with many workspaces turns on auto-order. Workspaces they are working in (an agent working, or the user typing in one of its panes, within the last "stale after" period) form an **active group** at the top of the workspace list. Workspaces idle for longer form a **stale group** below it, sorted so the most recently active is first and the longest idle is last. While a workspace stays in the active group, its position does not change, even when its agents switch between working, ready and idle. A workspace that becomes active again after being stale moves to the end of the active group.

**Why this priority**: This is the core of the feature: current work stays put and in reach, old work sinks out of the way. Everything else builds on the two groups.

**Independent Test**: In a sandbox with several workspaces and fake agents, turn auto-order on with a short "stale after", let some workspaces go quiet and keep others busy, and check the list order: busy ones on top in unchanged order, quiet ones below sorted by idle time; then wake a stale one and check that it lands at the end of the active group.

**Acceptance Scenarios**:

1. **Given** auto-order is on and workspaces A, B, C are active in that order, **When** B's agent goes from working to idle and back several times within "stale after", **Then** the order stays A, B, C.
2. **Given** auto-order is on and workspace D has been idle longer than "stale after", **When** the list is shown, **Then** D is in the stale group, below every active workspace.
3. **Given** stale workspaces E (idle 30 min) and F (idle 2 h), **When** the list is shown, **Then** E is above F.
4. **Given** active workspaces A, B and stale workspace F, **When** an agent in F starts working or the user types in one of F's panes, **Then** F moves to the end of the active group (A, B, F).
5. **Given** active workspaces A, B, C, **When** C has had no activity for longer than "stale after", **Then** C leaves the active group and A, B keep their order.
6. **Given** auto-order is on, **When** the user creates a new workspace or unarchives one, **Then** it appears at the end of the active group.
7. **Given** auto-order is on, **When** the user drags an active workspace to a new place within the active group, **Then** the new order is kept; **When** the user tries to drag a stale workspace, or drop a workspace into the stale group, **Then** the move is not accepted and the order is unchanged.
8. **Given** auto-order is off, **When** the user works across workspaces, **Then** the list keeps today's manual order and no workspace fades or is archived automatically.

---

### User Story 2 - Breaks don't age anything (Priority: P1)

The user steps away for lunch or overnight. After "pause after" with no activity anywhere (no agent working in any workspace and no typing in any pane and no prompt submitted to the Corgi prompt), all idle clocks freeze. When activity resumes anywhere, all clocks continue from where they stopped. The time away does not push active workspaces into the stale group or stale ones toward archiving.

**Why this priority**: Without the pause, every lunch break demotes all current work and every night archives it, which makes auto-order harmful. It ships together with Story 1.

**Independent Test**: With "pause after" at 1 minute and "stale after" at 3 minutes, stop all activity for 10 minutes, then type in one workspace; check that workspaces that were active before the break are still active and that no idle time beyond the first minute of the break was counted.

**Acceptance Scenarios**:

1. **Given** "pause after" is 5 minutes and "stale after" is 10 minutes, and workspace A was last active 2 minutes before the user left, **When** nothing happens anywhere for 60 minutes and the user then types in workspace B, **Then** A's idle time is 7 minutes (2 before leaving plus 5 until the pause), A is still in the active group, and its clock resumes from 7 minutes.
2. **Given** an agent in workspace A keeps working for 2 hours after the user leaves, **When** the agent finishes and nothing else happens, **Then** the clocks keep running until "pause after" has passed since the agent finished, and then freeze.
3. **Given** the clocks are paused, **When** the pause is detected, **Then** no workspace changes group or position because of it (the pause never applies backwards to the quiet period before it was detected).
4. **Given** the daemon was stopped for a period, **When** it starts again, **Then** the time it was down does not count as idle time.

---

### User Story 3 - Stale workspaces fade with age (Priority: P2)

In the stale group, a workspace's name is drawn in a gray that gets darker the longer it has been idle. A workspace that just became stale is visibly dimmer than an active one; one close to being archived is drawn in a very dark gray. The user can tell at a glance how old each stale workspace is and which are about to be archived.

**Why this priority**: The fade turns the order into something readable at a glance and warns before auto-archive, but the ordering alone already delivers value.

**Independent Test**: In a sandbox with stale workspaces at several idle ages, take screenshots on a dark and a light terminal theme and check that the name color steps from slightly dimmed to very dark in idle order, and that active workspaces use the normal color.

**Acceptance Scenarios**:

1. **Given** auto-order is on, **When** a workspace is in the active group, **Then** its name uses the normal workspace text color.
2. **Given** two stale workspaces with different idle times, **When** they are shown, **Then** the one idle longer is drawn in a darker or equal gray.
3. **Given** a workspace that just crossed "stale after", **When** it is shown, **Then** it is visibly dimmer than an active workspace.
4. **Given** a workspace whose idle time reached "archive after" but that cannot be archived (see Story 4), **When** it is shown, **Then** it uses the darkest gray.
5. **Given** the selected or hovered workspace row is stale, **When** it is shown, **Then** it stays readable (the selection and hover treatment take precedence over the fade where needed).
6. **Given** auto-order is on, **When** the daemon moves a workspace into the stale group, back to the active group or within the stale group, or auto-archives it, **Then** its card fades out where it was over the duration agent rows use, and a moved card fades in where it lands while the other cards simply take their places; a workspace the user drags, and the viewer's own arrangement across machines, move without fading.

---

### User Story 4 - Long-idle workspaces are archived automatically, safely (Priority: P2)

When a stale workspace's idle time reaches "archive after", Corgi archives it without the usual confirmation dialog. Archiving works like a manual archive (agents keep what they need to be resumed), so the user can bring the workspace back from the archived list. Corgi never auto-archives a workspace that still has something running or that the user is looking at.

**Why this priority**: It keeps the list from growing without bound, but it is the riskiest part and is only useful once ordering and pause work.

**Independent Test**: With "archive after" set to a few minutes, leave one quiet workspace with nothing running, one with a running dev server, and one shown in a viewer; check that only the first is archived, that the second is archived once its server exits, and that the archived workspace can be unarchived with its agents resumable.

**Acceptance Scenarios**:

1. **Given** a stale workspace with no running process and no viewer showing it, **When** its idle time reaches "archive after", **Then** it is archived without a dialog and appears in the archived workspaces list.
2. **Given** a stale workspace with a running process (anything the archive dialog would list under processes or served links), **When** its idle time reaches "archive after", **Then** it is not archived and stays at the bottom in the darkest gray; **When** the process exits, **Then** the workspace is archived without further user action.
3. **Given** a stale workspace that an attached viewer is currently showing, **When** its idle time reaches "archive after", **Then** it is not archived until no viewer shows it.
4. **Given** the only workspace that is not archived, **When** its idle time reaches "archive after", **Then** it is not archived.
5. **Given** a workspace has an agent waiting for the user's answer (a permission request or question), **When** its idle time reaches "archive after", **Then** it is not archived until the agent no longer waits.
6. **Given** a workspace was auto-archived, **When** the user unarchives it, **Then** its agents can be resumed as after a manual archive, and it appears at the end of the active group.
7. **Given** "archive after" is set to Off, **When** workspaces stay idle for any length of time, **Then** none is archived automatically.
8. **Given** auto-order was off for days and several workspaces have been idle for longer than "archive after", **When** the user switches auto-order on, **Then** none is archived until a full "archive after" period has passed since the switch.
9. **Given** a workspace was auto-archived, **When** a viewer is attached, **Then** a brief notice in the existing notice area names the workspace.
10. **Given** a stale workspace whose process list could not be read or may be incomplete, **When** its idle time reaches "archive after", **Then** it is not archived and the reason is logged once.

---

### User Story 5 - Configure the mode and thresholds (Priority: P2)

From Corgi's setup screen, the user turns auto-order on or off and sets "stale after" and "archive after" (or Off). "Pause after" stays at 5 minutes and is not offered there; the settings file can still change it. Changes take effect for every attached viewer without restarting Corgi, and survive restarts. People who edit Corgi's settings file by hand get the same result.

**Why this priority**: The defaults are reasonable, so the feature is usable without this, but the user asked for each value to be configurable.

**Independent Test**: Change each value on the setup screen and check that grouping, fade and archiving follow the new values in all viewers; restart Corgi and check the values are still set.

**Acceptance Scenarios**:

1. **Given** a fresh installation, **When** the user opens the setup screen, **Then** auto-order is off, "stale after" is 10 minutes, "archive after" is 8 hours, there is no "pause after" choice, and the note says idle time stops growing after 5 minutes with no activity anywhere.
2. **Given** two viewers are attached, **When** the user turns auto-order on in one, **Then** both show the grouped order.
3. **Given** a "stale after" not longer than "pause after", or an "archive after" not longer than "stale after", **When** they look at the choices, **Then** the choices that would break the order are grayed out and cannot be picked.
4. **Given** the settings file holds a malformed "stale after" and valid other thresholds, **When** Corgi reads it, **Then** "stale after" uses its default and the others keep their values; **Given** the resulting thresholds are out of order, **Then** all three use their defaults and Corgi keeps running.

---

### Edge Cases

- **Switching auto-order off**: the current order becomes the manual order; no workspace moves at the moment of switching, the fade disappears and auto-archiving stops.
- **Switching auto-order on**: workspaces whose idle time is within "stale after" form the active group in their current relative order; the rest form the stale group sorted by idle time. Activity is tracked while the mode is off, so idle times are meaningful at the moment it is switched on.
- **Workspace with no recorded activity yet** (for example one restored from an older Corgi): its idle time starts when Corgi first sees it, so it is neither instantly stale nor instantly archived.
- **Submitting a Corgi prompt**: counts as activity for the pause (the user is present) but not as activity of any workspace. Keystrokes while composing stay in the viewer and do not count.
- **Focusing, scrolling or reading a workspace without typing**: is not activity; the workspace can still go stale, but it is not auto-archived while shown.
- **Several workspaces cross a threshold at the same moment**: the stale group is ordered by idle time; ties keep their previous relative order.
- **An auto-archive fails** (for example an archive error): the workspace stays in place in the darkest gray, Corgi retries at the next threshold check, and the failure is logged once per workspace and error (FR-023).
- **Older viewers attached to a newer daemon**: they show the workspaces in the daemon's order without the fade; nothing breaks.
- **The user archives or unarchives manually while auto-order is on**: works as today; an unarchived workspace joins the end of the active group with fresh activity.
- **Keyboard reordering of workspaces**: Corgi has none today; any later keyboard reordering must follow the same rules as dragging.
- **An agent waits on a permission prompt over lunch**: it is not activity, so the pause starts as usual; the workspace can go stale but is not auto-archived while the agent waits.
- **The computer sleeps overnight**: on waking, the sleep counts as paused time; nothing moves or is archived because of it.
- **Several machines connected**: each machine applies its own settings and groups to its own workspaces; one machine's activity does not end another machine's pause.
- **Lowering "archive after" from 8 hours to 1 hour**: workspaces already idle for more than an hour are archived no earlier than an hour after the change.

## Requirements *(mandatory)*

### Functional Requirements

**Activity and idle time**

- **FR-001**: Corgi MUST record, per workspace, the time of its last activity, where activity is any agent that belongs to the workspace actually working (with or without a pane), or the user typing in one of the workspace's panes. Typing means keyboard input or pastes a viewer delivers to the pane, including voice dictation typed into it. Creating or unarchiving a workspace MUST count as activity for it.
- **FR-002**: An agent counts as working for FR-001 and FR-013 only while it is processing a turn. Agents waiting for the user's answer (permission request or question), blocked, paused while background work runs, or launched but not yet prompted MUST NOT count as activity, even though the agent list shows some of them in its working section.
- **FR-003**: Focusing, viewing, scrolling, clicking or selecting text in a workspace MUST NOT count as activity, and neither does text sent to a pane from the command line, a script or another agent.
- **FR-004**: A workspace's idle time MUST be the time since its last activity, excluding all paused periods (FR-013), all periods when the daemon was not running, and all periods when the computer was asleep or suspended.
- **FR-005**: Activity tracking MUST run whether auto-order is on or off.

**Grouping and order**

- **FR-006**: With auto-order on, the workspace list MUST show an active group (idle time up to "stale after") above a stale group (idle time over "stale after").
- **FR-007**: The relative order of workspaces in the active group MUST NOT change while they remain in it, except by explicit user reordering.
- **FR-008**: A workspace entering the active group (becoming active again, newly created or unarchived) MUST be placed at the end of the active group.
- **FR-009**: The stale group MUST be ordered by idle time, shortest first; ties keep their previous relative order.
- **FR-010**: With auto-order on, the user MUST be able to reorder workspaces within the active group by drag; the slot directly after the last active workspace belongs to the active group. Moving a stale workspace, or moving any workspace below the first stale workspace, MUST be refused without changing the order: the row snaps back to its place without a dialog, undoing any optimistic move the viewer already showed.
- **FR-011**: The order MUST be the same in every attached viewer and MUST survive a restart of Corgi.
- **FR-012**: Each machine's daemon MUST run auto-order, the pause and auto-archive for its own workspaces only, with its own settings and its own activity. When several machines are connected, each machine's active and stale groups MUST stay together within that machine's part of the workspace list; a viewer's own cross-machine arrangement MUST NOT reorder workspaces inside a machine whose auto-order is on.

**Pause**

- **FR-013**: When there has been no activity in any workspace and no Corgi prompt submitted for "pause after", all idle clocks MUST stop. They MUST resume at the next activity anywhere.
- **FR-014**: A pause MUST start at the last activity anywhere plus "pause after", never earlier, regardless of when it is detected (for example on waking from sleep). It MUST NOT remove the "pause after" period that preceded it, and it MUST NOT move any workspace by itself. Time spent asleep or suspended MUST count like a pause, so no group change or auto-archive happens because of it.

**Fade**

- **FR-015**: With auto-order on, workspaces in the active group MUST use the normal workspace text color.
- **FR-016**: A stale workspace's name MUST be drawn in a gray that darkens monotonically with idle time, from a step that is visibly dimmer than normal at "stale after" to the darkest gray at "archive after". The fade MUST use a fixed number of discrete steps (5 steps), spaced closer together early in the range than late (for example geometrically), so the first hour of staleness shows visible change. A row MUST only be redrawn for the fade when its step changes. When "archive after" is Off, the darkest gray MUST be reached at "stale after" plus 8 hours.
- **FR-017**: The fade colors MUST work on both dark and light terminal backgrounds and MUST come from the shared UI color palette. The darkest step MUST be the napping-agent gray (`faint` blended halfway toward the background) and no darker, on both the default theme and the light Animal Style theme; it is intentionally hard to read. Selection and hover MUST keep a stale row readable.
- **FR-018**: The fade MUST apply to the workspace name only; badges, status markers and other row decorations keep their usual colors. The fade MUST look different from the dimming Corgi already uses for workspaces of a disconnected machine.
- Moving cards fade as a whole when auto-order moves them; see FR-028. A dashed divider under the last active workspace marks where the stale group begins on that machine.

**Auto-archive**

- **FR-019**: With auto-order on and "archive after" not Off, a stale workspace whose idle time reaches "archive after" MUST be archived without a confirmation dialog, through the same archiving behavior as a manual archive.
- **FR-020**: A workspace MUST NOT be auto-archived while any of the following holds; Corgi MUST check again later and archive it once none holds:
  - it has a running process or served link (what the archive dialog lists under processes or served links; served links are only checked while link probing is on, running processes block regardless);
  - its process list is unavailable or may be incomplete;
  - an agent in it is waiting for the user's answer;
  - an attached viewer has it on screen (its currently visible workspace, not a remote machine's remembered selection);
  - it is the only workspace that is not archived.
- **FR-021**: After auto-order is switched on, or after "archive after" is lowered or changed from Off, no workspace MUST be auto-archived until a full "archive after" period (pause-adjusted) has passed since that change, even if its idle time is already past the threshold.
- **FR-022**: Attached viewers MUST show a brief notice in Corgi's existing notice area naming each workspace that was auto-archived.
- **FR-023**: The daemon log MUST record every auto-archive with the workspace name, and MUST record a blocked or failed auto-archive once per workspace and blocking reason or error rather than on every check.

**Settings**

- **FR-024**: Corgi MUST provide four settings: auto-order (on/off, default off), "stale after" (default 10 minutes), "archive after" (default 8 hours, or Off) and "pause after" (default 5 minutes).
- **FR-025**: The settings MUST be adjustable on Corgi's setup screen, MUST apply to all attached viewers without a restart, MUST persist across restarts, and MUST be stored with Corgi's other daemon-wide settings so they can be edited by hand. On the setup screen, auto-order is a toggle and "stale after" and "archive after" are lists of preset choices: "stale after" 10, 15, 30 or 60 minutes; "archive after" 1, 2, 4, 8, 12 or 24 hours, or Off. The settings file stores each threshold as a positive whole number of minutes (or Off for "archive after") and accepts values outside the preset lists; "pause after" (default 5 minutes) is set only there.
- **FR-026**: The setup screen MUST gray out, and refuse, every threshold choice that would break the order: "pause after" shorter than "stale after", and "stale after" shorter than "archive after" (unless Off). When reading the settings file, each missing or malformed value MUST fall back to its own default; if the resulting thresholds are out of order, all three MUST fall back to their defaults. A missing or malformed auto-order switch means off.
- **FR-027**: Switching auto-order off MUST keep the current order as the manual order, remove the fade and stop auto-archiving. Switching it on MUST form the groups as described in the Edge Cases without moving active workspaces relative to each other.

**Motion**

- **FR-028**: When the daemon moves a workspace between or within the groups, the viewer MUST fade the card out where it was and in where it lands, over the same duration agent rows use; an auto-archived workspace MUST fade out before it leaves the list; moves the user makes (drag) and cross-machine arrangement MUST NOT animate.

### Key Entities

- **Workspace activity record**: per workspace, the last activity time and the accumulated idle time that excludes pauses and daemon downtime; saved with the workspace so it survives restarts.
- **Group membership**: per workspace, active or stale, derived from idle time and "stale after"; the active group's order is the stored workspace order.
- **Pause state**: whether all idle clocks are currently stopped, and since when; derived from the last activity anywhere and "pause after".
- **Auto-order settings**: the on/off switch and the three thresholds, daemon-wide.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Over a working session in which agents in active workspaces change state at least 50 times, the active group's order changes only through the user's own reordering or a workspace joining or leaving the group.
- **SC-002**: A workspace that crosses "stale after" appears in the stale group, and one that becomes active again appears at the end of the active group, within 2 seconds in every attached viewer.
- **SC-003**: After a break of any length with no activity, each workspace's idle time has grown by at most "pause after" plus 1 minute.
- **SC-004**: In testing, no workspace with a running process, a served link, an unreadable or incomplete process list, an agent waiting for an answer, or an attached viewer showing it is ever auto-archived, and switching auto-order on never archives a workspace immediately.
- **SC-005**: Every auto-archived workspace can be unarchived with its agents resumable, exactly as after a manual archive.
- **SC-006**: In screenshots on a dark and a light theme, users can rank five stale workspaces whose idle times fall in five different fade steps by age from the fade alone, and the active workspaces are distinguishable from all stale ones.
- **SC-007**: A changed setting takes effect in all attached viewers within 2 seconds and is still in effect after restarting Corgi.

## Assumptions

- The workspace pane already has a stored, daemon-owned order that all viewers share and that is saved across restarts; auto-order works on that order rather than keeping a second, per-viewer order (approach A in the brainstorm).
- Daemon-wide settings already live in Corgi's settings file and appear on the setup screen as toggles and choice lists (as smart links and auto retry do); the new settings follow the same pattern.
- "Agent working" is narrower than the agent list's working section (FR-002), so that an open permission prompt cannot keep the clocks running through a break.
- Agents waiting for the user's answer block auto-archive (FR-020) even though the user only named running processes; archiving would drop the pending question.
- With auto-archive Off, the fade spans 8 hours past "stale after", matching the default range so the fade looks the same as with defaults.
- The workspace section tint idea (brainstorm 08) is not part of this feature; if it lands, the fade applies to the name text on top of any tint.
- Showing a workspace in a viewer protects it from auto-archive but does not keep it active.
- No separate heading or divider between the groups is required; the fade marks the stale group. A divider may be added if the fade alone proves unclear in screenshots.
- Out of scope: per-viewer auto-order settings, per-workspace exemptions (for example "never auto-archive this one"), notifications outside Corgi, and changes to the archived workspaces list itself.
