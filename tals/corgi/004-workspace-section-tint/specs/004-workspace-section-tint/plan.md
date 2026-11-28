# Implementation Plan: Workspace Section Tint

**Branch**: `004-workspace-section-tint` | **Date**: 2026-11-02 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/004-workspace-section-tint/spec.md`

## Summary

Add a per-viewer `workspace_tint` preference (0 to 100, default 0) and a second slider on setup's Visual flourishes page. When the value is above 0, the sidebar paints the workspace section, above the split rule, with a background blended from `bg` toward `text`. That makes it lighter on dark themes and darker on light ones, up to a theme-relative cap below the selected tint. Workspace rows also gain a hover background (halfway to `selected`) at every value. A new `sidebar` sandbox world makes the feature easy to try and screenshot.

## Technical Context

**Language/Version**: TypeScript on Bun (repository toolchain)

**Primary Dependencies**: none new; uses `src/palette.ts`, `src/sidebar.ts`, `src/corgi_setup.ts`, `src/render.ts`, `src/controller.ts`, `src/preferences.ts`

**Storage**: `viewer.json` viewer preferences (new key `workspace_tint`)

**Testing**: `bun test src` (colocated `*.test.ts`), `bun typecheck.ts`

**Target Platform**: terminal UI (truecolor terminals; macOS and Linux)

**Project Type**: TUI application (viewer + daemon); this feature is viewer-only

**Performance Goals**: no measurable change in frame cost; per-frame work is a handful of color mixes and string builds

**Constraints**: value 0 must keep today's sidebar bytes, except workspace hover under the pointer (FR-005, SC-001); no new dependencies

**Scale/Scope**: about 7 source files, 1 new sandbox world, 4 locale catalogs, 1 doc section

## Constitution Check

The constitution file is the unfilled template, so there are no gates. Project conventions from `AGENTS.md` apply: colocated tests, typecheck, translations for new strings, sandbox for manual trials. **PASS** (no violations to justify). Re-checked after design: **PASS**.

## Project Structure

### Documentation (this feature)

```text
specs/004-workspace-section-tint/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/ui-contract.md
└── tasks.md            # from /speckit-tasks
```

### Source Code (repository root)

```text
src/
├── palette.ts            # add fractional blend helper + sectionTint(value) (cap per research R1)
├── palette.test.ts       # direction, cap and distance-ordering tests on dark and light palettes
├── preferences.ts        # workspace_tint field, parse with 0..100 integer validation
├── preferences.test.ts   # parse/default/invalid cases
├── sidebar.ts            # View.workspace_tint, View.workspace_hover; tinted fill in drawFrame;
│                         # View.sectionStyle() used by drawWorkspaces (helpers inherit the row bg);
│                         # hover background for workspace rows
├── sidebar.test.ts       # rendering tests: value 0 unchanged, tinted cells, untinted regions, hover, drawer, framed
├── render.ts             # wire preview-aware workspace_tint and workspace_hover into the sidebar View
├── corgi_setup.ts        # generalized slider (SliderId), second slider on flourishes page, Apply kind
├── corgi_setup.test.ts   # keys per cursor, drag, hit, lines
├── controller.ts         # applySetup "workspace_tint", generic slider drag handling
└── controller.test.ts    # apply persists + previews
locales/{ja,ko,ru,zh}.json  # new strings
docs/reference.md           # Settings and troubleshooting: mention the slider
tools/sandboxes/sidebar.ts  # new sandbox world
```

**Structure Decision**: single project; changes stay in the existing viewer modules listed above.

## Design

1. **Color** (research R1): `palette.sectionTint(value): Rgb | null` returns null at 0. Otherwise it returns `blend(colors.bg, colors.text, value / 100 * cap)`, with `cap = clamp(0.6 * dist(bg, selected) / dist(bg, text), 0.02, 0.25)`. It is recomputed per frame, so theme switches apply on the next redraw.
2. **Paint** (research R2): `drawFrame` fills the workspace section rows (split: rows `0 .. middle() - 2`; workspaces drawer: all rows; agents drawer: none) with `ws_panel` across columns `0 .. width - 2`. The border column keeps `outline`/`line`. `drawWorkspaces` uses the section style where it currently writes `panel`; the helpers it calls (`drawPorts`/`portLine`, `statusPart`, `drawResources`) write no background of their own and stay unchanged. `[ + ]`, the active/ghost rows and resource or port hovers keep their own backgrounds.
3. **Hover** (research R4): `render.ts` sets `side.workspace_hover` from `side.hit(pointer)` when its tag is `workspace`, under the same guards as `side.hovered`. Non-active, non-ghost hovered rows (name, status and readings rows) use `bgRgb(mix(section_bg ?? colors.bg, colors.selected, 50))`.
4. **Setup** (research R5): a generalized slider with `SliderId`. The flourishes page gets the second slider below the corgi preview. Keys act on the option under the cursor. Drag and hit carry the slider id. `Apply` gains `workspace_tint`.
5. **Preference** (research R6): the `workspace_tint` field, with parse validation and save through `preferences.update`.
6. **Sandbox** (research R7): `tools/sandboxes/sidebar.ts` with four workspaces, a port listener, the readings row on, and fake agents driven into states with `corgi pane send`.
7. **Docs and i18n**: add the slider to the settings paragraph in `docs/reference.md`, and add the new strings to all four catalogs.

## Testing Strategy

- **Unit (palette)**: every built-in theme (`corgi`, `animal_style`) with no host, a dark host and a light host; direction (lighter on dark, darker on light); monotonic in value; at 5, 50 and 100 (slider steps), `dist(bg, tinted) < dist(bg, selected)` and `dist(selected, tinted) > dist(hover, tinted) > 0`.
- **Unit (preferences)**: default 0; valid 0, 55 and 100 kept; -1, 101, 2.5, "50" and null read as 0; round-trip through update.
- **Unit (setup)**: lines for the flourishes page contain two sliders; keys change only the slider under the cursor; drag on the second bar previews and finishes with the `workspace_tint` apply; value column unchanged.
- **Unit (sidebar rendering)**: value 0 output equals captures recorded from the pre-feature sidebar before the paint changes land (no `section_bg` bytes) on split, workspaces drawer, agents drawer and framed layouts. Value 100: workspace section cells carry the tinted bg, while the rule row, agent rows, scope header and border column do not. A hovered workspace carries the hover color and an active one the selected color.
- **Controller**: applying `workspace_tint` updates prefs and persists; render picks up the preview during a drag.
- **Manual**: quickstart via `./go.ts --sandbox sidebar`.

## Complexity Tracking

No constitution violations to justify.
