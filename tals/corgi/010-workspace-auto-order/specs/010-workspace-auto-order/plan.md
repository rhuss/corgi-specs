# Implementation Plan: Auto-order workspaces by activity

**Branch**: `010-workspace-auto-order` | **Date**: 2026-11-17 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/010-workspace-auto-order/spec.md`

## Summary

The daemon keeps a pause-adjusted activity clock and, per workspace, the clock reading at its last activity (agent processing a turn, typing from a viewer, create, unarchive). With auto-order on, each collect tick regroups the daemon's own workspace list into a stable active group and an idle-sorted stale group, sends each workspace's fade step to viewers, and auto-archives due workspaces through the normal archive path unless a blocker holds. Viewers draw stale names in five computed grays from `muted` down to the napping-agent gray, refuse drags that would break the groups, and expose a toggle plus three preset lists on the setup screen. See [research.md](research.md) for the decisions and [data-model.md](data-model.md) for the state and rules.

## Technical Context

**Language/Version**: TypeScript on Bun (repo toolchain); no native (Zig) changes.

**Primary Dependencies**: none new. Uses `src/clock.ts`, `src/failure.ts`-style log-once, `src/log.ts`, `src/archive_inventory.ts`, `src/trackers/ports.ts`.

**Storage**: daemon `settings.json` (settings), recovery checkpoint and `workspaces.json` (clock, guard, per-workspace `active_at` and `group`).

**Testing**: `bun test src` (unit, beside the code), `bun integration.ts` suites against `dist/corgi-test` with `test.advance`, sandbox plus `tools/theme_browser.ts` for visual checks.

**Target Platform**: macOS and Linux, same as Corgi.

**Project Type**: terminal application with a daemon, viewers and CLI in one binary.

**Performance Goals**: the collect tick work is O(workspaces) with no allocation-heavy work per tick; the expensive process inventory runs only for workspaces due for archive and at most once per minute each. Group changes reach viewers within one tick plus snapshot publish (well under the 2 s of SC-002).

**Constraints**: additive wire and saved-format changes only (no version bumps); UI colors only from palette tokens or computed tints (`docs/ui_styleguide.md`); strings through `i18n.t` with translations; only `serve` logs.

**Scale/Scope**: up to `max_workspaces` per daemon; several machines per viewer.

## Constitution Check

The project constitution (`.specify/memory/constitution.md`) is the unfilled template, so there are no ratified gates. The plan follows AGENTS.md instead:

| AGENTS.md rule | How the plan complies |
|---|---|
| One file per concern, tests beside code | New `src/workspace_activity.ts` + `src/workspace_activity.test.ts` hold the clock, grouping, steps, move rule and blocker decision as pure functions. |
| Strings parsed once at the boundary; closed sets are unions | `group: "active" \| "stale"`, blocker reasons as a string union; settings parsed once in `settings.autoOrder()`, wire values once in `mirror.ts`. |
| Never read display text back as state | Fade step and group are numbers/unions; labels derive from them. |
| Saved formats checked by schema snapshots | Checkpoint and protocol schema lines added; pinned protocol hash refreshed; all fields defaulted, so no migration. |
| UI colors from `palette.ts` | Fade styles are `palette.derived` mixes of `muted`, `faint` and `bg`. |
| Logging only in `serve`; periodic jobs warn once | `getLogger("auto_order")` from the collect tick, with per-workspace last-reason tracking. |

Post-design re-check: no violations; Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
specs/010-workspace-auto-order/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── protocol.md
│   └── settings.md
└── tasks.md            # next stage
```

### Source Code (repository root)

```text
src/
├── workspace_activity.ts        # NEW: activity clock, grouping/order, fade steps, move rule, blocker decision
├── workspace_activity.test.ts   # NEW
├── settings.ts                  # autoOrder() reader + key names
├── settings.test.ts
├── workspace.ts                 # Workspace fields (active_at, group, auto_archived), Store save/load
├── persist/checkpoint.ts        # capture/restore auto_order + per-workspace fields
├── fixtures/checkpoint.schema
├── fixtures/protocol.schema     # snapshot + request lines; hash in core_schema.test.ts
├── fixtures/protocol-requests.json
├── protocol.ts                  # workspace_auto_order.configure request/reply, capabilities
├── runtime.ts                   # holds the ActivityClock + settings; create/unarchive mark activity
├── server.ts                    # load settings, tick hook in collectNow, input detection in request(), configure handler, auto-archive via execute()
├── session.ts                   # snapshot fields; workspace.move rule
├── archive_inventory.ts         # export the synchronous inventory for the blocker check
├── mirror.ts                    # normalize new snapshot fields
├── sidebar.ts                   # stale name styles by step
├── workspace_drag.ts            # refuse stale source / below-first-stale targets
├── optimistic.ts                # same move rule in the optimistic replay
├── controller.ts                # dropWorkspace guard, slot-preserving multi-machine sort, setup apply, auto-archive notice
├── corgi_setup.ts               # toggle + three radio lists
└── i18n.generated.ts            # regenerated
locales/{ja,ko,ru,zh}.json
tests/auto_order.test.ts         # NEW integration suite
tools/sandboxes/auto_order.ts    # NEW sandbox
docs/workspaces.md, docs/reference.md
```

**Structure Decision**: The feature extends existing daemon and viewer modules along the same path `auto_retry`/`shell` settings and `workspace.move` already use, plus one new daemon-side module that keeps the time and grouping logic pure and testable.

## Implementation Phases (for tasks)

1. **Core logic** (`workspace_activity.ts`): clock advance with pause and 2 s cap; group update and item ordering; fade step boundaries; `moveAllowed`; blocker decision given facts; settings parsing helper. Fully unit-tested first.
2. **Settings and saved state**: `settings.autoOrder()`, `Workspace` fields, checkpoint and `workspaces.json` capture/restore, checkpoint schema.
3. **Daemon wiring**: runtime holds clock and settings; server loads settings; activity sources (agent poll in tick, viewer input in `Server.request`, corgi prompt, create/unarchive); tick regroups and publishes; configure request with guard arming; protocol schema and hash.
4. **Auto-archive**: due check, throttled blockers (exported inventory, cached ports, waiting agents, on-screen viewers, last workspace), archive through `execute`, `auto_archived` flag, log-once.
5. **Viewer**: mirror normalization; sidebar fade styles; drag rule in `workspace_drag.ts`, `dropWorkspace` and `optimistic.ts`, daemon no-op in `workspace.move`; multi-machine slot-preserving sort and move forwarding; auto-archive notice.
6. **Setup screen**: toggle and three radio lists, Apply kinds, controller request and error notice, capability gating, i18n strings and translations.
7. **Verification**: integration suite with `test.advance`, sandbox, docs, theme screenshots (Q5).

## Risks

- **Fade range** (R4): resolved with the user: five steps from `muted` down to the napping-agent gray; quickstart Q5 checks that neighbouring steps are distinguishable.
- **On-screen detection for remote viewers** (R7): relies on `watched` being false for machines a viewer is not displaying. Integration test it; fall back to also requiring the viewer's focused machine if not.
- **Process inventory cost on macOS** (R7): throttled to due workspaces, once a minute each.

## Complexity Tracking

None.
