# Research: Pane Click Selection

## R1. Where word, line and link ranges are computed

- **Decision**: The daemon computes them on the pane's real Ghostty terminal through a new runtime request, `viewer.pick`, modelled on `viewer.search` (`src/protocol.ts:496`, `src/viewer_protocol.ts:167-171`, `native/zig/pane/terminal.zig:202-224`).
- **Rationale**: The viewer's mirror (`src/mirror.ts`, `native/viewer_bridge.zig:25-52`) is rebuilt every frame from flat rows with autowrap off and holds no scrollback, wrap flags or prompt marks. The daemon terminal has all three. The user chose this in review-spec.
- **Alternatives**: Ship per-row wrap/prompt flags in every surface and select in the mirror (rejected by the user: larger frames, still cut at the viewport edge). Select in TypeScript (rejected in the brainstorm).

## R2. Ghostty APIs (v1.4.0, pinned in `native/build.zig.zon`)

- `Screen.selectWord(pin, boundary_codepoints) ?Selection` (Screen.zig:3457): follows soft wraps, null on an unwritten cell.
- `Screen.selectWordBetween(start, end, boundary_codepoints) ?Selection` (:3426): word-granular drag extension.
- `Screen.selectLine(.{ .pin, .whitespace, .semantic_prompt_boundary = true }) ?Selection` (:3197): follows soft wraps, trims whitespace, stops at prompt marks.
- `Screen.selectionString(alloc, .{ .sel, .trim = true })`: unwraps soft-wrapped rows.
- `default_word_boundaries` lives in `selection_codepoints.zig` and is not exported from `lib_vt`, so Corgi keeps its own copy (with `:` removed) next to the call, in `terminal.zig`.
- **Rejected**: `vt.SelectionGesture` (new in 1.4.0) counts clicks with timestamps inside one terminal. Click counting in Corgi happens in the viewer process, and the daemon is shared by several viewers, so gesture state stays in the controller.

## R3. Coordinates and the borrowed viewport

- A viewer row `py` is daemon screen row `top + py`, where `top = mirror.offset ?? mirror.bottom` (`surface.zig:148-177`, `captureView`). The request carries `top` as `offset`, like sync interests do.
- The daemon builds the input pin with `screen.pages.pin(.{ .screen = .{ .x, .y = top + py } })` and converts the resulting selection back with `pointFromPin(.screen, sel.topLeft/bottomRight)`, subtracting `top`. Rows above or below the viewport are clamped to `[0, rows-1]` for the highlight; the copied text always covers the whole range.
- The daemon must not disturb its own viewport or selection: like `search()`, `pick()` works on pins and never calls `screen.select`; `selectionString` takes the selection as an argument.

## R4. Links under the click

- `hyperlinks.zig` `Snapshot.capture` / `detectPlain` already find OSC 8 links and plain http(s) URLs (balanced brackets, trailing punctuation), joining soft-wrapped rows, but only over the current render viewport.
- **Decision**: `pick()` with unit `word` first resolves links for the borrowed viewport (scroll to `top`, update render state, capture links, restore, as `captureView` does). If the clicked cell is in a link, the range is the union of that link's segments (same `id`) and `copy` is its URI. Otherwise it falls back to `selectWord`.
- **Known limit**: a URL that wraps across the top or bottom edge of the view is only detected within the view. Accepted for this version; recorded in quickstart as a manual check.

## R5. Match check against stale coordinates (FR-008a)

- The reply carries `shown`: the text of the visible (clamped) part of the range, from the daemon's `selectionString` over that clamped selection with newlines removed.
- The viewer selects the same clamped range on the mirror, reads it back with `selectedText()`, removes newlines (the mirror has no wrap flags, so it inserts line breaks where the daemon unwraps), and compares. A mismatch clears the selection and copies nothing.
- The same comparison runs after each received frame while the highlight persists (FR-014).

## R6. Trailing punctuation and empty results

- Trim runs in Zig on the selection's end pin: while the last cell's codepoint is one of `. : ! ?` and the selection is longer than one cell, move the end back one cell (`Pin.left`, crossing wrapped rows with the row iterator). If only punctuation remains, return no match.
- Boundary-character runs and line selections are trimmed of whitespace; a whitespace-only result returns no match.
- `selectedText()` falls back to the whole screen when nothing is selected (`terminal.zig:192-196`); `pick()` never uses that path, and the viewer copies only `copy` from a non-null match.

## R7. Click series, link deferral and time

- Click counting lives in the controller: `{ pane, x, y, top, count, at, mods }`. A press counts toward the series if it is on the same pane and cell, the pane's `top` is unchanged, it comes within 300 ms of the previous press, and it has no Ctrl or Alt. Resize and pane switch reset it.
- Link deferral: on a plain pane-link release (`controller.ts:4756-4766`) the controller stores `pending_open = { url, pane, due: press_at + 300 }` instead of queueing `open_url`. `expireInput` (`controller.ts:5595+`), which runs every loop iteration (16 ms while active, `viewer.ts:367`), queues the open once `due` passes. A second press in the window, a pane close or a focus change clears it. Sidebar and menu port clicks keep the immediate path.
- Time comes from `clock.milliTimestamp()` (`src/clock.ts`), so unit tests use `clock.advance`, the stdio harness its `advance` op, and integration tests `viewer.advance`.

## R8. Highlight lifetime in the mirror

- During the gesture (second press to release), the mirror sets `holding_selection` like a drag does, so the frame stays still while the daemon answers and while the user drags.
- After release, the controller keeps `picked = { pane, range, shown }` and the mirror keeps its selection without `holding_selection`, so frames keep flowing. `mirror.receive` already re-applies `selection` each frame (`mirror.ts:175-176`); it then runs the R5 check and clears on mismatch.
- Clearing on click, keypress (including at the bottom, which `sendInput` does not clear today), wheel scroll, resize and copy-mode entry goes through `mirror.clearSelection()` plus `picked = null`. `viewer.ts:94-97` only clears panes with `holding_selection`, so the persistent highlight is not swept by it.

## R9. Protocol compatibility

- `viewer.pick` is a new runtime op with a defaulted request shape. A daemon that predates it rejects the op; the viewer treats any error as "no match" (spec edge case). **Decision**: no version bump. Every viewer op carries `viewer_protocol` (`protocol.ts:136`), so a bump would make older daemons refuse the viewer outright; the additive op failing on an old daemon already degrades to "no selection". The commit's compatibility paragraph says so.
- Every op needs a sample in `src/fixtures/protocol-requests.json` (`protocol.test.ts:6-11`).

## R10. Tests

- No `zig build test` step exists, so native behaviour is tested through integration suites against `dist/corgi-test`: extend `tests/selection.test.ts` (double-click word, `path:line`, URL, wrapped token, trailing period, triple-click, prompt line, Shift with a mouse-aware app, drag extension, persistence and clearing) and update `tests/links.test.ts:71-134` to advance past 300 ms.
- Controller logic (series counting, reset rules, deferral, cancel) gets unit tests in `src/controller.test.ts` with a fake transport and `clock.advance`.
- Protocol: fixture sample, decode tests in `protocol.test.ts`, type checks in `rpc.test.ts`.
