# Tasks: Workspace Section Tint

**Input**: Design documents from `specs/004-workspace-section-tint/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ui-contract.md, quickstart.md

**Tests**: Included. The spec's success criteria (SC-001 to SC-003) are byte- and color-level properties that need automated tests, and the project keeps tests beside the source (`bun test src`).

**Conventions**: Run `bun test <file>` after each task touching that file and `bun typecheck.ts` at phase ends. New user-facing strings use `i18n.t` at draw time (see `locales/README.md`).

## Phase 1: Setup

- [X] T001 Read `AGENTS.md`, `HACKING.md` ("Try the UI"), `docs/ui_styleguide.md`, `locales/README.md`, and the design docs in `specs/004-workspace-section-tint/` (research R1 to R8, data-model, contracts/ui-contract.md) before editing; no file changes

## Phase 2: Foundational (blocking prerequisites)

- [X] T002 Add a fractional `blend(a: Rgb, b: Rgb, t: number): Rgb` (per channel `Math.round(a + (b - a) * t)`, `t` clamped to 0..1) and `sectionTint(value: number): Rgb | null` to `src/palette.ts`. `sectionTint` returns null for `value <= 0`; otherwise it returns `blend(colors.bg, colors.text, min(value,100)/100 * cap)` with `cap = clamp(0.6 * dist(colors.bg, colors.selected) / dist(colors.bg, colors.text), 0.02, 0.25)`, and `dist(bg,text) === 0` treated as cap 0.02. Also export `dist(a: Rgb, b: Rgb): number` (Euclidean RGB distance; `palette.ts` has none today) so T003 and the sidebar tests can use it. Read `colors` at call time (no caching), so theme switches apply on the next frame. Minimum step (plan review decision B): when `value > 0` and the blended color equals `colors.bg` on every channel, move each channel one unit toward `colors.text` (skipping channels where text equals bg), so any value above Off is visible.
- [X] T003 [P] Add palette tests in `src/palette.test.ts`: for every theme in `available_themes` (`corgi`, `animal_style`) crossed with no host, a dark host and a light host (reuse the `day`/`night` host objects and the `use(theme, host)` / `finally { use(undefined, null) }` pattern from the "unpicked, a light terminal gets Animal Style" test in `src/palette.test.ts`), so FR-009's "every built-in theme plus a dark and a light terminal background" is covered, assert that `sectionTint(0) === null`; that the tinted `luminance()` is above bg's when bg is darker than text and below it when bg is lighter, for values 5, 50 and 100 (Corgi on the light host paints its own dark bg, so at least `animal_style` on `day` must exercise the light direction); that `dist(bg, sectionTint(v))` is non-decreasing over v = 0..100 in steps of 5; and that at v in {5, 50, 100}, `dist(bg, tinted) < dist(bg, selected)` and `dist(selected, tinted) > dist(mix(tinted, selected, 50), tinted) > 0`. Restore the palette after each test.
- [X] T004 [P] Add `workspace_tint = 0` to `Preferences` in `src/preferences.ts`. In `parse()`, set it from `d.workspace_tint` only when `Number.isInteger(d.workspace_tint) && d.workspace_tint >= 0 && d.workspace_tint <= 100`, else 0 (validation: "integer in 0..100; anything else reads as 0"). Make sure `preferences.update({ workspace_tint })` persists it.
- [X] T005 [P] Add preference tests in `src/preferences.test.ts`: missing key gives 0; 0, 55 and 100 are kept; -1, 101, 2.5, "50", null and true read as 0 without failing the whole parse; an update round-trips the value.
- [X] T006 Add `workspace_tint = 0` and `workspace_hover: number | null = null` fields to `View` in `src/sidebar.ts` (next to `corgi_intensity` and `hovered`), and make sure `clone()`/`with*` helpers carry them like the neighboring fields.

**Checkpoint**: palette helper, preference and view fields exist; `bun test src/palette.test.ts src/preferences.test.ts` passes.

## Phase 3: User Story 1, tell workspaces and agents apart (Priority: P1) 🎯 MVP

**Goal**: A slider on Visual flourishes tints the workspace section's background live and persists.

**Independent Test**: With value > 0, every non-border cell of the workspace section has the tinted bg, the agent section does not, and the value survives a restart.

### Tests for User Story 1

- [X] T007 [P] [US1] Add rendering tests in `src/sidebar.test.ts` at `workspace_tint = 100`. In the split layout, cells in rows `0 .. middle()-2`, columns `0 .. width-2`, that are not the active row or `[ + ]` carry `bgRgb(sectionTint(100))`. The rule row (`middle()-1`), the scope header row, the agent rows and the border column (`width-1`, including the workspace scrollbar) never carry it. Use fewer workspaces than fit, so the empty rows below the last workspace are checked too (spec edge case "rows that span the section edge"). In the workspaces drawer all list rows carry it; in the agents drawer none do. In the framed layout the tint stays inside the inner list area and the frame/margin columns do not get it. Use the existing test helpers in `src/sidebar.test.ts` for building a View and capturing output. Focus box (decision A): with the workspace list focused (`v.focus = "workspaces"`), the cells under the outline box's lines inside the section carry the tinted background while the outline keeps its foreground color; assert this too.
- [X] T008 [P] [US1] Add setup tests in `src/corgi_setup.test.ts`. The flourishes page lines contain two slider options (cursor 0 corgi, cursor 1 workspace tint) with their bars and ends. With cursor 1, left/right/home/end return `{ kind: "workspace_tint", value }` with 5-step clamping and leave the corgi value alone; with cursor 0 the existing corgi behavior is unchanged. A hit on the second bar starts a drag with slider `workspace_tint`; dragging updates `previewSlider("workspace_tint", prefs)` and finishing returns the apply. The flourishes value column still shows the corgi brightness.
- [X] T009 [P] [US1] Add a controller test in `src/controller.test.ts`, mirroring the existing corgi slider mouse-drag test (around lines 385-412, which finds the bar via `menu.hit` and drives `s.mouse`): find the workspace tint bar's 0 point via `menu.hit` (`hit.slider === "workspace_tint" && hit.value === 0`), press, drag with button 32 to the right, and release. During the drag `menu.previewSlider("workspace_tint", s.prefs)` is 100 while `s.prefs.workspace_tint` is still 0 and `update` is not called (FR-012/SC-004 preview); after release `s.prefs.workspace_tint` is 100, `update` was called once with `{ workspace_tint: 100 }`, and `s.prefs.corgi_intensity` is unchanged. Releasing again at the same value calls `update` no further (unchanged value is a no-op).

### Implementation for User Story 1

- [X] T010 [US1] Generalize the setup slider in `src/corgi_setup.ts` per data-model "Setup model changes". Add `type SliderId = "corgi_intensity" | "workspace_tint"`; add `slider_id` to `Option`; add a `slider: SliderId` field to the `intensity`/`intensity_ends` line tags; change the hit `{ intensity }` to `{ slider, value }`; replace `intensity_drag` with `slider_drag: { id: SliderId; value: number } | null`; rename `intensityKey` to `sliderKey` (act on the option under the cursor; return null when it is not a slider) and generalize `dragIntensity`/`finishIntensity`/`draggingIntensity` to the active drag; add `previewSlider(id, prefs)`; keep `previewIntensity(prefs)` as `previewSlider("corgi_intensity", prefs)`. In `click()` (the `"intensity" in hit` branch, around line 912), set `cursor` to the clicked slider's option index (0 for corgi, 1 for workspace tint, not a hard-coded 0) and start `slider_drag = { id: hit.slider, value: hit.value }`; `close()` and `back()` clear `slider_drag` as they clear `intensity_drag` today. Add `{ kind: "workspace_tint"; value: number }` to `Apply`. Update existing callers and tests that referenced the old names.
- [X] T011 [US1] Extend the "flourishes" page lines in `src/corgi_setup.ts`: after the corgi preview rows, add blank, lead `i18n.t\`Workspace section background.\``, the option `i18n.t\`Workspace tint\`` (slider = `previewSlider("workspace_tint", prefs)`, slider_id `workspace_tint`, action `adjust`), its bar line and its ends line drawn as `i18n.t\`0 Off\`` and `i18n.t\`100 Strong\``. Make the bar and ends drawing (`case "intensity"` / `"intensity_ends"`) use the line's slider id for the value, the focus highlight (only when the cursor is on that slider's option) and the right-hand label. Keep the corgi slider's look unchanged.
- [X] T012 [US1] Route keys and drags in `src/controller.ts`: replace `setup.intensityKey(...)` (around line 5325) with `setup.sliderKey(...)`; generalize the drag block around line 5914 to the active slider drag; in `applySetup` add `case "workspace_tint"`, mirroring `corgi_intensity` (skip if unchanged, set `this.prefs.workspace_tint`, `preferences.update({ workspace_tint })`, notice on error).
- [X] T013 [US1] Wire the preview into rendering in `src/render.ts` next to line 647: `side.workspace_tint = u.corgi_setup?.previewSlider("workspace_tint", u.prefs) ?? u.prefs.workspace_tint;`.
- [X] T014 [US1] Paint the section in `src/sidebar.ts`. Add a per-frame section style helper on `View`: `sectionStyle(): { panel: string; bg: Rgb }`, where `panel` is the module `panel` and `bg` is `colors.bg` when `sectionTint(this.workspace_tint)` is null, else `panel = new Style({ fg: "muted" }).sgr() + bgRgb(tinted)` and `bg = tinted`. T015 and T018 use this helper by this name. In `drawFrame` (non-framed branch), for rows in the workspace section (split: `row <= middle()-2`; drawer "workspaces": all rows; drawer "agents": none), write the section panel and splat `width-1` spaces, keeping the border cell as today. In the framed branch, leave the margin columns as `panel`, since the inner `lists().drawFrame` handles the tint. Focus box (decision A): `drawBox` (and the workspaces-drawer box edges) must write the section background behind outline glyphs on rows inside the workspace section, keeping the outline foreground; the border column itself stays as today.
- [X] T015 [US1] Thread the section style through workspace drawing in `src/sidebar.ts`. In `drawWorkspaces`, use `v.sectionStyle().panel` wherever it writes `panel` today (header `<`, emoji badge, after `[ + ]`, plain rows' `style`/`meta`, the trailing `w.write(panel)` resets after the status row and after `drawResources`, and the `${bar}${panel}` write). `drawPorts`/`portLine`/`writePortLabel`, `statusPart` and `drawResources` write no background of their own (they inherit the row's; `drawResources` only writes `selected_bg` on resource hover, which the caller's following `panel` write resets), so their signatures do not change. `[ + ]` keeps `button`, and active/ghost rows keep `active_name`/`active_meta`. At `workspace_tint = 0`, emitted bytes must be identical to today.
- [X] T016 [US1] Add translations for `Workspace section background.`, `Workspace tint` and `100 Strong` to `locales/ja.json`, `locales/ko.json`, `locales/ru.json` and `locales/zh.json`, following each file's style for the existing `Sidebar corgi brightness.` / `100 Bright` entries (`0 Off` already exists). Follow `locales/README.md`: run `bun run i18n extract` (adds the blank entries), fill them in, then `bun run i18n generate` and include the regenerated `src/i18n.generated.ts` and `scripts/install_i18n.generated.sh`; `bun run i18n` must report no missing or invalid entries for the new strings.

**Checkpoint**: T007 to T009 pass; the slider tints the section live and persists.

## Phase 4: User Story 2, keep the active and hovered workspace easy to spot (Priority: P1)

**Goal**: Workspace rows get a hover background halfway to `selected`, at every value; active and dragged rows are unchanged.

**Independent Test**: At value 100 and at 0, a hovered non-active workspace's rows carry `mix(section_bg, selected, 50)`; the active row carries `selected`; plain rows carry `section_bg`.

- [X] T017 [P] [US2] Add hover rendering tests in `src/sidebar.test.ts`. With `workspace_hover` set to a non-active workspace, its name, status and (when readings are on) readings rows carry `bgRgb(mix(section_bg, colors.selected, 50))`, at value 0 (equals `hover_rgb`) and at 100. Hovering the active workspace leaves it on `selected`. A ghost/dragged row keeps the ghost look. Resource cell hover (`resource_hover`) still shows `selected_bg` on its cells. With `workspace_offset > 0` (list scrolled), `workspace_hover` is the absolute index and highlights the matching shown row, not the row at that slot.
- [X] T018 [US2] Implement workspace row hover in `src/sidebar.ts`. In `drawWorkspaces`, when `v.workspace_offset + index === v.workspace_hover` and the row is neither active nor ghost, use a hover style (`fg muted` + `bgRgb(mix(v.sectionStyle().bg, colors.selected, 50))`, and `fg strong`/bold for the name like other rows) for the name, status and readings rows of that workspace, including their full-width fills (as the active branch does with `meta`). No bar is drawn for hover. Readings text (decision C): a hovered row's readings use the same text colors as an unhovered plain row (pass `tinted = false` to `drawResources`); only the background changes.
- [X] T019 [US2] Set hover from the pointer in `src/render.ts` next to `side.hovered = sidebar.agentIndexAt(...)` (around line 868), under the same guard: add `sidebar.workspaceIndexAt(side, x, y)` in `src/sidebar.ts`, returning `hit.workspace` when `View.hit(x, y).tag === "workspace"`, else null, and assign `side.workspace_hover`. No controller change is needed for redraws: `moveHover` in `src/controller.ts` (around line 7279) already sets `this.dirty = true` on every pointer move, wherever the pointer is.

**Checkpoint**: T017 passes; hovering workspaces in a running viewer highlights them.

## Phase 5: User Story 3, leave it off and see no change (Priority: P2)

**Goal**: Default users see today's sidebar (apart from hover under the pointer).

**Independent Test**: Value 0 with no workspace hover renders byte-identically to the rendering without the new code paths.

- [X] T020 [P] [US3] Add regression tests in `src/sidebar.test.ts`. For the split, workspaces drawer, agents drawer and framed layouts, with an active workspace, ports, the readings row and the scrollbar visible, render with `workspace_tint = 0` and `workspace_hover = null`. Compare the output against inline expected captures recorded from the unchanged sidebar: write this test and record its captures before starting T014 (run it against today's `src/sidebar.ts`), so it proves byte equality with the pre-feature rendering rather than with itself. Also assert that no `bgRgb(sectionTint(...))` or workspace hover byte sequence appears. Also check that `parse()` of a `viewer.json` without the key yields 0 (covered in T005).

**Checkpoint**: SC-001 is covered by tests.

## Phase 6: User Story 4, try it in a sandbox (Priority: P3)

**Goal**: `./go.ts --sandbox sidebar` opens a world that shows the feature.

**Independent Test**: The sandbox opens with at least 4 workspaces (one with a port, readings on) and at least 4 agents in different states; the intro lists the steps.

- [X] T021 [US4] Create `tools/sandboxes/sidebar.ts`, exporting `world: World`, modeled on `tools/sandboxes/accounts.ts` and `tools/sandboxes/clicks.ts`. `seed`: create git repos `api`, `web`, `docs` and `infra` under `s.dir` with a README and one commit each (`s.git`, `s.write`, `s.commit`, `s.pristine`). Write `serve.ts` in `web` (`Bun.serve({ port: 0, fetch: () => new Response("ok") })` that prints its port and stays alive). Pre-write the fake agents' login (`.claude/.claude.json` with an `oauthAccount.emailAddress`, as in `accounts.ts`) so agents start at their prompt. Set `resources.enabled: true` in the sandbox's `viewer.json` while keeping other saved keys; check `Sandbox.prepareHome` in `tools/sandbox.ts`, which rewrites `viewer.json`, and keep `resources` there or add the key after it runs. `arrange`: open the four workspaces (`corgi workspace new <name> --cwd <dir>`), add a `server` tab in `web` running `bun serve.ts`, and add `claude`/`codex` tabs (at least 4 agents total). Then drive them with `corgi pane send <tab> --enter -- work|block|stop` (retry briefly until each agent is up), leaving at least one idle. Close the default empty workspace as other worlds do. `intro`: use `table()` to list `prefix ,` or the actual setup key from the current keymap (check `tools/sandboxes/*.ts` intros and the keymap for how setup opens), "Visual flourishes → Workspace tint", "← → Home End" to adjust, "hover a workspace", "End, then compare the active row", and a note that a light terminal profile shows the darker direction.
- [X] T022 [US4] Run `./go.ts --sandbox sidebar` (or `bun tools/ghostty_screenshot.ts --sandbox sidebar -o /tmp/sidebar.png` where Ghostty and Xvfb are available) to check the world seeds and arranges without errors. If neither can run in this environment, at least import the module (`bun -e 'await import("./tools/sandboxes/sidebar.ts")'`) and type-check it, and record what was not verified.

## Phase 7: Polish & cross-cutting

- [X] T023 [P] Mention the slider in `docs/reference.md` under "Settings and troubleshooting" by appending a sentence to its first paragraph (the one naming **Panes → Shell**, **Theme** and **Clever Corgi**; Visual flourishes is not mentioned there yet): "**Visual flourishes** sets the sidebar corgi's brightness and an optional workspace tint that sets the workspace list apart from the agents (lighter on dark backgrounds, darker on light ones)."
- [X] T024 Run `bun typecheck.ts` and `bun test src` and fix any failures, including existing tests that referenced the renamed setup slider API (`intensityKey`, `dragIntensity`, `finishIntensity`, the `{ intensity }` hit, `intensity_drag`).
- [X] T025 Run `bun format.ts` (or the repository's formatter as described in `HACKING.md`) on the changed files, and confirm `git status` shows only intended changes (no `specs/` or `.specify/` files staged in source commits).

## Dependencies & Execution Order

- Phase 1, then Phase 2 (T002, T004 and T006 block later phases; T003 and T005 can run alongside them).
- US1 (Phase 3) depends on Phase 2. Within US1: T010, then T011, then T012; T013 and T014 depend on T006/T002; T015 depends on T014; T016 depends on T011.
- US2 (Phase 4) depends on T014 and T015 (the section style) and T006.
- US3 (Phase 5) depends on US1 and US2 (it guards both code paths), but T020's expected captures must be written and recorded before T014 touches `drawFrame`/`drawWorkspaces`; it then must still pass after T015 and T018.
- US4 (Phase 6) depends on US1 (the slider must exist for the intro to make sense). It can be written in parallel with US2/US3.
- Polish last.

## Parallel Opportunities

- T003 and T005 (different test files) in parallel with T002/T004.
- T007, T008 and T009 (three different test files) in parallel.
- T021 (sandbox) in parallel with Phase 4/5 once US1 lands.
- T023 (docs) any time after US1.

## Implementation Strategy

MVP is US1 (Phases 1 to 3): the slider and the tint. US2 adds the hover and the safety properties, which the user explicitly chose. US3 locks the default behavior with tests. US4 adds the sandbox for manual review and screenshots. Each phase ends with its tests passing and `bun typecheck.ts` clean.
