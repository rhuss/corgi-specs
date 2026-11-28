# Research: Auto-order workspaces by activity

All findings come from reading the code on `main` at the branch point. Paths are repo-relative.

## R1. Where idle time is kept: one pause-adjusted "activity clock"

- **Decision**: The daemon keeps one global, monotonic *activity clock* (milliseconds) that only advances while Corgi is not paused. Each workspace stores `active_at`, the activity-clock reading at its last activity. Idle time is `clock - active_at`. The clock advances in the server's collect tick (`src/server.ts` `collectNow`, every 250 ms) by `min(real elapsed, tick cap)` and only for the part of the elapsed time that lies before `last activity anywhere + pause after`.
- **Rationale**: Pauses, daemon downtime and system sleep all reduce to "the clock did not advance", so every rule (grouping, fade, archive, the FR-021 guard) compares activity-clock values and never needs wall-clock arithmetic. The clock is persisted, so a restart resumes where it stopped (downtime counts as paused, FR-004). Clamping each tick's advance to a small cap (2 s) means a suspended machine, or a blocked event loop, adds at most one cap on wake (FR-014). There is no existing sleep or clock-jump detection in the daemon, so the cap is the simplest reliable guard.
- **Alternatives considered**: (a) Per-workspace wall-clock timestamps plus a list of pause intervals: needs interval bookkeeping and cannot see sleep. (b) Detect sleep by comparing `performance.now()` with `Date.now()`: both stop or jump differently per platform; a per-tick cap is simpler and covers both. (c) Compute everything in the viewer: rejected by the brainstorm (approach A).
- **Time source**: `clock.milliTimestamp()` (`src/clock.ts`) so integration tests can drive it with the existing `test.advance` request.

## R2. Which signals count as activity

- **Agents (FR-001, FR-002)**: An agent counts while `state === "working" && !paused` (`src/agents.ts`). This excludes `blocked`, `attention === "needs_input"`, `paused` (background shells or crons) and agents held in `ws.starting` before their first turn, all of which `agent_order.section()` lumps into the working section. Headless sessions count through `Session.status() === "working"` (`src/headless.ts:254`), which is "working" only when no member is blocked; corgi sessions (`s.corgi`) are excluded from workspace activity. The daemon polls these each collect tick (it already sweeps sections in `runtime.raiseEntered()`), so no new event plumbing is needed.
- **Typing from a viewer (FR-001, FR-003)**: Viewer keys arrive as `session.command {"pane.input"}` and pastes as `pane.paste` (or bracketed inside `pane.input`). CLI `corgi pane send` / `pane.keys` arrive through the same `Server.execute`, so the only place that can tell them apart is `Server.request`, where `cl.viewer` is true for an attached viewer's connection. The daemon records typing there, for `pane.input` data that is not a mouse report (`keys.mouseReport`, as `Pane.typed` already does) or a focus report, and for `pane.paste`. The pane's workspace is `runtime.workspaces.owner(pane)`.
- **Corgi prompt (Edge Cases)**: Only submitted prompts reach the daemon (`headless.start {corgi: true}`, `headless.send` for a corgi session) from a viewer connection. These count as global activity (they end a pause) but not as any workspace's activity.
- **Create / unarchive (FR-001)**: Recorded where `workspace.create` / `unarchiveWorkspace` run. Implicit unarchive on pane create or wake also counts, which is correct (the user acted on it).

## R3. Grouping and order live in the daemon's workspace list

- **Decision**: Each workspace carries `group: "active" | "stale"`. On every collect tick with auto-order on, the daemon updates groups (active → stale when idle exceeds "stale after"; stale → active on new activity, moved to the end of the active group) and, if anything changed, rewrites `workspaces.items` as: active workspaces in their current relative order, then stale ones by idle time ascending (stable), then archived ones in their current relative order. It calls `runtime.changed()` only on a real change, so viewers get a new snapshot and the order is saved like a manual move.
- **Rationale**: The daemon's `items` order is already the shared, persisted order (`workspace.move`, `Store.save`, checkpoint). Viewers need no ordering logic. Archived workspaces are hidden in the sidebar, so moving them to the end is invisible.
- **Alternatives considered**: A second order array: duplicates state and makes switching off ambiguous. FR-027 wants the current order kept on switch-off, which the single list gives for free.

## R4. Fade steps are computed by the daemon

- **Decision**: The daemon sends a per-workspace `stale_step` (0 = active or mode off, 1..5 = stale fade step). Steps are spaced geometrically between "stale after" (S) and the fade end E ("archive after", or S + 8 h when Off): step k (k = 1..4) from S·(E/S)^((k-1)/4), step 5 (darkest) from E. With the defaults (10 min, 8 h) the steps start at 10 min, about 26 min, about 69 min, about 3 h and 8 h, so the first hour shows two changes (FR-016).
- **Rationale**: Only the daemon knows the pause-adjusted idle time. Sending a step (not an age) means viewers redraw only when a step changes (FR-016): a step change calls `runtime.changed()`, viewer snapshots rebuild on `runtime.shown`, and the frame differ writes only changed cells.
- **Step count**: 5. An unselected workspace name is drawn in `muted`, not `text`, and `muted` to `faint` alone is too narrow (`[165,174,184]` to `[131,144,158]` on the Corgi theme) for distinguishable steps. After plan review the user chose to let the fade continue below `faint` to the napping-agent gray `nap = mix(faint, bg, 50)` (`src/sidebar.ts:128`), which matches the brainstorm's "very dark gray" and gives room for five steps.

## R5. Fade colors in the viewer

- **Decision**: In `src/sidebar.ts`'s `palette.derived` block, add five computed name styles along the path `muted` → `faint` → `nap` (with `faint` at the midpoint): step 1 `mix(muted, faint, 40)`, step 2 `mix(muted, faint, 80)`, step 3 `mix(faint, nap, 20)`, step 4 `mix(faint, nap, 60)`, step 5 `nap`, all on `bg`. Unselected stale rows use `stale_name[step]` for the name text only; the selected row keeps `active_name` (styleguide: on `selected` never use `faint`). Badges and the status row are untouched (FR-018).
- **Rationale**: The styleguide asks for computed tints from existing tokens over new tokens; `derived` refreshes them on theme change. Animal Style places `muted` and `faint` by contrast, so the same mix percentages work there. The disconnected-machine look (`writeExit` at 0.5 toward `bg` for the whole card plus a glimmer) dims everything below `faint`, and the fade changes only the name, never badges or backgrounds and never adds a glimmer, so it looks different (FR-018).
- **Hover**: workspace rows have no hover treatment today, so the "hover keeps it readable" clause is satisfied trivially.

## R6. Settings

- **Decision**: Four keys in the daemon's `settings.json` (`src/settings.ts`): `workspace_auto_order` (bool, default false), `workspace_pause_after`, `workspace_stale_after` (positive whole minutes), `workspace_archive_after` (positive whole minutes or `"off"`). A `settings.autoOrder(file)` reader applies FR-026 (per-key defaults, then all-defaults if out of order). A new request `workspace_auto_order.configure` updates any subset, validates the resulting order, writes the file and replies with the full config; an out-of-order result is rejected with `InvalidThresholds` and nothing is written.
- **Setup screen**: one toggle plus three radio lists, following the Shell precedent in `src/corgi_setup.ts` (one option per preset, `mark: chosen ? "on" : "off"`, Apply kind → controller → request). Choices that would break the order are shown but rejected with a notice explaining the order (FR-026: "does not accept it and explains").
- **Rationale**: Same path `auto_retry`, `smart_links` and `shell` take (settings.ts → server handler → snapshot → mirror → setup → controller). New ops are additive: an older daemon answers `UnknownOperation`, which the controller already turns into a notice; `hello.capabilities` lets the setup hide the rows for an older remote daemon.

## R7. Auto-archive checks

- **Blockers (FR-020)**, checked only for a workspace that is due (stale, idle ≥ "archive after", clock ≥ guard), at most once per 60 s of real time per workspace:
  - *On screen*: some client with `cl.viewer && cl.watched && cl.view_workspace === id`. (`watched` is false for a viewer whose window is hidden; a remote viewer only sends `watched` for the machine it is displaying.) The existing `workspaceWatched` helper adds a 1 s `touched` window meant for attention sounds, which is too strict here, so the check does not use it.
  - *Running processes*: the synchronous `inventory()` in `src/archive_inventory.ts` (the same one `archiveWorkspace` runs), exported for this purpose. Blocks if `processes.length > 0`, `!processes_available` or `processes_partial`. The macOS inventory lists all processes, which is why checks are throttled to due workspaces and once a minute.
  - *Served links*: `runtime.ports.current.workspace(id).endpoints` when `runtime.ports.enabled`; the cached tracker refreshes every 3 s, so no fresh scan is needed.
  - *Waiting agent*: any pane agent or non-corgi session in the workspace with `state === "blocked"` or `attention === "needs_input"`.
  - *Last workspace*: no other unarchived workspace (the same rule `archiveWorkspace` throws `LastWorkspace` for).
- **Archiving**: through `Server.execute({"workspace.archive": {target}})`, so recovery saves before and after and `saveWorkspaces()` run exactly as for a manual archive (FR-019).
- **Guard (FR-021)**: a global `archive_guard` activity-clock value, set to `clock + archive_after` when auto-order is switched on, when "archive after" is lowered, or when it changes from Off. Persisted with the clock.
- **Logging (FR-023)**: structured `getLogger("auto_order")` lines in `server.log`; a per-workspace `Map<id, string>` of the last logged reason or error, cleared when the workspace is archived or becomes active, gives "once per workspace and reason".
- **Notice (FR-022)**: a per-workspace wire flag `auto_archived` (set when the daemon auto-archives, cleared on unarchive). The controller's `receiveSnapshot` already compares `archived` before and after (`src/controller.ts` ~8925); when a workspace turns archived with `auto_archived`, it calls `notice()` with its name.

## R8. Drag rule

- **Viewer**: `src/workspace_drag.ts` `Drag.update` refuses a target when the source is stale or the drop index is below the first stale row of the same machine (no ghost, nothing sent). `dropWorkspace` (`src/controller.ts` ~1695) and the optimistic replay (`src/optimistic.ts` `workspace.move`) apply the same predicate so a guess can never diverge.
- **Daemon**: `workspace.move` in `src/session.ts` treats a move that breaks the rule as a no-op success, so an older or racing viewer snaps back silently when the next snapshot arrives (no error notice, FR-010 "without a dialog").
- **Shared predicate**: one function `moveAllowed(items, target, before)` in the new daemon module, used by both sides.

## R9. Several machines

- Each daemon runs its own clock, groups and settings (FR-012); nothing crosses machines.
- In the combined sidebar, `workspaceRows` (`src/controller.ts` ~1610) sorts all rows by the viewer's `workspace_order` preference, which would override a daemon's grouped order. With auto-order on for a machine, the viewer keeps the machine's interleaving slots from the preference but fills that machine's slots in its daemon order ("slot-preserving sort"). A multi-machine drag of a workspace within an auto-ordered machine sends `workspace.move` to that machine as well as updating the preference.

## R10. Saved formats and wire

- **Checkpoint** (`src/persist/checkpoint.ts`, `src/fixtures/checkpoint.schema`): per workspace `active_at` (u64 ms, default: current clock), `group` (default "active"); top level `auto_order: { clock, guard }` (default 0, 0). All defaulted, so a refreshed snapshot is enough; no migration. `workspaces.json` (`Store.save/load`) gets the same per-workspace fields so a cold start without a checkpoint keeps them.
- **Protocol** (`src/protocol.ts`, `src/fixtures/protocol.schema`, `protocol-requests.json`, pinned hash in `src/core_schema.test.ts`): session-level `workspace_auto_order { enabled, pause_after, stale_after, archive_after }`, per-workspace `stale_step` and `auto_archived`, and the new request. Additive, no version bump. Older viewers ignore unknown snapshot fields and simply show the daemon's order without fade.

## R11. Testing approach

- Pure logic (clock advance, pause, cap, grouping, ordering, step boundaries, guard, blocker decision, settings parsing) in `src/workspace_activity.ts` with `src/workspace_activity.test.ts`.
- Rendering: `src/sidebar.test.ts` asserts the escape sequences for each step and for the selected stale row.
- Drag: `src/workspace_drag.test.ts`, `src/optimistic.test.ts`, `src/controller.test.ts`.
- Setup: `src/corgi_setup.test.ts`.
- Saved formats: `src/persist/checkpoint.test.ts`, `src/core_schema.test.ts`, `src/protocol.test.ts`.
- Integration: a `tests/` suite that sets short thresholds and drives the daemon clock with `test.advance`.
- Manual: a sandbox `tools/sandboxes/auto_order.ts` derived from `tools/sandboxes/workspaces.ts` and `stars.ts`, with short thresholds and staggered agents.
