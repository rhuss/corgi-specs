# Tasks: Pane Click Selection

**Input**: Design documents from `specs/002-pane-click-selection/` (plan.md, spec.md, research.md, data-model.md, contracts/viewer-pick.md, quickstart.md)

**Tests**: Included. The spec's success criteria (SC-001..SC-007) and SC-006's test update require automated coverage. Native code has no `zig build test` step, so native behaviour is tested through integration suites (`bun build.ts --test && bun integration.ts selection links`).

**Conventions** (AGENTS.md): closed sets are string unions parsed once in `src/protocol.ts`; time comes from `src/clock.ts` (`milliTimestamp`, `advance` in tests); Zig follows Ghostty style; keep comments terse; run `bun format.ts` and `bun typecheck.ts`.

## Phase 1: Setup

- [X] T001 Confirm the build and baseline tests pass on the branch before changes: `bun build.ts`, `bun typecheck.ts`, `bun test src`, `bun build.ts --test && bun integration.ts selection links` (record any pre-existing failures in the PR notes, do not fix unrelated ones)

## Phase 2: Foundational (blocking)

**Purpose**: The `viewer.pick` round trip and the controller's click series, used by every story.

- [X] T002 Add `Terminal.pick(unit, x, y, to_x, to_y, offset)` skeleton in `native/zig/pane/terminal.zig`: build the anchor pin with `screen.pages.pin(.{ .screen = .{ .x = x, .y = offset + y } })` (clamp x/y like `select`), return a result struct `{ match: ?{x,y,end_x,end_y}, shown: []const u8, copy: []const u8, link: bool }`; convert a `vt.Selection` to viewer coordinates with `pointFromPin(.screen, sel.topLeft(screen))` / `bottomRight` minus `offset`, clamped to `[0, rows-1]`; compute `copy` with `screen.selectionString(a, .{ .sel = sel, .trim = true })` over the full selection and `shown` over the selection clamped to the view with `\n` removed. Never call `screen.select` and never touch the viewport. Empty or whitespace-only text → `match = null`, `shown = ""`, `copy = ""`.
- [X] T003 Add `pick` to the op enum and request fields `unit: []const u8 = "word"`, `x`, `y`, `to_x: ?u16`, `to_y: ?u16` in `native/app_bridge.zig` (reuse the existing `offset: ?usize` field; `pick` requires it), dispatching `.pick => return result(alloc, try t.pick(...), out, cap)`; unknown `unit` returns an error
- [X] T004 [P] Add `pick()` to `src/pane/terminal.ts` calling `this.native({ op: "pick", unit, x, y, to_x, to_y, offset })` and returning the reply shape typed once as `Pick = Omit<protocol.Reply<"viewer.pick">, "ok">` (define it in `src/protocol.ts`; mirror and controller import the same type)
- [X] T005 Add the `viewer.pick` runtime op to `src/protocol.ts`: op list, request schema `{ pane: "u32", offset: "u64", unit: "word|line", x: "u16", y: "u16", to_x: ["?u16", null], to_y: ["?u16", null] }` (pipe union and `?` nullable syntax as used by `pane.read`), exporting `PickUnit = "word" | "line"`, and the reply type `Ok & { match: {x,y,end_x,end_y} | null; shown: string; copy: string; link: boolean }`, per `contracts/viewer-pick.md`
- [X] T006 [P] Add a `viewer.pick` sample to `src/fixtures/protocol-requests.json` and decode/reject cases (bad unit, missing pane, bigint offset) to `src/protocol.test.ts`; add `@ts-expect-error` type checks to `src/rpc.test.ts` like the `viewer.search` ones
- [X] T007 Add the daemon handler in `src/viewer_protocol.ts` (resolve `s.runtime.pane(q.pane)`, throw `NoPane` if missing, reply with `await p.displayed().pick(...)`) and dispatch it in `src/server.ts` next to `viewer.search`
- [X] T008 Add to `src/mirror.ts` Terminal: `pick(unit, x, y, to?)` that calls `viewer.pick` with `offset: this.offset ?? this.bottom` and returns `Pick | null` (any error → null); `pin(range, shown)` that selects the range and stores `pinned = shown`; a `pinnedMatches()` check comparing `selectedText()` to `pinned` after normalizing both sides the same way: remove `\n` and the whitespace adjacent to each row join (the mirror trims trailing spaces per row, the daemon unwraps soft wraps; T002's `shown` must apply the same normalization); `clearSelection()` resets `pinned`; in `receive()`, after re-applying the selection, clear it when `pinned` is set and `pinnedMatches()` is false
- [X] T009 Add `ClickSeries` state to `src/controller.ts` per data-model.md ("a primary press extends the series when pane, x, y and top match, `now - at <= 300`, and neither Ctrl nor Alt is held"; count capped at 3). Update it at the very start of the pane press path, before the hyperlink loop near `controller.ts:5458` returns, so link and non-link presses both count. Reset it on: pane switch, scroll (`top` change), resize (detected as a change of the pane's `p.rect` cols/rows between presses), and any drag that moves to another cell (button 32 with a different cell than the series cell) as Ghostty does. Do not count presses while `this.copy_mode` is on. Expose the 300 ms window as one constant shared with link deferral
- [X] T010 [P] Unit tests in `src/controller.test.ts` for the series rules with `clock.advance`: same cell within 300 ms → 2 then 3 then 3; 301 ms gap → 1; different cell → 1; Ctrl press → 1; scroll between presses → 1; press, drag to another cell, release, press again on the first cell → 1; copy mode on → no gesture starts

**Checkpoint**: `bun test src` and `bun typecheck.ts` pass; `viewer.pick` returns a structurally valid reply.

## Phase 3: User Story 1 - Double-click copies a word (P1) 🎯 MVP

**Goal**: Double-click selects and copies the word under the pointer, highlight persists until the text changes or the user acts.

**Independent test**: print tokens, double-click each, compare clipboard (OSC 52 effect) with the expected token.

- [X] T011 [US1] Implement unit `word` in `Terminal.pick` (`native/zig/pane/terminal.zig`): Corgi's boundary list `[_]u21{ 0, ' ', '\t', '\'', '"', '│', '`', '|', ';', ',', '(', ')', '[', ']', '{', '}', '<', '>', '$' }` (Ghostty's default minus `:`) passed to `screen.selectWord`; then trim trailing `. : ! ?` repeatedly by moving the end pin left (crossing wrapped rows); for boundary-character runs trim leading/trailing whitespace; punctuation-only or whitespace-only → no match
- [X] T012 [US1] In `src/controller.ts` pane press path, right after the series update from T009 and before the hyperlink loop: when the series reaches count 2, `app_mouse` is false and `!this.copy_mode`, clear any `Picked` and `PendingOpen`, start a `Gesture { pane, unit: "word", anchor, to, result, pending }`, set `term.holding_selection = true`, fire `term.pick("word", px, py)` storing the promise, and return (skip the link loop and the drag-selection press). On reply, if a match, select it on the mirror for display. Change the sync sweep in `src/viewer.ts:94-97` so it does not unfreeze or clear a pane owned by the active gesture (e.g. `view.selection?.pane !== p.id && view.gesture?.pane !== p.id`)
- [X] T013 [US1] In the release path in `src/controller.ts`, before the existing drag-selection release at ~line 4930: when a `Gesture` is active, await its pending promise; on a non-null match call `mirror.pin(range, shown)`, then if `!mirror.pinnedMatches()` clear it and copy nothing, else `copyText(result.copy)` and keep `Picked`; on a null match clear without copying or toast; always reset `holding_selection` and the gesture, and return so the drag release does not run
- [X] T014 [US1] Clear `Picked` and the pinned mirror selection in `src/controller.ts` on: any primary press in a pane, `sendInput` (also when at the bottom, unlike today's drag-only path), `scroll`, resize, copy-mode entry, focus change and pane close
- [X] T015 [US1] Integration tests in `tests/selection.test.ts` (raw SGR presses `\x1b[<0;X;YM` / `m`, two presses within 300 ms), table-driven over at least 20 reference tokens (SC-001): `src/pane/terminal.ts` from `open src/pane/terminal.ts now`; `2ff6e18`; `terminal.ts:42`; `terminal.ts:42:7`; `localhost:8080`; `src/a.ts` from `edit src/a.ts.` (highlight covers only `src/a.ts`); `foo` from `foo...`; `ok` from `ok!`; `why` from `why?`; `("src/a.ts")` → `src/a.ts`; `[x/y]` → `x/y`; `a|b` → `a`; `$HOME` → `HOME`; `x;y` → `x`; `a,b` → `a`; `<tag>` → `tag`; `` `cmd` `` → `cmd`; an identifier with `_` and `-`; a token containing a wide character (`日本/ファイル.ts`); a token wrapped across two rows copied without a newline; a token ending at a hard line end does not join the next line. Plus: blank cell → no OSC 52 and no toast; `...` alone → nothing copied; `(` in `foo ("x` → nothing copied or `("` without spaces; highlight still present after unrelated output, cleared after a key, after a wheel scroll and after the selected text is overwritten; scroll back with the wheel and double-click a token in history → that token is copied (FR-008)
- [X] T016 [US1] Integration test in `tests/selection.test.ts`: a pane redrawing a spinner line every ~50 ms inside synchronized output (DEC 2026, `\x1b[?2026h` … `\x1b[?2026l`), as agents do; double-click a word on another row 10 times; all 10 copy it (SC-007)
- [X] T016a [P] [US1] Unit test in `src/controller.test.ts` with a fake transport whose `viewer.pick` reply has a `shown` that differs from the mirror's text at the range: no OSC 52 effect, no copy toast, selection cleared (FR-008a)

**Checkpoint**: US1 independently usable; quickstart steps 1, 3, 7, 8 pass by hand.

## Phase 4: User Story 2 - Triple-click copies a line (P2)

**Goal**: triple-click selects and copies the logical line.

**Independent test**: print a line wider than the pane; triple-click; clipboard holds the original line.

- [X] T017 [US2] Implement unit `line` in `Terminal.pick` (`native/zig/pane/terminal.zig`) with `screen.selectLine(.{ .pin = anchor })` (default whitespace, `semantic_prompt_boundary = true`)
- [X] T018 [US2] In `src/controller.ts`, when the series reaches count 3 (or more) during an active word gesture, switch the gesture to unit `line` and re-fire `pick("line", ...)`; copy on release as in T013
- [X] T019 [US2] Integration tests in `tests/selection.test.ts`: single unwrapped line; a line wrapped across three rows copied as one line; a wrapped prose line with a space exactly at the wrap column (match check must pass); with OSC 133 prompt marks (`\x1b]133;A\x07$ \x1b]133;B\x07ls -la`) triple-clicking `ls` copies `ls -la`; triple-clicking the `$` selects the prompt region only; fourth click behaves like the third

## Phase 5: User Story 3 - Selecting a link instead of opening it (P2)

**Goal**: plain single click opens after the window; double-click copies the link's target.

**Independent test**: single-click a link → `open_url` only after 300 ms; double-click → no `open_url`, OSC 52 with the URI.

- [X] T020 [US3] In `Terminal.pick` unit `word` without a drag end (`native/zig/pane/terminal.zig`): resolve links over the borrowed viewport (save viewport, scroll to `offset`, update render state, capture `hyperlinks.Snapshot`, restore as `captureView` in `surface.zig` does). `Link.row` is relative to that render viewport, which equals the viewer's rows only after the scroll to `offset`; when synchronized output is active (`updateRender` is a no-op) and the render viewport is not at `offset`, skip link lookup and fall back to `selectWord`. If the anchor cell is inside a link, the range is the anchor's segment plus the segments with the same `id` that are contiguous with it across soft wraps (not every segment sharing an explicit OSC 8 `id=`); `copy` is its URI and `link = true`
- [X] T021 [US3] Add an `at` (press time from `clock.milliTimestamp()`) field to `PortClick` in `src/controller.ts`. In the link release (around lines 4756-4766): for plain pane-link clicks (`drag_selects` true, not Ctrl/button 16, not sidebar/menu ports), store `PendingOpen { url, pane, due: click.at + 300 }` instead of queueing `open_url`; Ctrl+click and port/menu clicks keep the immediate path
- [X] T022 [US3] In `src/controller.ts` `expireInput`: queue `{ open_url }` for a `PendingOpen` whose `due` has passed; cancel it on a second press in the series, pointer moving to another cell before release, pane close or focus change; a press on a link that extends a series (count ≥ 2) goes to the gesture path instead of `port_click`
- [X] T023 [P] [US3] Update `tests/links.test.ts` `test_plain_terminal_link_click_and_drag` (lines ~71-134): after the plain click, assert no `open_url` yet, `viewer.advance(0.3)`, then assert `[{ open_url: url }]`; keep the Ctrl+click assertion immediate
- [X] T024 [US3] Integration tests in `tests/links.test.ts`: double-click `https://example.com/a` → no `open_url`, OSC 52 holds the URL; `https://en.wikipedia.org/wiki/Foo_(bar)` copied whole; a URL soft-wrapped across two rows inside the view copied whole; OSC 8 link with text `docs` and target `https://example.com/docs` → clipboard holds the target; press-drag-away still never opens
- [X] T025 [P] [US3] Unit tests in `src/controller.test.ts` for deferral: open fires at `due`, not before; second press cancels; focus change cancels

## Phase 6: User Story 4 - Mouse-aware apps keep their clicks (P2)

**Goal**: unmodified clicks go to mouse-reporting apps; Shift+double/triple-click selects.

**Independent test**: with mouse reporting on, double-click → app receives events, no copy; Shift+double-click → copy, app receives nothing.

- [X] T026 [US4] In `src/controller.ts`, gate the gesture path (T012) on `app_mouse` being false (Shift sets bit 4, which already makes `app_mouse` false) and count Shift presses toward the series (mask bit 4 when comparing modifiers); route gesture drags and releases away from `pane_press`/`sendMouse` so the app receives none of them. Covered by T027
- [X] T027 [US4] Integration tests in `tests/selection.test.ts` next to the existing shift-drag test: mouse-aware app receives both presses of a plain double-click and nothing is copied; Shift+double-click copies the word; Shift+triple-click copies the line

## Phase 7: User Story 5 - Extending by dragging (P3)

**Goal**: drag after double/triple-click extends by words/lines.

**Independent test**: double-click `beta`, drag to mid `gamma`, release → `beta gamma`.

- [X] T028 [US5] In `Terminal.pick` with a drag end (`native/zig/pane/terminal.zig`), following Ghostty's `SelectionGesture.zig:848-878`: unit `word` calls `selectWordBetween(anchor, to, boundaries)` and `selectWordBetween(to, anchor, boundaries)`; if `to` is before the anchor the range runs from the second result's start to the first result's end, otherwise from the first's start to the second's end; then apply the trailing trim. Unit `line` unions `selectLine` at anchor and at `to` (ordered), using `selectLine(.{ .pin, .whitespace = null })` as fallback when a line is blank. A drag after a link double-click extends by words from the link's range (anchor = link start or end, whichever is away from `to`)
- [X] T029 [US5] In `src/controller.ts` drag path (button 32 while a `Gesture` is held): when the cell changes, update `to`, fire `pick(unit, anchor, to)` (latest reply wins; drop stale replies), and show the returned range on the mirror; release copies as in T013
- [X] T030 [US5] Integration tests in `tests/selection.test.ts`: `alpha beta gamma delta`, double-click `beta`, drag to mid `gamma` → `beta gamma`; drag backwards past `beta` → covers from the dragged-to word to the end of `beta`; triple-click and drag down two rows → three lines

## Phase 8: Polish & Cross-Cutting

- [X] T031 Do not bump the viewer or runtime protocol version: every viewer op carries `viewer_protocol` (`protocol.ts:136`), so a bump would make older daemons refuse the viewer outright, while `viewer.pick` is additive and an older daemon's error already means "no selection" (spec edge case). Write that reasoning into the commit's compatibility paragraph
- [X] T032 [P] Verify an old-daemon/error reply leaves nothing selected or copied (unit test in `src/controller.test.ts` with a transport that rejects `viewer.pick`)
- [X] T033 Run `bun format.ts`, `bun typecheck.ts`, `bun test src`, `bun build.ts --test && bun integration.ts` (rerun flaky suites with `--jobs 1`) and fix failures
- [X] T034 Walk through `specs/002-pane-click-selection/quickstart.md` steps 1-8 by hand with `./go.ts --temp` (or the UI driver `bun tools/ui_driver.ts`) and record results

## Dependencies

- Phase 1 → Phase 2 → stories.
- US1 (Phase 3) is the MVP and depends only on Phase 2.
- US2 depends on US1's gesture path (T012, T013).
- US3 depends on Phase 2; T022's series hand-off needs T012.
- US4 depends on US1 (T012).
- US5 depends on US1 and US2.
- Polish runs last.

## Parallel Opportunities

- T004 and T006 alongside T002/T003/T005 (different files).
- T010 once T009 lands.
- T023 and T025 alongside T020-T022.
- T032 alongside T031.

## Implementation Strategy

MVP is Phases 1-3 (double-click words). Then US3 (links, because it changes existing link behaviour), US2, US4, US5, and polish. Each phase ends with `bun test src` and the relevant integration suite green.

## Manual validation outside the pipeline

- SC-002 (compare with Ghostty) and SC-008 (5 working days as a daily-driver fork, zero lost clicks and unwanted opens) are validated by the user after the pipeline, per quickstart.md.
