# Data Model: Auto-order workspaces by activity

Times marked *clock* are readings of the daemon's activity clock (R1): milliseconds that advance only while Corgi is not paused. Times marked *real* are `clock.milliTimestamp()` wall-clock milliseconds and are never saved.

## AutoOrderSettings (daemon-wide, `settings.json`)

| Field (file key) | Type | Default | Rules |
|---|---|---|---|
| `enabled` (`workspace_auto_order`) | bool | false | Missing or non-boolean means false. |
| `pause_after` (`workspace_pause_after`) | minutes, integer ≥ 1 | 5 | Missing or malformed: default. |
| `stale_after` (`workspace_stale_after`) | minutes, integer ≥ 1 | 10 | Missing or malformed: default. |
| `archive_after` (`workspace_archive_after`) | minutes, integer ≥ 1, or `"off"` | 480 | Missing or malformed: default. |

Validation after per-key defaults: `pause_after < stale_after` and (`archive_after` is off or `stale_after < archive_after`); otherwise all three thresholds take their defaults (FR-026). The setup screen offers presets (FR-025): pause 1, 2, 5, 10, 15; stale 3, 5, 10, 15, 30, 60; archive 60, 120, 240, 480, 720, 1440 or off. The file accepts any positive integer.

## ActivityClock (daemon-wide, saved in the checkpoint as `auto_order`)

| Field | Type | Saved | Meaning |
|---|---|---|---|
| `clock` | u64 ms (clock) | yes, default 0 | Current activity-clock reading. |
| `guard` | u64 ms (clock) | yes, default 0 | No auto-archive before this reading (FR-021). |
| `applied` | `{enabled, archive_after}` or null | yes, default null | Settings last applied to the guard; compared with the loaded settings on start and on configure (`armGuard`). |
| `last_activity` | real ms or null | no | Last activity anywhere; null after a start (downtime counts as paused). |
| `last_tick` | real ms | no | Previous tick, for the elapsed time. |

**Advance (each collect tick)**: `elapsed = min(max(0, now - last_tick), 2000)`; `open = last_activity === null ? 0 : max(0, last_activity + pause_after - last_tick)`; `clock += min(elapsed, open)`; `last_tick = now`. *Paused* means `last_activity === null || now >= last_activity + pause_after`.

**Activity anywhere** sets `last_activity = now` before the advance.

## WorkspaceActivity (per workspace, on `Workspace`)

| Field | Type | Saved | Default when missing | Meaning |
|---|---|---|---|---|
| `active_at` | u64 ms (clock) | checkpoint + `workspaces.json` | 0, set to the current `clock` by `regroup`/`resync` (first seen) | Clock reading at the workspace's last activity. |
| `group` | `"active"` \| `"stale"` | checkpoint + `workspaces.json` | `"active"` | Current group (meaningful only with auto-order on). |
| `auto_archived` | bool | no (wire only) | false | Set when the daemon archived it; cleared on unarchive. |
| `blocked` | string or null | no | null | Last logged blocker or error, for log-once (FR-023). |
| `checked_at` | real ms | no | 0 | Last blocker check, for the 60 s throttle. |

Derived: `idle = clock - active_at`.

## State transitions (auto-order on)

```text
             new activity (agent working, viewer typing, create, unarchive)
   ┌─────────────────────────────────────────────────────────────────────┐
   ▼                                                                     │
 active ──(idle > stale_after)──▶ stale ──(idle ≥ archive_after,         │
   ▲                                │      clock ≥ guard, no blocker)──▶ archived
   └──(activity; placed at end of   │                                    │
       the active group)◀───────────┘                                    │
                                                                         │
   archived ──(user unarchives: activity, end of active group)───────────┘
```

- Activity on an active workspace only updates `active_at`; its position does not change (FR-007).
- Activity on a stale workspace sets `group = "active"` and moves it to the end of the active group (FR-008).
- New and unarchived workspaces start active at the end of the active group (FR-008).

## Order of `workspaces.items` (auto-order on)

1. Active workspaces, current relative order.
2. Stale workspaces, by `idle` ascending; ties keep their previous relative order (FR-009).
3. Archived workspaces, current relative order.

Recomputed every tick; `runtime.changed()` only when the order, a group, a fade step or `auto_archived` changed.

## Fade step (per workspace, wire only)

`stale_step` is 0 for active workspaces and whenever auto-order is off. For a stale workspace with idle time `t`, S = `stale_after`, E = `archive_after` or S + 480 min when off:

| Step | From idle time |
|---|---|
| 1 | S |
| 2 | S·(E/S)^(1/4) |
| 3 | S·(E/S)^(1/2) |
| 4 | S·(E/S)^(3/4) |
| 5 (darkest) | E |

## Move rule (shared by viewer and daemon)

`moveAllowed(items, target, before)` with auto-order on: false if `target` is stale; false if the landing index is greater than the index of the first stale workspace (the slot right after the last active workspace is allowed, FR-010). Always true with auto-order off.

## Auto-archive blockers (FR-020)

Evaluated only for a workspace that is stale, `idle ≥ archive_after`, `clock ≥ guard`, auto-order on and archive not off, and not checked in the last 60 s real time. In order (first match is the logged reason):

1. `last-workspace`: no other unarchived workspace.
2. `on-screen`: a viewer client with `watched && view_workspace === id`.
3. `waiting-agent`: a pane agent or non-corgi session with `state === "blocked"` or `attention === "needs_input"`.
4. `process-list-unavailable` / `process-list-partial`: from the archive inventory.
5. `running-process`: inventory `processes.length > 0`.
6. `served-link`: `ports.enabled` and the workspace has cached endpoints.
