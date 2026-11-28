# Quickstart: validate auto-order

## Prerequisites

- `bun build.ts --no-native` (or a full build when native code changed), `bun build.ts --test` for integration tests.
- Unit tests: `bun test src`. Typecheck and format: `bun typecheck.ts`.

## Q1. Unit and schema checks

```bash
bun test src/workspace_activity.test.ts src/settings.test.ts src/sidebar.test.ts \
  src/workspace_drag.test.ts src/optimistic.test.ts src/corgi_setup.test.ts \
  src/persist/checkpoint.test.ts src/core_schema.test.ts src/protocol.test.ts
```

Expected: all pass, including pinned schema hashes and a checkpoint captured with `auto_order`, `active_at` and `group`.

## Q2. Integration suite (daemon clock driven by `test.advance`)

```bash
bun build.ts --test && bun integration.ts auto_order
```

Covers: grouping and stable order (Story 1), pause and the 2 s tick cap (Story 2), auto-archive with each blocker and the switch-on guard (Story 4), configure validation (Story 5).

## Q3. Sandbox walkthrough

```bash
./go.ts --sandbox auto_order
```

The sandbox writes `settings.json` with auto-order on and short thresholds (pause 1 min, stale 3 min, archive 60 min), and seeds workspaces: two with working fake agents, three that stop at staggered times, one running a dev server, one with an agent blocked on a permission prompt.

1. Watch the busy workspaces stay on top in a fixed order while their agents flip between working and idle.
2. After about 3 minutes the quiet ones drop below and start fading; the earliest-stopped is lowest.
3. Type in a stale workspace: it jumps to the end of the active group.
4. Try dragging a stale workspace, or a busy one below the first stale row: it snaps back.
5. Stop all agents and wait 5 minutes: nothing moves after the first minute (pause).

## Q4. Settings

Open Corgi setup, change each threshold, choose an out-of-order value (pause 10 with stale 5) and check the notice; restart with `./go.ts --reload` and check the values persist.

## Q5. Fade on both themes (SC-006)

```bash
bun tools/ghostty_screenshot.ts --sandbox auto_order -o auto_order_dark.png
```

Repeat with Animal Style on a light terminal. Check that the fade steps are distinguishable on the Corgi theme and Animal Style, that the darkest step matches the napping-agent gray, and that the selected stale row uses the normal selected style. If neighbouring steps are too close to tell apart, report it before tuning the mix percentages.
