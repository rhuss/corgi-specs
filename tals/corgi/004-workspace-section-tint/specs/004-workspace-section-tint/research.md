# Research: Workspace Section Tint

## R1. How the tint color is computed (FR-008, FR-009)

- **Decision**: `tinted = mix(colors.bg, colors.text, amount)`, with `amount = value / 100 * cap`. `cap` adapts to the theme: it is the blend share that puts the tinted background at `CAP_SHARE = 0.6` of the color distance between `colors.bg` and `colors.selected`. The formula is `cap = CAP_SHARE * dist(bg, selected) / dist(bg, text)` (Euclidean RGB distance), clamped to `[0.02, 0.25]`. `palette.mix` takes whole percentages, which would lose most of the 0.02 to 0.25 range, so the tint uses a new fractional `palette.blend(a, b, t)` (see data-model).
- **Rationale**: Blending toward `text` gives "lighter on dark, darker on light" on every theme, because `text` always contrasts with `bg`. Tying the cap to the theme's own `selected` distance keeps the tinted section closer to the plain background than the selected row is, on any theme, including terminal palettes whose `selected` is near or far from `bg`. With `CAP_SHARE = 0.6`, Corgi's dark theme (bg `[24,27,32]`, selected `[51,57,65]`, distance about 52) gets a maximum tint about 31 units from bg. The selected row stays about 21 units away, and hover (halfway) about 10 units away.
- **Alternatives considered**:
  - A fixed cap, for example 10 percent toward text. Simpler, but on terminal themes with a subtle `selected` it can overshoot the selected tint, which breaks FR-009.
  - Blending toward `surface` was rejected in the brainstorm (direction not guaranteed on terminal themes).
  - A cap at 50 percent of the selected distance makes the maximum equal today's agent hover color. Rejected because the user asked for clearer separation than that; 0.6 trades a little hover contrast for a stronger section.
  - The degenerate theme where `selected == bg`: the clamp floor of 0.02 keeps the slider doing something. FR-009 cannot hold there anyway, because the selected row is invisible today.

## R2. Where the tint is painted (FR-006, FR-007)

- **Decision**: `View.drawFrame` already paints every sidebar row with `panel` before drawing the lists. For rows `0 .. middle() - 2` (split view), or all rows in the workspaces drawer, it paints columns `0 .. width - 2` with a per-frame `ws_panel` style (muted fg, explicit truecolor tinted bg). The border column keeps today's style. `drawWorkspaces` takes the section's panel style instead of the module-level `panel` wherever it resets the background inside the section. `drawPorts`/`portLine`, `statusPart` and `drawResources` write no background of their own (they inherit the row's), so they need no change.
- **Rationale**: Explicit styles keep the change local and testable. The rule row (`middle() - 1`), the agent section, the scope header, the search row and the border column stay byte-identical. At value 0, `ws_panel === panel`, so the default rendering is unchanged (SC-001).
- **Alternatives considered**: Recoloring the rendered bytes of the workspace section, as `writeTint` does. Rejected: `bg` is emitted as SGR 49 (the terminal default) when Corgi keeps the terminal background, and `recolor` only rewrites truecolor parameters, so those cells would be missed.

## R3. Truecolor and "kept" terminal backgrounds

- **Decision**: The tinted background is always emitted as `48;2;r;g;b`, computed from `colors.bg`, which holds the terminal's background when Corgi keeps it.
- **Rationale**: The existing hover tint (`hover_bg = bgRgb(hover_rgb)`) already works this way, so the tint degrades exactly as hover does (edge case "terminals without truecolor").

## R4. Workspace row hover (FR-018)

- **Decision**: Add `View.workspace_hover: number | null` (absolute workspace index). `render.ts` sets it next to `side.hovered`, using `View.hit(x, y)` whose `tag: "workspace"` result already maps pointer rows to workspace indexes. It uses the same guards as the agent hover (pointer present, not dragging, no card, no overlay). A hovered workspace that is neither active nor ghost paints its name, status and readings rows with `bgRgb(mix(section_bg, colors.selected, 50))`.
- **Rationale**: This reuses the existing hit test and hover guards. At value 0, `section_bg = colors.bg`, so the color equals today's agent `hover_rgb`, which matches the spec.
- **Alternatives considered**: Tracking hover in the controller. Rejected: agent hover is derived at render time from `u.pointer`, and workspace hover should match it.

## R5. Two sliders on the Visual flourishes page (FR-001 to FR-003, FR-012)

- **Decision**: Generalize the setup slider. Add `SliderId = "corgi_intensity" | "workspace_tint"`. The `Option` keeps `slider?: number` and gains `slider_id`. The line tags `intensity` and `intensity_ends` carry a `slider` field. `intensity_drag` becomes `slider_drag: { id: SliderId; value: number } | null`. The hit `{ intensity }` becomes `{ slider, value }`. `intensityKey` becomes `sliderKey`: it acts on the option under the cursor (`cursor` 0 is the corgi slider, 1 is the workspace tint), so up/down keeps moving between options as it does on every page. `previewIntensity` stays (the corgi preview, render and value column use it), and `previewSlider(id, prefs)` is added. The `Apply` union gains `{ kind: "workspace_tint"; value: number }`, and `controller.applySetup` saves it like `corgi_intensity`.
- **Rationale**: This is the smallest change that keeps the corgi slider's behavior and tests intact while adding a second slider with identical controls.
- **Layout**: corgi lead, corgi slider and ends, blank, "Preview", corgi preview rows, blank, the workspace tint lead ("Workspace section background."), its option, its bar, its ends ("0 Off" … "100 Strong"). This keeps the corgi preview next to the corgi slider.

## R6. Preference storage (FR-004, FR-013, FR-014)

- **Decision**: `Preferences.workspace_tint = 0`. `parse()` accepts `Number.isInteger(v) && 0 <= v <= 100`, and reads anything else as 0. `preferences.update({ workspace_tint })` persists it in `viewer.json`.
- **Rationale**: This mirrors `corgi_intensity`. Each viewer has its own value, because viewer preferences are per viewer.

## R7. Sandbox world (FR-016)

- **Decision**: Add `tools/sandboxes/sidebar.ts`. `seed` creates four git repos (`api`, `web`, `docs`, `infra`), plus a small `serve.ts` that listens on an ephemeral port (`Bun.serve({ port: 0 })`) and prints it. `arrange` opens four workspaces. `web` gets a tab running the listener, so it shows ports. Each workspace gets fake `claude`/`codex` agent tabs, and `corgi pane send <tab> --enter -- work|block|stop` drives them into different states once they are up (polling `corgi tab list` or retrying with short waits, the same way other worlds wait on the runtime). `seed` writes `viewer.json` with `resources.enabled = true` (readings row on), keeping what the sandbox viewer saved. The intro gives the steps from the spec.
- **Rationale**: The fake agents already accept `work`, `stop` and `block`, and `corgi pane send` exists. No changes to the shared fake are needed.
- **Open risk**: The fake agent's first run in a fresh folder signs in. The world pre-writes the login files, as `accounts.ts` does (`.claude/.claude.json` with an `oauthAccount`), so agents start at their prompt.

## R8. Light-background verification (SC-002, SC-003)

- **Decision**: Unit tests drive `palette` through `use(theme, host)` for every built-in theme with no host, a dark host and a light host (the `day`/`night` hosts `palette.test.ts` already uses). They assert the direction (tinted luminance above bg on dark, below on light), the FR-009 distance ordering at 5, 50 and 100 percent, and monotonicity.
- **Rationale**: The sandbox inherits the terminal's background, so automated tests carry the light case.

## Constitution

`.specify/memory/constitution.md` is still the unfilled template, so there are no project gates to evaluate. The plan follows `AGENTS.md`/`HACKING.md` conventions instead: tests beside the source (`src/*.test.ts`, run with `bun test src`), `bun typecheck.ts`, translations in `locales/*.json`, and UI tokens per `docs/ui_styleguide.md`.
