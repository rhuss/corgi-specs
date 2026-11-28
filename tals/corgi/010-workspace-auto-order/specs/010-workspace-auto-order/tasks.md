# Tasks: Auto-order workspaces by activity

**Input**: Design documents from `specs/010-workspace-auto-order/` (plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md)

**Tests**: Included. AGENTS.md requires tests beside the code (`foo.ts`, `foo.test.ts`); run `bun test src` and `bun typecheck.ts` before finishing.

**Conventions for every task**: follow AGENTS.md (imports as namespaces, string unions parsed once, colors from `palette.ts`, `i18n.t` for user text, only `serve` logs, Prettier via `bun format.ts`). No em or en dashes in user-visible strings or docs.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [X] T001 Create `src/workspace_activity.ts` (module doc comment: "The workspace auto-order: a pause-adjusted activity clock, the active and stale groups, fade steps, the move rule and the auto-archive decision.") and an empty `src/workspace_activity.test.ts`; no logic yet.

---

## Phase 2: Foundational (blocks all stories)

- [X] T002 [P] In `src/workspace_activity.ts`, add `export type Settings = { enabled: boolean; pause_after: number; stale_after: number; archive_after: number | null }` (minutes; `archive_after` null means Off), `export const defaults: Settings = { enabled: false, pause_after: 5, stale_after: 10, archive_after: 480 }`, and `export function parse(raw: Record<string, unknown>): Settings` implementing data-model.md "AutoOrderSettings": keys `workspace_auto_order` (missing or non-boolean means false), `workspace_pause_after`, `workspace_stale_after` (integer ≥ 1, else that key's default), `workspace_archive_after` (integer ≥ 1 or the string `"off"`, else default); then if not `pause_after < stale_after` and (archive Off or `stale_after < archive_after`) reset all three thresholds to defaults. Also `export function valid(s: Settings): boolean` for the order rule, and `export function toFile(s: Settings): Record<string, unknown>` for writing. Tests in `src/workspace_activity.test.ts`: per-key fallback, all-reset on out-of-order, `"off"`, non-integers, zero.
- [X] T003 (after T002) In `src/settings.ts`, add `export function autoOrder(file = path()): workspaceActivity.Settings { return workspaceActivity.parse(read(file)); }` with a doc comment like its neighbours. Test in `src/settings.test.ts` (create if missing) using a temp file.
- [X] T004 In `src/workspace_activity.ts`, add `export class Clock` per data-model.md "ActivityClock": fields `clock = 0`, `guard = 0`, `last_activity: number | null = null`, `last_tick: number`; `constructor(now: number)`; `activity(now: number)` sets `last_activity = now`; `advance(now: number, pause_after_ms: number)` implements exactly: `elapsed = min(max(0, now - last_tick), 2000)`; `open = last_activity === null ? 0 : max(0, last_activity + pause_after_ms - last_tick)`; `clock += min(elapsed, open)`; `last_tick = now`; `paused(now, pause_after_ms)`. Tests: continuous activity advances 1:1; a 60 min quiet period after activity advances exactly `pause_after`; a 10 h gap between two ticks (sleep) advances at most 2000 ms; a fresh Clock (after restart) does not advance until `activity()`.
- [X] T005 In `src/workspace_activity.ts`, add `export type Group = "active" | "stale"` and `export function step(idle_ms: number, s: Settings): 0 | 1 | 2 | 3 | 4 | 5` per data-model.md "Fade step": 0 when `idle ≤ stale_after`; with S = stale_after, E = archive_after or S + 480 min when Off: step k (1..4) from `S·(E/S)^((k-1)/4)`, step 5 from E. Tests: defaults give boundaries at 10 min, ~26 min, ~69 min, ~182 min, 480 min; Off with stale 600 min ends at 1080 min; monotonic.
- [X] T006 In `src/workspace_activity.ts`, add `export function regroup(items: Item[], clock: number, s: Settings): boolean` where `Item = { id: number; archived: boolean; active_at: number; group: Group }` (the real `Workspace` satisfies it structurally). It moves active→stale when `clock - active_at > stale_after_ms`, and stale→active when `clock - active_at ≤ stale_after_ms` (a stale workspace that became active again is placed at the end of the active group); then reorders `items` in place: active (current relative order), stale by idle ascending with ties in previous relative order, archived (current relative order). Returns whether order or any group changed. A workspace with `active_at === 0` is "first seen": set its `active_at` to `clock` before grouping (covers every creation path, including `Store.add` from the starter workspace and `viewer_protocol.open`). Also add `export function resync(items: Item[], clock: number, s: Settings): void` that sets every unarchived workspace's `group` from its idle time without reordering; the daemon calls it every tick while auto-order is off and once on the off-to-on transition before the first `regroup`, so switching on keeps the current relative order (FR-027). Tests for spec Story 1 scenarios 1 to 6 at the function level, stability over many calls, first-seen, and switch-on order preservation.
- [X] T007 In `src/workspace_activity.ts`, add `export function moveAllowed(items: Item[], target: number, before: number, enabled: boolean): boolean` per data-model.md "Move rule" (`before === target` means "last", as `workspace.moveBefore` does; with auto-order on, false when target is stale or the landing index is past the index of the first stale workspace; the slot right after the last active workspace is allowed). Tests for each case and for auto-order off.
- [X] T008 (after T005) In `src/runtime.ts`, add to `Runtime`: `auto_order = workspaceActivity.defaults`, `activity = new workspaceActivity.Clock(clock.milliTimestamp())`, and `applied: { enabled: boolean; archive_after: number | null } | null = null` (the settings last applied to the guard, see T032). Add `markActivity(workspace: number | null, now = clock.milliTimestamp())`: calls `activity.activity(now)` and, when `workspace` is a known id, sets its `active_at = activity.clock`. In `src/workspace.ts` `Workspace`, add `active_at = 0` (activity-clock ms; 0 means first seen, handled by `regroup`), `group: workspaceActivity.Group = "active"`, `auto_archived = false`.
- [X] T009 (after T008) In `src/persist/checkpoint.ts`, capture top-level `auto_order: { clock, guard, applied }` (`applied` nullable) and per workspace `active_at`, `group`; restore them inside `checkpoint.restore` (so both recovery, `src/persist/recovery.ts:66`, and handoff, `src/persist/handoff.ts:411`, get them) with defaults: `auto_order` missing → `{clock: 0, guard: 0, applied: null}`, `active_at` missing → 0 (first seen), `group` missing or unknown → `"active"`. Add lines to `src/fixtures/checkpoint.schema` in the file's existing syntax (optional fields as the two-line `X: optional` / `X?: type` form). Run `bun test src/persist/checkpoint.test.ts`; no version bump, no migration.
- [X] T010 (after T008) In `src/workspace.ts` `Store`, change `save(path, selected)` to `save(path, selected, auto_order: { clock: number; guard: number; applied: ... | null })` and `load` to return `{ selected, auto_order }`; persist per-workspace `active_at` (number ≥ 0, else 0) and `group` (`"active"`/`"stale"`, else `"active"`). Update the callers in `src/server.ts` (`saveWorkspaces` ~144, the cold-start load ~309 and the preferences load ~303) so a cold start without a checkpoint restores `runtime.activity.clock/guard` and `runtime.applied`. Update `src/workspace.test.ts`. In `src/runtime.ts`, call `markActivity(id)` from `unarchiveWorkspace` (which also clears `auto_archived`) and from workspace creation.
- [X] T011 In `src/server.ts` `run()`, load `this.runtime.auto_order = settings.autoOrder(settings.path(this.socket))` next to `auto_retry` (~line 292), and after the workspace and clock restore call the guard check from T032 (`armGuard(runtime.applied, runtime.auto_order, clock)`), so a setting changed by hand while the daemon was stopped still arms the guard (FR-021).

**Checkpoint**: core logic tested, state saved and restored, settings readable.

---

## Phase 3: User Story 1, active workspaces stay on top in a stable order (P1) 🎯 MVP

**Goal**: With `workspace_auto_order: true` in `settings.json`, the daemon's workspace list groups into stable active and idle-sorted stale workspaces, and drags cannot break the groups.

**Independent test**: integration test with short thresholds and `test.advance` (T020), or the sandbox (T046).

- [X] T012 [US1] In `src/server.ts` `collectNow` (after `runtime.raiseEntered()`, ~line 643), add an auto-order step. Use `const now = clock.milliTimestamp()` (not the tick's `Date.now()`, which `test.advance` does not move). Put the activity predicate in `workspaceActivity` as pure functions with unit tests: a pane agent counts only when `state === "working" && !paused && attention !== "needs_input"` (a `permission` hook with `confirm === "screen"` leaves state `"working"`, `src/agents.ts:316`); a non-corgi headless session (`runtime.sessions`, `s.workspace_id`) counts only when `status() === "working" && !s.agent().paused && s.attention() !== "needs_input"`. For each unarchived workspace with a counting agent, call `runtime.markActivity(id, now)` (research R2). Then `runtime.activity.advance(now, pause_after_ms)` (always, FR-005). Then, if auto-order is off, `workspaceActivity.resync(...)`; if on (and on the off-to-on transition call `resync` first), `workspaceActivity.regroup(...)`; if anything changed, call `runtime.changed()` and `this.saveWorkspaces()`.
- [X] T013 [US1] In `src/server.ts` `request()` (where `cl.viewer` is known), when a viewer connection sends `session.command` containing `pane.input` whose data is not a mouse report (`keys.mouseReport`) or focus report (`\x1b[I`, `\x1b[O`), or sends `pane.paste`, call `runtime.markActivity(runtime.workspaces.owner(pane)?.id ?? null)`. CLI connections (`cl.viewer` false: `pane.send`, `pane.keys`, `action`) must not count (FR-003). Also check how the viewer forwards mouse-wheel scrolling to a pane in alternate-screen apps (`src/controller.ts`, `src/mirror.ts`): if wheel events become arrow-key input, they must not count as typing (FR-003); tag or filter them so they are excluded, with a test. Unit or integration test both paths.
- [X] T014 [US1] In `src/server.ts` `request()`, when a viewer connection sends `headless.start` with `corgi: true` or `headless.send` for a corgi session, call `runtime.markActivity(null)` (global activity only).
- [X] T015 [US1] In `src/session.ts` `build()` (~698-733), add per-workspace `stale_step` (`runtime.auto_order.enabled && !w.archived && w.group === "stale" ? workspaceActivity.step(runtime.activity.clock - w.active_at, runtime.auto_order) : 0`) and `auto_archived`, and session-level `workspace_auto_order: { enabled, pause_after, stale_after, archive_after: archive_after ?? 0 }`. Make `regroup`'s change detection include step changes: keep the last sent step per workspace (e.g. a `steps` map on runtime) and call `runtime.changed()` in the T012 step when any step changed.
- [X] T016 [US1] Add the snapshot lines from `contracts/protocol.md` to `src/fixtures/protocol.schema` (snapshot block ~734 and session level), refresh the pinned SHA-256 in `src/core_schema.test.ts` with `shasum -a 256 src/fixtures/protocol.schema`; run `bun test src/core_schema.test.ts`.
- [X] T017 [P] [US1] In `src/mirror.ts`, extend `interface Workspace` and `workspace()` (~592-630) with `stale_step` (default 0, clamp to 0..5) and `auto_archived` (default false), and `Runtime` with `workspace_auto_order: { enabled, pause_after, stale_after, archive_after } | null` (null when the daemon sends none, which marks an older daemon; T037 hides the setup rows on null). Tests in `src/mirror.test.ts` or the nearest existing mirror test.
- [X] T018 [US1] In `src/session.ts` `workspace.move` (~360), when `runtime.auto_order.enabled` and `!workspaceActivity.moveAllowed(items, target, before, true)`, do nothing and succeed (silent snap-back, FR-010).
- [X] T019 [US1] Viewer drag rule: add `stale_step` to `sidebar.WorkspaceEntry` (`src/sidebar.ts` ~537, default 0 in `workspaceEntry()`) and fill it in `controller.workspaceEntries` (`src/controller.ts` ~1836) from the mirror. Change `Drag.update(view, ids, x, y)` in `src/workspace_drag.ts` to also take an `allowed(source, before) => boolean` predicate supplied by the controller, and clear `drop`/`preview` when it returns false (dragged workspace stale, or target past the first stale row of the same machine; with auto-order off for that machine the predicate is always true); guard `dropWorkspace` in `src/controller.ts` (~1695) and the `workspace.move` case in `src/optimistic.ts` (~48) with the same predicate (`moveAllowed` from T007 on the mirrored items, with group derived from `stale_step > 0`). Tests in `src/workspace_drag.test.ts` and `src/optimistic.test.ts`.
- [X] T020 [US1] Create integration suite `tests/auto_order.test.ts` (see `tests/README.md`; a temp `settings.json` with auto-order on, pause 1, stale 3). Because the activity clock caps each tick at 2 s, add a suite helper `age(ms)` that loops `test.advance(2000)` followed by `test.settle` (which runs a collect) until `ms` has passed, while keeping something active (a working fake agent or periodic viewer input) when the test needs the clock to run; use it in every aging test. Covers Story 1 scenarios 1 to 6 and 8, the daemon no-op move (scenario 7), and that a group change is visible to two attached viewers within two settles (SC-002).

**Checkpoint**: US1 works end to end with the setting edited by hand.

---

## Phase 4: User Story 2, breaks don't age anything (P1)

**Goal**: pauses, restarts and sleep never age workspaces.

**Independent test**: integration test with pause 1 min, stale 3 min, a 10 min quiet period.

- [X] T021 [US2] In `tests/auto_order.test.ts`, add Story 2 scenarios: (1) idle grows by at most `pause_after` across a long quiet period and active workspaces stay active; (2) a working fake agent keeps the clock running until `pause_after` after it stops; (3) no group change caused by pause detection; (4) after a daemon restart (or handoff/reload) the clock resumes from the saved value and downtime is not counted. Use `test.advance` and the fake agent's `work`/`stop`.
- [X] T022 [US2] Verify `Clock` tick cap covers a large jump in one tick (sleep simulation, FR-014): add an integration assertion that a single 10 h `test.advance` (not the `age` helper) followed by one `test.settle`, even while an agent is working, changes no group and archives nothing.
- [X] T023 [US2] Confirm a handoff (`server.reload`) carries `auto_order` and per-workspace fields through `capture(r, true)`; add an assertion to an existing reload test (`tests/reloads.test.ts` or `tests/reload_snapshots.test.ts`) or to `tests/auto_order.test.ts`.

**Checkpoint**: US1 + US2 form the usable MVP.

---

## Phase 5: User Story 3, stale workspaces fade with age (P2)

**Goal**: stale names fade through five computed grays down to the napping-agent gray; only the name; selected row unchanged.

**Independent test**: `src/sidebar.test.ts` escape-sequence assertions plus theme screenshots.

- [X] T024 [US3] In `src/sidebar.ts` `palette.derived` block (~108-133), add `stale_names` as five `Style`s on `bg` with foregrounds along `muted` → `faint` → `nap` (where `nap = mix(colors.faint, colors.bg, 50)`, the same value as `nap_fg`): `mix(muted, faint, 40)`, `mix(muted, faint, 80)`, `mix(faint, nap, 20)`, `mix(faint, nap, 60)`, `nap` (match how `panel` is built; computed tints, no new palette token, per `docs/ui_styleguide.md`).
- [X] T025 [US3] In `src/sidebar.ts` `drawWorkspaces` (~1583-1606), pick the name style: selected or ghost rows keep `active_name`; otherwise `stale_step > 0` uses `stale_names[stale_step - 1]`, else `panel`. Only the name text uses it; the status row, badges and `(archived)` suffix keep their styles (FR-018). Do not change the disconnected-machine path (`writeExit`).
- [X] T026 [US3] Tests in `src/sidebar.test.ts`: each step renders its style before the name; step 0 renders `panel`; a selected stale workspace renders `active_name`; badges on a stale row keep `warm`/`accent`; an unavailable (disconnected machine) stale workspace still goes through the `writeExit` dimming path unchanged (FR-018).
- [X] T027 [US3] Contrast test in `src/palette.test.ts` (or `src/sidebar.test.ts`): on the Corgi theme and on Animal Style (`use("animal_style", hostColors)` as existing tests do), the fade steps are in strictly decreasing contrast order against `bg`, step 1 is below `muted`, and step 5 equals the napping-agent gray (FR-017).

**Checkpoint**: US3 visible in the sandbox.

---

## Phase 6: User Story 4, long-idle workspaces are archived automatically, safely (P2)

**Goal**: due workspaces are archived through the normal path unless blocked; guard after switch-on; notice and logs.

**Independent test**: integration test with archive 60 min and `test.advance`.

- [X] T028 [US4] In `src/archive_inventory.ts`, export the synchronous inventory as `export function inventoryStatus(runtime, workspace): { processes: number; available: boolean; partial: boolean }` (the name `processes` is already taken at :157; a thin wrapper over the existing `inventory()`; do not change `preview()` or `summary()` behavior).
- [X] T029 [US4] In `src/workspace_activity.ts`, add `export type Blocker = "last-workspace" | "on-screen" | "waiting-agent" | "process-list-unavailable" | "process-list-partial" | "running-process" | "served-link"` and `export function due(w: Item, clock: number, guard: number, s: Settings): boolean` (stale, not archived, archive not Off, `clock - active_at ≥ archive_after_ms`, `clock ≥ guard`) and `export function blocker(facts): Blocker | null` that returns the first matching reason in the order of data-model.md "Auto-archive blockers". Unit tests for each.
- [X] T030 [US4] In `src/server.ts`, after regrouping in the auto-order step, for each due workspace not checked in the last 60 s real time (`checked_at` map on runtime or server), gather facts: other unarchived workspaces exist; any client with `cl.viewer && cl.watched && cl.view_workspace === id`; any pane agent or non-corgi session with `state === "blocked"` or `attention === "needs_input"`; `archiveInventory.inventoryStatus(...)` (only if not already blocked by an earlier reason); `runtime.ports.enabled && runtime.ports.current.workspace(id).endpoints.length > 0`. If no blocker, run the archive outside the synchronous collect (queue it like other async work in the loop); just before calling `await this.execute({ "workspace.archive": { target: id } })` (same recovery saves as a manual archive), re-check `due`, on-screen and waiting-agent, and skip if any changed; then set `auto_archived = true`.
- [X] T031 [US4] Logging (FR-023): add a pure helper in `workspace_activity.ts`, e.g. `class Reported { report(id, reason): boolean; clear(id): void }`, that returns true only the first time a workspace reports a given reason or error name, with unit tests. In `src/server.ts` use `getLogger("auto_order")`: `info` "Auto-archived workspace" with `{ workspace, name }` on success; `warn` "Auto-archive blocked" `{ workspace, name, reason }` or "Auto-archive failed" `{ workspace, name, error: errors.name(error) }` only when `report` returns true; `clear` when the workspace is archived, becomes active, or the blocker clears.
- [X] T032 [US4] Guard (FR-021): add a pure `armGuard(applied: {enabled, archive_after} | null, next: Settings, clock: number): number | null` in `workspace_activity.ts` returning the new guard (`clock + archive_after_ms`) when `enabled` goes false→true (null `applied` with `enabled` true counts as a switch-on), `archive_after` decreases, or `archive_after` goes from Off to a value, else null; unit tests for each case. The daemon applies it (and stores `runtime.applied = {enabled, archive_after}`, saved with the clock) at startup (T011) and in the configure handler (T036).
- [X] T033 [US4] Notice (FR-022): in `src/controller.ts` `receiveSnapshot` (~8915-8930), before `receive` and before the early return for non-current machines, record `archived` by id for every workspace of the machine; after `receive`, for each workspace that flipped to archived with `auto_archived` set, call `this.notice(i18n.t\` Auto-archived ${name}\`)` (variable named `name`; leading space per convention). Works for any machine, not only the current one. Test in `src/controller.test.ts`, including a non-current machine.
- [X] T034 [US4] In `tests/auto_order.test.ts`, add Story 4 scenarios 1 to 10: quiet workspace archived; running process blocks then archives after exit (fake server); viewer on screen blocks; last workspace blocks; blocked fake agent blocks; unarchive resumes and lands at end of active group; archive Off; switch-on guard via a `settings.json` edit plus daemon restart (the configure path is tested in T039); notice field set; process list unavailable is covered by a unit test in `workspace_activity.test.ts` if it cannot be forced in integration.

**Checkpoint**: US4 safe in integration tests.

---

## Phase 7: User Story 5, configure the mode and thresholds (P2)

**Goal**: setup screen toggle and preset lists; validated; persisted; all viewers updated.

**Independent test**: `src/corgi_setup.test.ts` plus integration configure test.

- [X] T035 [US5] In `src/protocol.ts`, add op `workspace_auto_order.configure` per `contracts/protocol.md`: `operations`, `requests` shape (`enabled: ["?bool", null]`, `pause_after`, `stale_after`, `archive_after: ["?u32", null]`, 0 means Off for archive), `ReplyPayloads` (`Ok & { workspace_auto_order: {...} }`), `once()`, and `capabilities`. Add a sample to `src/fixtures/protocol-requests.json` and the request lines to `src/fixtures/protocol.schema`; refresh the pinned hash in `src/core_schema.test.ts`. Run `bun test src/protocol.test.ts src/core_schema.test.ts`.
- [X] T036 [US5] In `src/server.ts`, handle `workspace_auto_order.configure` next to `retry.configure` (~1160): merge with `runtime.auto_order`, reject with `Error("InvalidThresholds")` when `!workspaceActivity.valid(next)` or a value is 0 where not allowed (nothing written), else `settings.update(path, workspaceActivity.toFile(next))`, arm the guard (T032), set `runtime.auto_order`, `runtime.changed()`, reply with the full settings. Switching off keeps the current order (FR-027) and stops auto-archive; steps drop to 0 via T015.
- [X] T037 [US5] In `src/corgi_setup.ts`, add a daemon-wide section next to smart links and auto retry: a toggle "Auto-order workspaces" (`clever()` pattern ~2091) and three radio lists following the Shell precedent (~1863-1880): "Pause after" 1, 2, 5, 10, 15 min; "Stale after" 3, 5, 10, 15, 30, 60 min; "Archive after" 1, 2, 4, 8, 12, 24 h and Off. A current value not in the presets appears as an extra selected option. New Apply kinds: `{ kind: "auto_order"; on: boolean }` and `{ kind: "auto_order_threshold"; field: "pause_after" | "stale_after" | "archive_after"; minutes: number | null }`. Seed `setup.auto_order` from the mirrored runtime in `src/controller.ts` (~5879). Hide the rows when the mirrored `workspace_auto_order` is null (older daemon).
- [X] T038 [US5] In `src/controller.ts` `applySetup` (~5900), dispatch the new kinds to `configureAutoOrder(changes)` modeled on `configureAutoRetry` (~6098): send the request; on `InvalidThresholds` show `i18n.t\` Pause after must be shorter than stale after, and stale after shorter than archive after\``; on other errors the existing "the runtime did not accept the change" notice; on success update mirrored state and the setup copy.
- [X] T039 [US5] Tests: `src/corgi_setup.test.ts` (rows render with defaults, extra option for a non-preset value, Apply kinds), `src/controller.test.ts` (InvalidThresholds notice), and in `tests/auto_order.test.ts` the configure round trip (persisted in `settings.json`, both attached viewers see it, out-of-order rejected, malformed file falls back per FR-026).
- [X] T040 [US5] i18n: run `bun run i18n extract`, translate every new string in `locales/ja.json`, `locales/ko.json`, `locales/ru.json`, `locales/zh.json`, then `bun run i18n generate` and `bun run i18n check`; commit `src/i18n.generated.ts` and `scripts/install_i18n.generated.sh` if changed.

**Checkpoint**: all stories complete.

---

## Phase 8: Several machines (cross-cutting, FR-012)

- [X] T041 In `src/controller.ts` `workspaceRows` (~1610-1660), when a machine's mirrored `workspace_auto_order.enabled` is true, keep that machine's slots from the `workspace_order` preference but fill them in the daemon's order (slot-preserving sort); machines with auto-order off keep today's behavior. Test in `src/machine_sidebar.test.ts` next to the interleaving tests (~399-481).
- [X] T042 In `src/controller.ts` `dropWorkspace` multi-machine branch (~1698-1713), for a machine with auto-order on: refuse moves that break `moveAllowed` (snap back), and send `workspace.move` to that machine for an allowed within-machine reorder in addition to updating the preference. Test in `src/controller.test.ts`.

---

## Phase 9: Polish & cross-cutting

- [X] T043 [P] Document the feature in `docs/workspaces.md` (what auto-order does, the groups, fade, pause, auto-archive and its blockers) and the settings keys in `docs/reference.md`.
- [X] T044 [P] Update `docs/ui_styleguide.md` only if a new computed tint needs a line (the stale name fade).
- [X] T045 Run `bun format.ts`, `bun typecheck.ts`, `bun test src`, `bun build.ts --test` and `bun integration.ts auto_order` (rerun a flaky suite with `--jobs 1`).
- [X] T046 Create sandbox `tools/sandboxes/auto_order.ts` from `tools/sandboxes/workspaces.ts` and `tools/sandboxes/stars.ts`: `configure()` writes `settings.json` with auto-order on, pause 1, stale 3, archive 60; seed two workspaces with working fake agents, three that `stop` at staggered times, one running a long-lived process, one with a fake agent `block`ed; `intro` says what to watch (quickstart Q3).
- [X] T047 Visual check per quickstart Q5 with `bun tools/ghostty_screenshot.ts --sandbox auto_order -o shot.png` on the Corgi theme and on Animal Style with a light terminal; record whether the four steps are distinguishable. If not, stop and report (research R4) instead of changing the floor.

---

## Dependencies & Execution Order

- Phase 1 → Phase 2 → stories. T003 follows T002; T004 to T007 are in the same file (sequential); T008 follows T004 and T005; T009 and T010 follow T008; T011 follows T003, T010 and T032's pure `armGuard` (implement `armGuard` together with T011 if Phase 6 has not started).
- US1 (Phase 3) depends on Phase 2. US2 (Phase 4) depends on US1's tick (T012). US3 (Phase 5) depends on T015 and T017. US4 (Phase 6) depends on US1 (T012, T015). US5 (Phase 7) depends on Phase 2; T036's guard needs T032. Phase 8 depends on T017 and T019. Phase 9 last.
- Shared files: `src/server.ts` (T011, T012, T013, T014, T030, T031, T036), `src/controller.ts` (T019, T033, T038, T041, T042), `src/workspace_activity.ts` (T002, T004 to T007, T029): tasks touching the same file run sequentially.

## Parallel Opportunities

- T009 ∥ T010 after T008 (different files).
- After T015: T017 (mirror) ∥ T016 (schema) ∥ T024 (sidebar styles).
- T028 (archive inventory) ∥ T035 (protocol) ∥ T043 (docs).

## Implementation Strategy

- **MVP**: Phases 1 to 4 (US1 + US2). Auto-order works with hand-edited settings, groups stay stable, breaks don't age anything.
- **Increment 2**: US3 fade, then US4 auto-archive (needs the pause to be trusted).
- **Increment 3**: US5 setup screen and i18n, then several machines and polish.
