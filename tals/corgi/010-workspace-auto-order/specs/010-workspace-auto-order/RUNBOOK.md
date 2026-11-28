---
runbook_version: 1
feature: 010-workspace-auto-order
status: drafted
mode: light
steps_total: 8
step_results: pending,pending,pending,pending,pending,pending,pending,pending
drafted_at: 32465c12
drafted_fingerprint: 9ffdbbb2051373b45317dac010eba757f4fe51368c4ee79fae3a82e4da9a6f3f
tested_at:
tested_fingerprint:
updated: 2026-11-17
---

# Try it: Auto-order workspaces by activity

<!-- runbook-status -->
> **Status:** drafted · 0 of 8 steps · Mode: light · Drafted at 32465c12 · 2026-11-17
<!-- /runbook-status -->

## What you're testing

With auto-order on, busy workspaces stay at the top of the sidebar in a fixed order, quiet ones sink below and fade toward dark gray, and long-idle ones are archived automatically unless something is still running. The journey builds Corgi, runs the feature's automated checks, then opens a sandbox with short thresholds (pause 1 min, stale 3 min, archive 60 min) and seven workspaces: two with busy agents, three whose agents stop, one running a long-lived program and one with an agent waiting on a permission prompt. You watch the groups form and fade, wake a stale workspace, try a refused drag, and change the thresholds on the setup screen.

## Test environment

No fixtures. Everything runs locally from this worktree; the sandbox lives under `/tmp/corgi-sandbox-$UID/auto_order` and is separate from your own Corgi.

## Steps

### Step 1 of 8: Build Corgi (US1)

**Why this step:** the sandbox and the integration suite run the binary built from this branch.

**Run:**

```
bun build.ts
```

**What you should see:** the build finishes without errors and `dist/corgi` exists.

**If you see something else:** a Zig error means the pinned toolchain is missing; `./scripts/zig` downloads it on the next run. A TypeScript error means the branch does not compile and nothing below is meaningful.

**Result:**

### Step 2 of 8: Run the auto-order unit tests (US1, US2, US3, US4)

**Why this step:** the clock, pause, grouping, fade steps, move rule and archive blockers are pure functions with their own tests.

**Run:**

```
bun test src/workspace_activity.test.ts
```

**What you should see:** every test passes, `0 fail`.

**If you see something else:** a failure names the rule that broke (for example the pause or a fade boundary); stop and look at it before trying the sandbox.

**Result:**

### Step 3 of 8: Run the auto-order integration suite (US1, US2, US4, US5)

**Why this step:** it drives a real daemon's clock to cover what is too slow to try by hand: breaks and restarts not aging anything, the sleep cap, auto-archive with each blocker, the switch-on guard, and the configure request.

**Run:**

```
bun build.ts --test && bun integration.ts auto_order
```

**What you should see:** the suite reports 9 passing tests and 0 failures.

**If you see something else:** integration suites can be flaky under load; rerun with `bun integration.ts auto_order --jobs 1` before investigating.

**Result:**

### Step 4 of 8: Open the auto-order sandbox (US1)

**Why this step:** a seeded world with short thresholds lets you watch the groups form within minutes.

**Run:**

```
./go.ts --sandbox auto_order
```

**What you should see:** a Corgi viewer with seven workspaces (api, web, billing, docs, mobile, site, infra) and an intro explaining what to watch. All names start in the normal gray.

**If you see something else:** if the workspaces are missing, the sandbox arrange step failed; its output in the terminal says which CLI call broke.

**Result:**

### Step 5 of 8: Watch quiet workspaces sink and fade (US1, US3)

**Why this step:** this is the core behavior: busy work stays put, quiet work sinks and fades by age.

**Do:**

1. Leave the sandbox alone for about 4 minutes, without typing into any pane.
2. Watch the workspace list while api and web keep working.

**What you should see:** api and web stay at the top in the same order the whole time. After about 3 minutes billing, docs and mobile drop below them, the one that went quiet first lowest, and their names turn a dimmer gray than api and web. The selected workspace keeps its normal highlight even if it is stale.

**If you see something else:** if nothing moves, check that auto-order is on (Step 7 shows the setting). If api or web jump around while their agents flip state, that is the bug this feature exists to prevent.

**Result:**

### Step 6 of 8: Wake a stale workspace (US1)

**Why this step:** typing in a stale workspace should bring it back to the end of the active group, not to the top.

**Do:**

1. Click a stale workspace, for example docs.
2. Type a few characters into its pane (keyboard input, not a click or scroll).

**What you should see:** docs moves up to sit right after api and web, and its name returns to the normal gray. api and web keep their order.

**If you see something else:** if docs stays stale, focusing alone was counted correctly as no activity but typing was not recorded; check that the keys went to the pane and not to the Corgi prompt.

**Result:**

### Step 7 of 8: Try a refused drag (US1)

**Why this step:** stale workspaces are ordered by age, so dragging them, or dropping a busy one among them, must snap back.

**Do:**

1. Drag a stale workspace (for example mobile) to the top of the list and release.
2. Drag api below the first stale workspace and release.

**What you should see:** in both cases the row snaps back to where it was, with no dialog. Dragging api to just below the last active workspace is still allowed.

**If you see something else:** a row that stays in the new place means the move rule is not applied in the viewer or the daemon.

**Result:**

### Step 8 of 8: Change the thresholds in setup (US5)

**Why this step:** the switch and the three thresholds are configurable, and an out-of-order combination must be refused with an explanation.

**Do:**

1. Open Corgi setup and select the "Workspace order" item.
2. Check that auto-order is on with pause 1 min, stale 3 min, archive 1 h (the sandbox values appear as selected options).
3. Choose "Pause after" 5 min (not shorter than stale 3 min).
4. Then choose "Stale after" 10 min followed by "Pause after" 5 min.

**What you should see:** in item 3 a notice explains that pause after must be shorter than stale after, and nothing changes. In item 4 both changes are accepted, and the quiet workspaces move back into the active group because 10 minutes have not passed yet.

**If you see something else:** if the item is missing, the viewer is talking to an older daemon; rebuild (Step 1) and reopen the sandbox.

**Result:**

## Not covered here

- **Breaks and sleep (US2):** waiting out a real lunch break or sleeping the machine takes too long and cannot be checked reliably by eye; Step 3's integration suite covers pauses, restarts, reloads and the 2 s sleep cap with a driven clock.
- **Auto-archive (US4):** the sandbox's archive threshold is 60 minutes, and the blockers (running program in site, waiting agent in infra, on-screen workspace, last workspace) need that long to show; Step 3 covers each of them. To try it by hand, set "Archive after" to 1 h and leave the sandbox running for an hour without viewing billing.
- **Fade on a light theme (US3):** the screenshot tool needs Xvfb, which this machine lacks; switch the terminal to a light theme and Corgi to Animal Style during Step 5 to compare by eye.
- **Several machines:** needs a second Corgi machine connected to the viewer.

## Coverage

- US1 (stable active group, stale group, drag rule): Steps 2 to 7.
- US2 (breaks don't age anything): Steps 2 and 3 only (automated), see Not covered here.
- US3 (fade): Steps 2 and 5; light theme not covered.
- US4 (auto-archive): Steps 2 and 3 only (automated), see Not covered here.
- US5 (settings): Steps 3 and 8.

## Results
