# Brainstorm: Auto-order workspaces by activity

**Date:** 2026-11-17
**Status:** active
**Related:** [08-workspace-section-tint.md](08-workspace-section-tint.md) (also colors workspace rows; the staleness fade has to work alongside the tint)

## Problem Framing

Workspaces pile up in the sidebar. Today their order comes only from drag and drop, so the ones you are working in drift among ones you have not touched in a day, and archiving them is a manual chore with a confirmation dialog each time.

An opt-in auto-order mode splits the workspace pane into two groups. The **active** group holds workspaces that are working now or went idle recently, and keeps a stable order so rows don't jump while agents flip between working and idle. The **stale** group holds the rest, sorted by how long they have been idle and fading toward dark gray as they age. Workspaces that stay stale long enough are archived automatically.

Success: the workspaces you are working in stay put at the top, old ones sink and fade, and the list cleans itself up without losing anything you still need.

Anti-goals (a failure even if it technically works):
- Rows moving while nobody is at the keyboard, or the active group reshuffling on every state change.
- Auto-archive killing a dev server or other process you left running.
- Coming back from lunch or a night away to find your active workspaces stale or archived.

## Approaches Considered

### A: The daemon owns all of it (chosen)
The daemon tracks each workspace's last activity and the global pause clock, keeps the two groups in the workspace list it already persists, and runs auto-archive. Viewers receive each workspace's group and idle age and only compute the gray fade. Settings live in the daemon's `settings.json` beside `smart_links` and `auto_retry`.
- Pros: every viewer sees the same order; survives restarts; auto-archive works with no viewer attached; one clock, no disagreement.
- Cons: new protocol and checkpoint fields, so the schema snapshots in `src/fixtures/` need refreshing (and a migration if any existing field changes meaning).

### B: Split between daemon and viewer
The daemon tracks idle time and runs auto-archive; each viewer computes groups and order itself, the way `agent_sections.ts` does for agent lists, with auto-order as a per-viewer preference.
- Pros: lighter protocol change; per-viewer toggle.
- Cons: two viewers can disagree on the stable order; a viewer restart resets it; auto-archive needs a separate daemon switch.

### C: Viewer only (dropped)
Everything, including auto-archive, in the viewer.
- Dropped: cannot archive with no viewer attached, and several viewers would race each other.

## Decision

Approach A. The workspace order is already daemon state shared by all viewers and saved in checkpoints, and auto-archive needs the daemon anyway, so a single owner avoids a second clock that can disagree.

## Key Requirements

**Opt-in and settings**
- A switch turns auto-order on. Off keeps today's manual order.
- Three configurable thresholds, stored in the daemon's `settings.json`:
  - **Stale after** (example default 10 minutes): idle time before a workspace leaves the active group.
  - **Archive after** (example default 8 hours): idle time before a stale workspace is archived.
  - **Pause after** (default 5 minutes, my proposal): global quiet before all idle clocks freeze.

**Activity**
- A workspace is active while any of its agents is working or while the user types in one of its panes. Its idle clock starts at whichever happened last.
- Only typing counts as user input; focusing, viewing or scrolling a workspace does not.

**Active group**
- Order stays stable while a workspace remains in the group, regardless of agent state changes.
- A workspace returning from the stale group goes to the end of the active group.
- New and unarchived workspaces also go to the end of the active group. *(My proposal, for consistency with the return rule.)*
- Dragging still reorders within the active group. *(My default; the user did not answer the question, so the spec should confirm it.)*

**Stale group**
- Sorted by idle time, least stale at the top, most stale at the bottom. Not draggable.
- Text fades from the normal color toward a very dark gray as idle time grows. *(My proposal: the fade spans the window from "stale after" to "archive after", so the darkest gray means "about to be archived". Colors come from `palette.ts` tokens per the UI style guide.)*

**Pause**
- When nothing happens anywhere (no agent working, no typing in any workspace) for "pause after", all idle clocks freeze. The next activity anywhere resumes them where they stopped.
- The pause starts when it is detected, not retroactively from the last activity. *(My proposal: retroactive pausing would move workspaces that went stale during the detection window back into the active group with nobody at the keyboard.)* As a consequence, "pause after" should be shorter than "stale after", or active workspaces still drop out over a break.
- A working agent counts as activity, so an overnight run keeps the clocks going until it finishes plus "pause after".

**Auto-archive**
- At "archive after", a stale workspace is archived without the confirmation dialog.
- Never auto-archive a workspace with a running process; it stays at the bottom in the darkest gray, and is archived once the process exits. *(The re-check is my proposal.)*
- Never auto-archive the last unarchived workspace (manual archive already refuses this) or a workspace a viewer is currently showing. *(My proposal: archiving under the user's eyes is jarring.)*
- Auto-archive uses the same path as manual archive (`runtime.archiveWorkspace`), so agents keep their resume hints.

## Open Questions
- Confirm dragging within the active group stays allowed when auto-order is on.
- What counts as a "running process" for the auto-archive guard (anything in the archive preview's process list, served links, background tasks, shells sitting at a prompt?).
- Validation and ranges for the three thresholds, and behavior when "pause after" is not shorter than "stale after".
- Whether the thresholds and switch also appear on the setup/settings screen or live only in `settings.json`.
- Whether idle clocks survive a daemon restart, and how the pause state is restored.
- Fade palette tokens on light and dark themes, and how the fade combines with the workspace section tint (#08) and the selected row.
- What happens to the manual order when auto-order is switched off again (restore the old manual order or keep the auto order).
- Whether an auto-archive should leave a notice in the viewer.
- Compatibility with older viewers that do not know the new group and idle-age fields.
