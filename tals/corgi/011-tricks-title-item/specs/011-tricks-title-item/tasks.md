# Tasks: Trick title-row items

**Input**: Design documents from `/specs/011-tricks-title-item/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/title-item.md, quickstart.md

**Tests**: Required by FR-026 and SC-001 to SC-005. Unit tests live beside the code (`foo.test.ts`) and run with `bun test`. Host logic is unit-tested in a new `src/trick_host.test.ts` through small exported helpers (`Host.receive` is private); end-to-end behavior goes in the existing integration suite `tests/tricks.test.ts`.

**Style**: Follow `AGENTS.md` (namespace imports, string unions, palette tokens only, Prettier via `bun format.ts`, terse comments). No protocol, viewer-protocol, checkpoint or handoff version bump; no state revision.

## Phase 1: Setup

- [x] T001 Confirm the baseline on branch `011-tricks-title-item`: run `bun test src` and `bun typecheck.ts` from the worktree root and record pre-existing failures under "Notes" at the end of specs/011-tricks-title-item/tasks.md
- [x] T002 Before touching `drawTitle`, add golden tests to src/sidebar.test.ts that record the current `drawTitle` output (via the sidebar draw path) and `drawTitleRow(w, false)` / `drawTitleRow(w, true)` output for every sidebar width up to 60 × corgi badge `none`/`emoji`/image × workspace scope on/off, plain and framed, as literal expected strings (generate them once from the unchanged code). These must keep passing with `title_items = []` (SC-005)

## Phase 2: Foundational (blocks all stories)

- [x] T003 Add the `Title` view to src/tricks.ts: `export interface Title { kind: "title"; spans: Span[]; color?: Color; action?: string; slot?: string }`, add it to `View`, and export `titleWidth(spans: Span[], cells: (text: string) => number): number` (icon spans count 2, others `cells(span.text)`)
- [x] T004 Parse `"title"` in `tricks.view(value, local = false, measure?: (text: string) => number)` in src/tricks.ts: first throw `InvalidTitle` when any of `content`, `lines`, `children`, `anchor` is present; then `fields(source, ["kind", "spans", "color", "action", "slot"])` (other unknown keys keep `UnknownField`); spans via `spans()` (keeps `InvalidSpans`/`ControlCharacter`/`InvalidBrand`); `color` via `color()`; `action` via `key()` when local else `reference()`; `slot` like button slots ("≤ 120 (raw) / 160 (wire)"); throw `InvalidTitle` when `spans.length === 0 || spans.every(s => !s.icon && s.text === "")`; when `measure` is given, throw `InvalidTitle` for `titleWidth(spans, measure) === 0` and `TitleTooWide` for `> 4`. Add the optional `measure` parameter to `command()` and pass it to `view()` for `ui.set`
- [x] T005 Add `viewActions(view: View): string[]` and `mapViewActions(view: View, map, slot?): View` to src/tricks.ts covering `content` for `decorate`/`overlay` (delegate to `actions`/`mapActions`) and top-level `action`/`slot` for `title` (slot defaults to the action before mapping, as `mapActions` does for buttons). Switch all existing call sites to them with unchanged behavior for decorate/overlay: `TrickHost.views()` and `TrickHost.press()` in src/trick_host.ts, `Runner.save()` in src/trick_runner.ts, and the `trick-press` owner lookup in src/controller.ts
- [x] T006 Tests in src/tricks.test.ts for T003–T005: valid title parse (spans, color, action, slot); `InvalidTitle` for empty spans, empty-text spans and a `content` field; `UnknownField` for an unrelated key; `TitleTooWide` for 5 cells and for icon + 3 chars with a measure; 4 cells accepted; no width check without `measure`; `views()` keeps a title next to an unparsable entry; `viewActions`/`mapViewActions` for all three kinds

**Checkpoint**: contract parses; `bun typecheck.ts` passes; nothing draws yet.

## Phase 3: User Story 1 - A trick shows a status glyph in the title row (P1) 🎯 MVP

**Goal**: A title item set by a raw or code trick appears left of `[ + ]` in every viewer of the home daemon, updates and disappears with the trick.

**Independent Test**: Unit: host helpers order and validate titles; a sidebar with one item draws it left of `[ + ]` with gaps; with no items the goldens from T002 still pass.

- [x] T007 [US1] In src/trick_host.ts extract the `ui.set` checks from `Host.receive` into exported `setView(views: Map<string, tricks.View>, key: string, view: tricks.View): boolean` (returns false for an identical view; throws `TooManyViews`, `ViewsTooLarge`, and new `TitleExists` when `view.kind === "title"` and another key holds a title view; the same key replaces). `receive` calls it and invalidates on `true`. Parse `ui.set` commands with `tricks.command(value, text.displayWidth)` (import `* as text from "./text"`) so the daemon's width check is authoritative
- [x] T008 [US1] In src/trick_host.ts extract the drawing list into exported `ordered(running: { instance: string; manifest: { id: string }; views: Map<string, tricks.View> }[]): tricks.View[]`: map actions with `tricks.mapViewActions(view, a => \`${r.instance}.${a}\`, s => \`${r.instance}.${s}\`)`; emit non-title views in the current order, then title views sorted by `manifest.id` with a code-unit compare (`a < b ? -1 : a > b ? 1 : 0`). `views()` calls `ordered(this.running)`
- [x] T009 [US1] Tests in new src/trick_host.test.ts: `setView` identical skip, `TitleExists` for a second key, success for the same key, `TooManyViews` when a title is the 257th view, `ViewsTooLarge`; `ordered` emits titles last, sorted by trick ID independent of input order, with namespaced `action`/`slot`; a removed title is absent
- [x] T010 [P] [US1] Add exported pure `titleItems(start: number, end: number, title: number, min: number, widths: number[]): { placed: { x: number; w: number; index: number }[]; titleRoom: number }` in src/sidebar.ts: `start` is where the title (or scope end) begins its room, `end` is `[ + ]`'s x, `title` the full title width, `min` the minimum title width; lay items out right to left so each takes `w + 1` cells (gap on the `[ + ]` side), keep one blank cell after the title; the title may shrink from `title` down to `min`; drop items from the end of the order until the rest fit. Also export `minTitle(text: string): number`: the width of the title clipped to at most 4 cells without splitting a wide character, plus the ellipsis, or the whole title when it is 5 cells or less
- [x] T011 [US1] In src/sidebar.ts add `title_items: tricks.Title[] = []` and `title_inert = false` to the sidebar `View`, and `private titleLayout()` that derives `start`, `end`, `title`, `min` and `widths` (via `trickUi.width(spans)`) from badge, scope and `title_items` for the plain and framed paths (with scope shown, `title` = `min` = 0 relative to the scope end so neither title nor scope shrinks). In `drawTitle()`: when `placed` is empty run the existing writes unchanged; otherwise shorten the title to `titleRoom` and draw each placed item with `trickUi.write` in the item color (default `"muted"`, span colors win) on the existing `panel` background, passing `{ icons: v.trick_icons, x: itemX + (framed ? lists_x : 0), y: 0, covered: 0 }` when `v.trick_icons` is set so brand icons render as images. Leave `[ + ]`, `<` and the scope writes byte-for-byte unchanged
- [x] T012 [US1] Add `title_tricks: TrickView[]` (default `[]`) to the render `Ui` in src/render.ts; before the sidebar draws, set `side.title_items` from it (filter `kind === "title"`) and `side.title_inert = none !== null` (the dimmed-sidebar case), so both `side.draw()` and `drawTitleRow()` see them
- [x] T013 [US1] In src/controller.ts pass `title_tricks` into `render.ui({...})`: `this.machines[0]?.presence().online ? this.machines[0].runtime.tricks.filter(v => v.kind === "title") : []` (do not mutate `runtime.tricks`)
- [x] T014 [P] [US1] Tests in src/sidebar.test.ts: `titleItems` and `minTitle` unit cases; one item `♫` at width 30 sits left of `[ + ]` with one blank cell on each side and its color; an icon item places one icon in `trick_icons`; framed layout places the item relative to `lists()` columns; T002 goldens pass with `title_items = []`
- [x] T015 [P] [US1] Test in src/render.test.ts that a frame with `title_tricks` containing one title view draws its text in the sidebar's first row, and that an overlay-only `tricks` list leaves the title row unchanged
- [x] T016 [US1] Test in src/controller.test.ts modeled on "a remote sidebar trick switches to its owner and sends daemon-local viewer and agent IDs" (`s.adopt(other)`, `other.runtime.tricks`): `title_tricks` comes from the first machine while the second is shown, ignores titles on the second machine, and is empty while the first machine is offline

**Checkpoint**: status items show, update and disappear; MVP done.

## Phase 4: User Story 2 - Pressing the item runs the trick's action (P1)

**Goal**: Clicks and keyboard activation deliver `ui.press` to the owning trick without switching machines.

**Independent Test**: A pressable title produces the first hit; `trick-press` on its action calls `tricks.press` on the home machine and keeps the shown machine.

- [x] T017 [US2] In src/sidebar.ts `drawTitle()`: collect a `trickUi.Hit` for each placed item with an `action` (`action`, `slot ?? action`, rect at the item cells in absolute sidebar coordinates including the framed `lists_x` offset, `covered: 0`) and add them once with `controls.hits.unshift(...titleHits)` in placed order, so title items lead the focus cycle in FR-009 order; draw the item in reverse video (`\x1b[7m` … `\x1b[27m`) when `trick_controls.focus === slot`. Push no title hits when `title_inert` is set, and never from `drawTitleRow()`
- [x] T018 [US2] In src/sidebar.ts `hit()`: on row 0 (plain and framed) return `hit("none")` for x in `[item.x, item.x + item.w]` (the item and its gap) of any placed item, using `titleLayout()`, before the `workspace_new`/`toggle` checks; scope, `[ + ]` and `<` checks stay unchanged
- [x] T019 [US2] In src/controller.ts `trick-press`: first look the action up in `this.machines[0]`'s title views via `tricks.viewActions`; if found and `home.viewer_id` is set, `await call(home.connection, "tricks.press", { action, viewer: home.viewer_id })` without `onMachine()`; otherwise keep the existing lookup and machine switch
- [x] T020 [US2] Code tricks in src/trick_runner.ts: extend `Drawing` to `OverlayDrawing | TitleDrawing` with `TitleDrawing = { kind: "title"; text?: string; spans?: tricks.Span[]; color?: tricks.Color; press?: () => unknown }`. In `draw()`, branch on `view.kind === "title"` before the existing `content`/`text` handling: `AmbiguousDrawing` when both `text` and `spans`, `InvalidTitle` when neither or when `text` contains `\n`; build spans from `text` with the existing markup parser or from `spans`; apply `color`; set `action: "0"` when `press` is given; validate with `tricks.view(view, true, Bun.stringWidth)`; throw `TitleExists` synchronously when another key in `this.patches` has `kind === "title"`; then `save(key, view, press ? [press] : [])`. Store `kind` in the patch record (`{ kind, agent?, json, actions }`)
- [x] T021 [P] [US2] Tests in src/trick_runner.test.ts: `corgi.draw("t", {kind:"title", text:"●", press})` sends one `ui.set` with an action; a `ui.press` for it runs the callback in the queue; redrawing with a new closure keeps the action and uses the latest closure; `TitleTooWide`, `TitleExists`, `AmbiguousDrawing`, `InvalidTitle` (neither, newline) thrown synchronously; `corgi.clear` removes it and a later press is ignored
- [x] T022 [P] [US2] Tests in src/sidebar.test.ts: a pressable item yields exactly one hit covering its cells, placed before an existing hit; two pressable items keep FR-009 order at the front; a focused item renders reverse video; a non-pressable item yields no hit and `hit()` returns `none` on its cells and on its gap cell; with `title_inert` the item is drawn and no hit exists; `drawTitleRow()` yields no hits; width 0 and `drawer = "agents"` draw no items and produce no hits
- [x] T023 [US2] Test in src/render.test.ts that with a pane decoration button and a pressable title item, the title hit is `hits[0]`
- [x] T024 [US2] Test in src/controller.test.ts (same template as T016) that pressing a home title action while the second machine is shown sends `tricks.press` to the home connection with the home viewer ID and leaves the shown machine unchanged
- [x] T025 [US2] Integration test in tests/tricks.test.ts: a raw JSONL trick sets a pressable title item and logs each `ui.press`; assert the item appears left of `[ + ]` within 1 s (SC-001), click it, and assert exactly one logged press with the drawn action and the viewer ID (SC-004). Run with `bun build.ts --test && bun integration.ts tricks` (rerun with `--jobs 1` if flaky)

## Phase 5: User Story 3 - The title row stays usable when space is tight (P2)

**Goal**: Title shortens first, items drop whole, Corgi controls never move.

**Independent Test**: Width sweep over `drawTitle()`, `drawTitleRow()` and `hit()`.

- [x] T026 [US3] Tests in src/sidebar.test.ts, sweeping every sidebar width up to 60 with 0, 1 and 2 items (widths 1 and 2), scope on/off, badge none/emoji/image, plain and framed, and `drawTitleRow()` with `create` false and true: assert `[ + ]`, `<` and the scope rect and their `hit()` results equal the no-item run; every item is complete or absent; items never overlap each other or the title; the title is shortened only down to its minimum ("work…" in English) and items drop last-first after that; with scope shown the title and scope text never shrink; `minTitle` never splits a wide character (test with a title of 2-cell glyphs). Done when the sweep passes; fix any layout defect it finds in `titleItems()`/`titleLayout()`/`drawTitle()`/`hit()` in src/sidebar.ts

## Phase 6: User Story 4 - Same model as overlays, documented (P2)

**Goal**: Authors can use the feature from the docs alone.

**Independent Test**: The docs example matches the implemented API (names, fields, errors, limits).

- [x] T027 [P] [US4] Document title items in docs/tricks.md: add `corgi.draw(key, { kind: "title", … })` to the API table; a "Title items" section after overlays with a short code example (a pressable dot toggled by `press`), the 1–4 cell limit (icons count 2), one per trick, placement left of `[ + ]`, order by trick ID, title shortening and whole-item drop order, scope selector placement, reverse-video focus and position first in the `prefix U` cycle, no input under menus or dialogs, the home-daemon rule (no machine switch on press, cleared while disconnected), and the error names; extend the Raw JSONL section with `kind: "title"` fields (`spans`, `color`, `action`, `slot`) and a one-line `ui.set` example; note in the closing compatibility paragraph that older viewers omit title items and versions are unchanged
- [x] T028 [P] [US4] Mention title items in assets/corgi-tricks-skill.md next to overlays with a two-line code example and the 4-cell limit

## Phase 7: Polish

- [x] T029 Run `bun format.ts` and `bun typecheck.ts`; fix all issues
- [x] T030 Run `bun test src`; fix regressions introduced by this feature (compare with T001 notes)
- [x] T031 Grep the diff for voice-specific names (`voice`, `mic`, `control.sock`, `corgi-voice`) in src/, tests/ and docs/ and remove any (examples use neutral glyphs only)

## Dependencies & Execution Order

- T001–T002 first (goldens must come from unchanged code).
- Phase 2 (T003–T006) blocks everything; typecheck is green at its checkpoint.
- US1 (T007–T016) before US2 (T017–T025): US2 reuses the layout and wiring.
- US3 (T026) after US2 (hits exist); can overlap US4.
- US4 (T027–T028) after US2 (API final); T027 and T028 are parallel.
- Polish last.

## Parallel Examples

- US1: T010 (sidebar layout) alongside T007–T009 (host).
- US1 tests: T014 and T015 together once T011–T013 land.
- US2: T020–T021 (runner) alongside T017–T018 (sidebar); T021 and T022 in parallel.
- US4: T027 and T028 in parallel.

## Implementation Strategy

MVP is US1: status items visible and correct. Then US2 (press), US3 (hardening sweep), US4 (docs), Polish. Each phase ends with its tests green.

## Notes

- Plan review finding #22 (a bundled `examples/tricks/title-demo/` seeded into the tricks sandbox) is deliberately skipped to keep the upstream PR small; quickstart.md keeps the manual trick.
- T001 baseline: the worktree had no native layer, so `bun test src` first failed to load `libcorgi_term`; after `bun build.ts` it passed 3868, failed 0 (6 skipped). `bun typecheck.ts` passed. No pre-existing failures.
- T002 goldens: full escape strings for every width would be ~200 KB, so the test keeps literal screen text at three widths and SHA-256 digests (first 16 hex) of the exact bytes for widths 20 to 60 per badge, scope and layout (framed draw, plain draw, `drawTitleRow` with `create` false and true).
- Checkpoint 2 fixes beyond the task text: `Machine.tricks_current` (src/machine.ts) turns false when the connection's status leaves `online` (src/machine_connection.ts) and true when a `viewer.sync` reply brings drawings (src/viewer.ts); `titleTricks()` returns `[]` until then, so a quiet reconnect never shows the old list (FR-022). The controller's own `sidebarView()` also gets `title_items`, and `corgi.draw` rejects a non-string title `text` with `InvalidString`. Runner and daemon width disagreement (Bun vs Ghostty widths) is left as designed in research R2.
- T023 uses a pane decoration button (pushed before the sidebar draws), so the test fails if title hits are appended instead of put first.
- T024: with two machines the workspace scope selector shows, and at the default sidebar width (28) only two blank cells remain between it and `[ + ]`, so per FR-011 no item fits; the test widens the sidebar to 40. Worth a product look: title items are invisible by default for multi-machine users.
- T025: `bun build.ts --test && bun integration.ts tricks --jobs 1`: the new title-item case passes. `test_filtered_firehose_rpc_errors_store_and_crash_cleanup` fails on an unmodified build of 2f0c206d too (3/3), and `test_typescript_entries_transcripts_opt_in_and_handler_failure_cleanup` is flaky on both (baseline failed it 4/4 when run alone), so neither is a regression.
- Full unit runs under machine load (load average 8 to 10) sometimes time out two to four `src/review/panel.test.ts` cases at 5 s; they pass when that file runs alone, and nothing under src/review changed.
