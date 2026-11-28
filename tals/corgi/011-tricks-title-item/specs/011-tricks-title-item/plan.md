# Implementation Plan: Trick title-row items

**Branch**: `011-tricks-title-item` | **Date**: 2026-11-22 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/011-tricks-title-item/spec.md`

## Summary

Add a `title` drawing kind to Tricks: one line of spans (1 to 4 cells) with an optional press action, at most one per trick. The daemon validates it (authoritative width via Ghostty widths), enforces one per trick, and sends title views to viewers after all other views, sorted by trick ID. Viewers take title views from their home machine only and lay them out in the sidebar title row left of `[ + ]` with a pure layout function that shortens the title first and drops whole items, never moving `[ + ]`, `<` or the scope selector. Pressable items join the existing trick-control hits and focus cycle; presses go to the home daemon without switching machines. Code tricks get `corgi.draw(key, { kind: "title", … })`. Details and alternatives: [research.md](research.md).

## Technical Context

**Language/Version**: TypeScript on Bun (repo-pinned), Prettier-formatted

**Primary Dependencies**: none new; existing `tricks.ts`, `trick_ui.ts`, `trick_host.ts`, `trick_runner.ts`, `trick_markup.ts`, `trick_elements.ts`, `sidebar.ts`, `render.ts`, `controller.ts`, `text.ts`

**Storage**: N/A (drawings are ephemeral; no saved-state change)

**Testing**: `bun test src` (adjacent `*.test.ts`), `bun typecheck.ts`

**Target Platform**: Corgi daemon, viewer and code-trick runner (macOS, Linux)

**Project Type**: terminal application (daemon + TUI viewer + CLI)

**Performance Goals**: no trick code on redraw; identical sets send nothing; layout O(items) per frame

**Constraints**: no protocol/viewer/checkpoint/handoff version bump; runner must not load the native layer; AGENTS.md TypeScript style (string unions parsed once, palette tokens, one file per concern, tests beside code)

**Scale/Scope**: ≤ 16 running tricks, so ≤ 16 title items; 1 to 4 cells each

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is the unfilled template, so there are no ratified gates. The project rules in `AGENTS.md` stand in: tests beside the code, typecheck and format clean, no saved-format change without a state revision (none needed), no protocol bump (none needed), palette tokens only. **PASS** before and after design.

## Project Structure

### Documentation (this feature)

```text
specs/011-tricks-title-item/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/title-item.md
└── tasks.md            (/speckit-tasks)
```

### Source Code (repository root)

```text
src/
├── tricks.ts              # Title view type, parsing, viewActions/mapViewActions, width check hook, error names
├── tricks.test.ts
├── trick_host.ts          # ui.set: authoritative width, TitleExists; views(): title order + action namespacing; press(): view-level actions
├── trick_runner.ts        # corgi.draw title drawing, synchronous checks, press callback, view-level mapping in save()
├── trick_runner.test.ts
├── trick_host.test.ts     # new: setView/ordered helpers extracted from Host
├── trick_ui.ts            # title item drawing helper (spans + focus reverse video + hit)
├── sidebar.ts             # titleItems() layout, drawTitle()/drawTitleRow() items, hit() no fall-through, title_items field
├── sidebar.test.ts
├── render.ts              # Ui.title_tricks, hand items to the sidebar, title hits first
├── render.test.ts
├── controller.ts          # home machine title views (disconnect → []), trick-press without machine switch, owner lookup via viewActions
└── controller.test.ts
tests/tricks.test.ts       # integration: raw trick title item, click → one ui.press
docs/tricks.md             # title item section, raw table, limits
assets/corgi-tricks-skill.md
```

**Structure Decision**: Extend the existing Tricks modules in place; no new files besides tests already beside their modules.

## Implementation outline

1. **Contract (`tricks.ts`)**: `Title` interface and `View` union; `view()` case `"title"` (fields `kind, spans, color, action, slot`; `InvalidTitle` for empty; optional `measure` → `TitleTooWide`); `viewActions(view)`, `mapViewActions(view, map, slot)`; `titleWidth(spans, cells)` helper shared by daemon and runner (icon = 2).
2. **Daemon (`trick_host.ts`)**: `ui.set` passes `text.displayWidth`-based measure, rejects a second title (`TitleExists`); `views()` uses `mapViewActions`, emits titles last sorted by `manifest.id`; `press()` uses `viewActions`.
3. **Runner (`trick_runner.ts`)**: `Drawing` union with `TitleDrawing`; `draw()` builds the title view from `text` (markup) or `spans`, applies `color`, maps `press` to action `"0"`, checks width with `Bun.stringWidth`-based measure and `TitleExists` against its patches, all synchronously; `save()` uses `mapViewActions`.
4. **Viewer layout (`sidebar.ts`, `trick_ui.ts`)**: pure `titleItems()`; `drawTitle()` shortens the title to `titleRoom`, draws placed items (default color `muted`, reverse video when focused), pushes hits for pressable items unless redrawing dimmed; `hit()` returns `none` over items; framed layout through `lists()` offsets.
5. **Render/controller wiring**: `Ui.title_tricks`; controller derives it from `machines[0]` when connected; render sets `side.title_items` and orders title hits first; `trick-press` checks home title actions first and skips `onMachine()`; owner lookup uses `viewActions`.
6. **Docs**: `docs/tricks.md` (API table row, raw table, title section with example, limits, home-daemon rule) and `assets/corgi-tricks-skill.md`.
7. **Tests**: per module as listed above, including the width sweep (SC-002/003) and the byte-identical no-item row (SC-005).

## Complexity Tracking

No violations to justify.
