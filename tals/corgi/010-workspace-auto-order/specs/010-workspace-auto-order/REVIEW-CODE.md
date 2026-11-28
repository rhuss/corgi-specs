# Code Review: Auto-order workspaces by activity

**Spec:** specs/010-workspace-auto-order/spec.md
**Date:** 2026-11-17
**Reviewer:** Claude (speckit.spex-gates.review-code)
**Change:** `git diff main...HEAD` (6 feature commits + 2 review fix commits)

## Compliance Summary

**Overall Score: 97%** (66 of 68 checks compliant, 2 minor deviations, both on edge cases)

- Functional Requirements: 26/27 (FR-014 minor deviation on live handoff)
- Acceptance scenarios (US1 to US5): 31/31
- Edge cases: 13/14 (the "auto-archive fails" retry and log are compliant; FR-022 notice for a viewer attaching later is ambiguous, see below)
- Success criteria: 7/7 (SC-006 needs the screenshot check in walkthrough)
- Spec-declared constants: none (no `## Constants` section)

## Guide for Reviewers

Read these first:
1. `src/workspace_activity.ts` holds all pure logic: settings parse and validation, the pause-adjusted `Clock`, `regroup`/`resync`, fade `step`/`boundaries`, `moveAllowed`, `due`/`quickBlocker`/`blocker`, `Reported`, `armGuard`, and saved-clock `save`/`restore`.
2. `src/server.ts` `autoOrder()` runs on every collect tick (about 250 ms). It marks working agents, advances the clock, regroups and sends fade-step changes. `autoArchive()`, `archiveFacts()` and `autoArchiveNow()` handle archiving. Also look at the `pane.input`, `pane.paste` and `headless.*` hooks and the `workspace_auto_order.configure` op.
3. Viewer side:
   - `controller.ts`: `workspaceRows` refills slots for multi-machine, drag refusal is in `workspaceMoveAllowed`/`localBefore`, and the notice is in `noticeAutoArchived`.
   - `sidebar.ts`: `stale_names`.
   - `corgi_setup.ts`: the "Workspace order" page.

## Functional Requirements

| FR | Implementation | Status |
|----|----------------|--------|
| FR-001 activity: working agents (pane or headless), viewer keys and pastes, create and unarchive | server.ts autoOrder, typedIn, pane.paste hook; runtime.ts markActivity, createWorkspace, unarchiveWorkspace | Compliant |
| FR-002 working = processing a turn only | workspace_activity.ts `working()` (state working, not paused, not needs_input; initializing excluded) | Compliant |
| FR-003 focus, scroll, click, select and CLI or script text not activity | `typing()` filters mouse and focus reports; only `cl.viewer` pane.input counts | Compliant |
| FR-004 idle excludes pauses, downtime and sleep | Clock: tick cap 2 s, last_activity null after start | Compliant |
| FR-005 tracking while off | autoOrder always runs the clock and resync | Compliant |
| FR-006 active above stale | regroup | Compliant |
| FR-007 active order stable | regroup keeps relative order of non-woken actives | Compliant |
| FR-008 entering active goes to end | regroup `woke` set; create pushes last; unarchive marks activity | Compliant |
| FR-009 stale by idle, stable ties | stable sort by active_at desc | Compliant |
| FR-010 drag within active, refuse and snap back | moveAllowed in session.ts, optimistic.ts, workspace_drag.ts, controller.ts | Compliant |
| FR-011 same order everywhere, survives restart | daemon-owned order, saved in workspaces.json and checkpoint | Compliant |
| FR-012 per machine; groups kept within machine | per-daemon settings; controller.ts workspaceRows slot refill | Compliant |
| FR-013 pause after no activity and no Corgi prompt | Clock.advance `open` window; headless.start/send corgi hook | Compliant |
| FR-014 pause starts at last activity + pause after, never earlier; sleep is paused | Clock; tick cap | **Minor deviation:** a live handoff resets `last_activity`, so the pause starts at the handoff (review-findings R1) |
| FR-015 active normal color | staleStep returns 0 for active | Compliant |
| FR-016 5 geometric steps, redraw only on step change, Off spans +8 h | boundaries/step; server stale_steps | Compliant |
| FR-017 palette colors, darkest = napping gray | sidebar.ts stale_names from palette mixes (darkest below faint is a user decision) | Compliant |
| FR-018 name only, distinct from disconnected dimming | sidebar.ts style applies to the name line only | Compliant |
| FR-019 archive without dialog, as manual | autoArchiveNow -> execute workspace.archive | Compliant |
| FR-020 blockers, recheck later | quickBlocker/blocker, 60 s recheck, full recheck before archiving (fixed in review) | Compliant |
| FR-021 guard after switch on, lower, or Off->value | armGuard in configure and at startup | Compliant |
| FR-022 notice naming auto-archived workspaces | controller.ts noticeAutoArchived on the archive transition | Compliant (live viewers); a viewer attaching later gets no notice (review-findings R8, ambiguous) |
| FR-023 log every auto-archive; blocked or failed once per reason | autoOrderLog info/warn and Reported (set per workspace, fixed in review) | Compliant |
| FR-024 four settings and defaults | workspace_activity.ts defaults | Compliant |
| FR-025 setup screen presets, live, persisted, hand-editable | corgi_setup.ts, settings.ts, configure op | Compliant |
| FR-026 order validation, per-key fallback | parse/valid/configure, InvalidThresholds notice | Compliant |
| FR-027 off keeps order and drops fade; on forms groups | resync and regroup transition in autoOrder | Compliant |

## Extra Features (Not in Spec)

- The `visible` sync field (viewer.ts, protocol.ts, peer.ts) lets a viewer showing another machine not count as "on screen" here. It supports the FR-020 wording ("not a remote machine's remembered selection"), so it is in scope.
- The `tools/sandboxes/auto_order.ts` sandbox and docs updates support the independent tests.

## Code Quality Notes

See `review-findings.md`. The remaining items are Minor: naming, a duplicate wire decoder, a derived saved field, and inferring the group from the fade step.

# Deep Review Report

**Gate: PASS** (after fix round 2)

| Agent | Found | Fixed | Remaining | Status |
|-------|-------|-------|-----------|--------|
| Correctness | 4 | 2 | 1 (+1 Notable) | completed |
| Architecture & Idioms | 8 | 2 | 6 | completed |
| Security | 2 | 1 | 0 (+1 Notable) | completed |
| Production Readiness | 5 | 3 | 0 (+2 Notable) | completed |
| Test Quality | 9 | 6 | 3 | completed |
| Goal Alignment | 0 | 0 | 0 | skipped (no PR found) |
| CodeRabbit (external) | 0 | 0 | 0 | completed |
| Copilot (external) | 0 | 0 | 0 | skipped (disabled in config) |
| Codex (external) | 2 | 1 | 1 | completed |
| Round-1 re-review | 3 | 3 | 0 | completed |
| Test Suite (regression) | 0 | 0 | 0 | passed |

Several findings were reported by more than one source and are deduplicated in `review-findings.md`.

MVP: Test Quality (9 findings)

Key fixes applied:
1. The auto-archive now rechecks every blocker, including processes and served links, before it runs (security, Codex, architecture). Commit `e66735a4`.
2. The process-list scan is staggered to one workspace per tick, which also queues at most one archive per tick (production). Commit `e66735a4`.
3. Each blocker or error is logged once per workspace while the workspace stays due (correctness, production). Commit `e66735a4`.
4. A wall clock set back no longer delays or advances the pause, and no longer stalls archive rechecks (correctness, re-review). Commits `e66735a4` and `e36d3055`.
5. Bookkeeping for closed workspaces is pruned (production). The round-1 null check bug was caught by a new test and fixed in `e36d3055`.
6. New tests:
   - the failure path, log once, and the recheck before archiving;
   - each blocker wired through the daemon;
   - headless agent activity;
   - switching off;
   - `typing()`;
   - malformed `restore()`;
   - backward clock jumps.

Remaining: 11 Minor, 4 Notable, 0 Critical or Important. Details are in `review-findings.md`.

Post-fix spec coverage: 27/27 FRs still implemented (no requirement code removed).

## Follow-up fixes

Commit `32465c12` (daemon: tidy auto-order after review) addressed these remaining Minor findings:

- R1: a live handoff (`server.reload`) now saves how long ago someone last worked (`auto_order.since_activity`, live checkpoints only) and restores the pause anchor from it, so a reload is not counted as downtime. Cold starts and recovery checkpoints still count as paused. Covered by unit tests for save/restore and checkpoints, and a new integration case (`test_a_reload_keeps_the_pause_going`), checked to fail without the fix.
- R2: `headless.ts` marks activity only after it validated and sent a Corgi session's prompt (or started a Corgi session); the raw parse in `server.ts` is gone.
- R5: the viewer decodes settings and fade steps with `workspaceActivity.fromWire` and `stepFromWire`, which clamps to `steps` instead of a literal 5.
- R6: the cross-machine `moveOn` reuses `assume` on the target machine's task lane. A move the daemon drops snaps back silently; other errors (such as a lost connection) show the usual notice.
- R7: `Clock.clock` became `reading`, `Clock.activity()` became `worked()`, `Runtime.activity` became `work_clock`, `Runtime.applied` became `guard_settings`, and `stale_steps` moved to `Server`. Saved and wire field names are unchanged.
- R9: the archive Off assertion now runs while Delta is stale with nothing holding it back, and checks the daemon has archive Off. The guard assertion now starts with archive Off, lets Bravo idle past "archive after", then turns archive on by a restart.
- R10: new controller test for a dropped cross-machine move (shown at once, then snapped back with no notice) and a lost reply (snapped back with a notice). Allowed drops now check the shown order.
- R11: the Corgi prompt test now covers prompts to an agent's session, an unknown session, an ended Corgi session and a malformed prompt.

Intentionally left as is: R3 (the group is saved and recomputed), R4 (viewers infer the group from the fade step) and R8 (`auto_archived` is not saved; the notice is only for attached viewers).
