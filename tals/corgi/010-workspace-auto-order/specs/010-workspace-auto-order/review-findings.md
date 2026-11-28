# Deep Review Findings

**Date:** 2026-11-17
**Branch:** 010-workspace-auto-order
**Rounds:** 2 (round 1 fixed all Important findings; round 2 fixed Minor issues found by the round-1 re-review)
**Gate Outcome:** PASS
**Invocation:** quality-gate (ship pipeline)

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 | 0 | 0 |
| Important | 6 | 6 | 0 |
| Minor | 24 | 13 | 11 |
| Notable | 4 | - | 4 |
| **Total** | **34** | **19** | **15** |

Counts are after deduplication; the round-1 re-review added 3 Minor findings, all fixed in round 2.

**Agents completed:** 5/5 internal (Goal Alignment skipped: no PR found) + CodeRabbit (0 findings) + Codex (2 findings). Copilot skipped (disabled in config).

Fix commits:
- `e66735a4` daemon: check every blocker before an auto-archive and scan one process list a tick
- `e36d3055` daemon: keep auto-order's timing right after a wall clock set back

## Findings

### FINDING-1
- **Severity:** Important
- **Confidence:** 80
- **File:** src/server.ts:830-836 (autoArchiveNow)
- **Category:** correctness / security
- **Source:** security-agent (also reported by: codex, architecture-agent)
- **Round found:** 1
- **Resolution:** fixed (round 1, e66735a4)

**What is wrong:** The queued auto-archive re-checked only `others`, `on_screen` and `waiting` before running. The process list and served links were checked only at the tick that queued it.

**Why this matters:** A process or served link that appeared between check and archive (requests queued ahead of the job run first) would be stopped by an archive that never asks for confirmation. That breaks FR-020 and SC-004.

**How it was resolved:** `autoArchiveNow` now runs the full `workspaceActivity.blocker()` before archiving. A server test queues the archive, starts a process before it runs, and checks the workspace stays.

**External tool analysis (Codex):**
> [P2] Recheck every auto-archive blocker before archiving. If a process starts or a served endpoint appears after the workspace is queued but before `autoArchiveNow` runs, this final check recomputes those facts but only tests `others`, `on_screen`, and `waiting`.

### FINDING-2
- **Severity:** Important
- **Confidence:** 70
- **File:** src/server.ts:777-800 (autoArchive), src/archive_inventory.ts:106-117
- **Category:** production-readiness
- **Source:** production-agent
- **Round found:** 1
- **Resolution:** fixed (round 1, e66735a4)

**What is wrong:** Every due workspace past the cheap blockers was inventoried in the same tick. On macOS `native.inventory()` scans every process on the main thread. After a guard expiry, all checks lined up on one tick per minute.

**Why this matters:** With up to 31 due workspaces (a dev server in each is common), one tick per minute did N full process scans back to back, stalling every viewer.

**How it was resolved:** `quickBlocker()` was split out of `blocker()`. Each tick reads the process list for one workspace at most; the rest are not marked checked and go on the next ticks (about 250 ms apart). This also means at most one archive is queued per tick (addresses Notable production finding about archive bursts). Test: "auto-archive reads one process list a tick".

### FINDING-3
- **Severity:** Important
- **Confidence:** 88
- **File:** src/server.test.ts (autoArchiveNow failure path)
- **Category:** test-quality
- **Source:** test-quality-agent
- **Resolution:** fixed (round 1, e66735a4)

**What is wrong:** No test covered a failed auto-archive: the `auto_archived` reset, log once per error, retry, and the recheck before archiving.

**How it was resolved:** New server test "a failed auto-archive stays put, logs once and retries; one held back since its check stays".

### FINDING-4
- **Severity:** Important
- **Confidence:** 82
- **File:** src/server.test.ts (archiveFacts wiring)
- **Category:** test-quality
- **Source:** test-quality-agent
- **Resolution:** fixed (round 1, e66735a4)

**What is wrong:** The `process-list-unavailable`, `process-list-partial`, `served-link` and headless `waiting` blockers were only tested on hand-built `Facts`, never through the daemon (US4-10, SC-004).

**How it was resolved:** New server test "auto-archive waits on the process list, served links and waiting headless agents". It drives each blocker through `archiveFacts`, asserts each reason is reported once, then archives once all are clear.

### FINDING-5
- **Severity:** Important
- **Confidence:** 82
- **File:** src/server.ts:745-751 (autoOrder headless loop)
- **Category:** test-quality
- **Source:** test-quality-agent
- **Resolution:** fixed (round 1, e66735a4)

**What is wrong:** The headless-session activity loop (FR-001, clarification Q2) never ran in any test.

**How it was resolved:** New server test "auto-order counts headless agents processing a turn, but not Corgi's own". It covers the counted case plus corgi, exited, needs_input, paused and idle.

### FINDING-6
- **Severity:** Important
- **Confidence:** 80
- **File:** src/server.test.ts (FR-027 switching off)
- **Category:** test-quality
- **Source:** test-quality-agent
- **Resolution:** fixed (round 1, e66735a4)

**What is wrong:** Nothing tested switching auto-order from on to off: order kept, fade cleared, revision bumped, archiving stopped.

**How it was resolved:** New server test "switching auto-order off keeps the order, drops the fade and stops archiving". It now also checks bookkeeping cleanup for closed workspaces.

### FINDING-7 (Minor, fixed)
- **File:** src/workspace_activity.ts (Reported)
- **Source:** correctness-agent, production-agent
- **Resolution:** fixed (round 1)

`Reported` remembered only the last reason, so alternating reasons (on-screen / running-process) were logged on every flip. FR-023 asks for one log per workspace and reason. It now keeps a set per workspace until the workspace stops being due.

### FINDING-8 (Minor, fixed)
- **File:** src/workspace_activity.ts (Clock.advance / activity)
- **Source:** correctness-agent, production-agent (Notable), re-review
- **Resolution:** fixed (rounds 1 and 2)

A wall clock set back widened the open pause window by the jump (pause started late, SC-003). The round-1 fix shifted activity recorded after the jump a second time, so the pause could start too early. Now `rewind()` runs from both `activity()` and `advance()`, and unit tests cover both cases.

### FINDING-9 (Minor, fixed)
- **File:** src/server.ts (autoArchive 60 s throttle)
- **Source:** re-review
- **Resolution:** fixed (round 2)

A check stamped before a backward wall-clock jump held off rechecks until the clock caught up. A check "in the future" now counts as expired.

### FINDING-10 (Minor, fixed)
- **File:** src/server.ts, src/runtime.ts (stale_steps, archive_checked, archive_reported)
- **Source:** production-agent
- **Resolution:** fixed (rounds 1 and 2)

The maps were keyed by workspace id and never pruned. Round 1 added pruning, but it compared `get()` (which returns null) against undefined. The new test caught that and round 2 fixed it.

### FINDING-11 (Minor, fixed)
- **File:** src/workspace_activity.ts (configure)
- **Source:** architecture-agent
- **Resolution:** fixed (round 1)

Removed a dead zero-threshold guard that `valid()` already covers.

### FINDING-12 (Minor, fixed)
- **File:** src/workspace_activity.test.ts
- **Source:** test-quality-agent
- **Resolution:** fixed (round 1)

Added the missing unit tests: `typing()` (X10, urxvt, mixed report and key) and `restore()` with malformed saved clocks.

## Remaining Findings (Minor)

| # | Severity | File:line | Finding | Kind |
|---|----------|-----------|---------|------|
| R1 | Minor | src/workspace_activity.ts:272-290 (save/restore) | `Clock.last_activity` is not carried across a live handoff, so after a reload the pause starts at the handoff instead of last activity plus "pause after". This loses up to "pause after" of idle time per reload (FR-014 "never earlier"). | Ambiguous: carry it only on the live handoff path, not crash recovery, so a decision on which restore paths count as downtime is needed |
| R2 | Minor | src/server.ts:1271-1283 | The Corgi-prompt check reads raw `headless.send` input (`kind === "prompt"`) before `headless.ts` validates it. An invalid prompt, or one sent to an exited session, still ends the pause. This is a second parse of one wire value, against AGENTS.md. | Mechanical: mark activity in `headless.ts` after validation and a successful send |
| R3 | Minor | src/workspace.ts:136,191; src/persist/checkpoint.ts:219,377; src/fixtures/checkpoint.schema | `Workspace.group` is saved and restored, but the first tick always recomputes it (`resync`). It is a derived saved field that creates schema and migration debt. | Ambiguous: removing a saved field touches the saved-format policy |
| R4 | Minor | src/workspace_activity.ts:171 (`shown`); src/optimistic.ts:51-57; src/controller.ts:1742-1748 | Viewers infer the group from the fade step (`stale_step > 0`). Display output is being read back as state. | Ambiguous: needs a new additive `group` wire field |
| R5 | Minor | src/mirror.ts:601,634-644 | The wire decoder for auto-order settings lives in mirror.ts with its own `minutes` validator, and `stale_step` is clamped with a literal 5 instead of `workspaceActivity.steps`. | Mechanical: move `fromWire` next to `wire()` and use `steps` |
| R6 | Minor | src/controller.ts:1763-1778 (`moveOn`) | Duplicates the optimistic-command logic in `assume`, and catches every error silently, so a lost connection looks like a refusal. | Ambiguous: whether non-refusal errors should show a notice |
| R7 | Minor | src/workspace_activity.ts:71-80; src/runtime.ts:485-492 | Confusing names: `Clock.clock`, `r.activity.activity(now)`, `Runtime.applied`, and `stale_steps` on Runtime while its sibling bookkeeping is on Server. | Mechanical rename |
| R8 | Minor | src/workspace.ts:136 / src/persist/checkpoint.ts | `auto_archived` is not persisted (Codex P2). A viewer that misses the archive snapshot and reconnects after a restart gets no notice. The notice only fires on a live transition anyway, so persisting alone would not help. | Ambiguous: FR-022 "when a viewer is attached" could also mean a notice on later attach |
| R9 | Minor | tests/auto_order.test.ts:149-150, 266-268 | Two integration assertions can't fail for the reason their comments give. One is the archive Off check over about 10 simulated minutes; the other is a guard claim where Bravo becomes due exactly as the guard expires. | Mechanical: strengthen the assertion or fix the comment |
| R10 | Minor | src/controller.test.ts:490-541 | The refusal and snap-back branch of the cross-machine `moveOn` (FR-010) is untested, and allowed drops do not check the shown order. | Mechanical: add a test |
| R11 | Minor | src/server.test.ts (Corgi prompt test) | No negative test for `headless.send` with a prompt to a non-Corgi or unknown session. | Mechanical: add a test |

## Notable Observations

### NOTABLE-1
- **File:** src/server.ts:1338-1350
- **Category:** security
- **Description:** `workspace_auto_order.configure` (which can turn on auto-archive) is accepted from any socket client, not just viewers. This matches existing configure ops and the socket trust model.
- **Rationale:** If Corgi ever separates agent clients from viewer clients, this op belongs on the viewer side.

### NOTABLE-2
- **File:** src/workspace_activity.ts:9-10; src/server.ts collect loop
- **Category:** correctness
- **Description:** The 2 s tick cap treats any stall of the serial jobs queue longer than 2 s as paused time, not just sleep.
- **Rationale:** Idle time is only ever undercounted, so archives happen late and never early. Advancing the clock off the jobs queue would separate stalls from sleep.

### NOTABLE-3
- **File:** src/workspace_activity.ts; src/server.ts
- **Category:** production-readiness
- **Description:** The activity clock and throttle use the wall clock (`Date.now()`). Backward jumps are now handled explicitly. A monotonic source would remove the class entirely.

### NOTABLE-4
- **File:** src/server.ts (autoArchiveNow)
- **Category:** production-readiness
- **Description:** When the scanned workspace is clear, `autoArchiveNow` reads its process list again, so a tick can do two scans. This is accepted as the price of the recheck in FINDING-1.

## Post-Fix Spec Coverage

The fix rounds removed no requirement code. They only narrowed one check (the stagger), and that check still runs within a minute. All FR-001 to FR-027 remain implemented. `autoArchive`, `autoArchiveNow`, `blocker` and `Reported` still cover FR-019, FR-020 and FR-023.

## Test Suite Results

| Round | Test Command | Exit Code | Failures | Status |
|-------|-------------|-----------|----------|--------|
| 1 | bun test src | 0 | 0 | passed (3654 pass, 6 skip) |
| 1 | bun integration.ts auto_order | 0 | 0 | passed (8/8) |
| 2 | bun test src | 0 | 0 | passed (3654 pass, 6 skip) |

`bun typecheck.ts` and `bun format.ts --check` are clean after each round.
