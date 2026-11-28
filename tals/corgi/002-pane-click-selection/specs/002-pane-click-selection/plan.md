# Implementation Plan: Pane Click Selection

**Branch**: `002-pane-click-selection` | **Date**: 2026-10-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/002-pane-click-selection/spec.md`

## Summary

Double-click selects and copies a word (or a whole link), triple-click a line, in terminal panes. The viewer's controller counts clicks and defers plain link opens by 300 ms; the daemon resolves the range on the pane's real Ghostty terminal through a new `viewer.pick` request backed by Ghostty 1.4's `selectWord` / `selectWordBetween` / `selectLine` and Corgi's link detection; the viewer checks the answer against what it shows, copies it, and keeps the highlight until the text under it changes or the user acts.

## Technical Context

**Language/Version**: TypeScript on Bun (viewer, daemon); Zig 0.17.0 (native layer)

**Primary Dependencies**: Ghostty 1.4.0 terminal library (`vt`), pinned in `native/build.zig.zon`

**Storage**: N/A (in-memory viewer state only; no checkpoint or handoff fields)

**Testing**: `bun test src` (unit), `bun integration.ts` against `dist/corgi-test` (integration), `bun typecheck.ts`

**Target Platform**: macOS and Linux terminals hosting the Corgi viewer

**Project Type**: Terminal multiplexer (daemon + viewer + native FFI library)

**Performance Goals**: One local round trip per gesture and per drag cell change; no perceptible delay (same class as `viewer.search`)

**Constraints**: Daemon viewport and selection must be left untouched; viewer frames keep flowing while a highlight persists; native boundary stays JSON over FFI with no viewer policy in Zig beyond the selection rules themselves

**Scale/Scope**: One new runtime op, one native op, controller gesture state, mirror highlight check

## Constitution Check

The constitution (`.specify/memory/constitution.md`) is an unfilled template, so there are no gates to check. Project rules from `AGENTS.md` apply instead and are honoured: wire values normalized once in `protocol.ts`; closed sets (`unit`) as string unions; time via `clock.ts`; Zig written Ghostty-style with a small JSON boundary; tests beside the code; one logical commit with a compatibility paragraph.

## Project Structure

### Documentation (this feature)

```text
specs/002-pane-click-selection/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/viewer-pick.md
└── tasks.md            # /speckit-tasks
```

### Source Code (repository root)

```text
native/
├── app_bridge.zig              # + op "pick" and its request fields
└── zig/pane/terminal.zig       # + Terminal.pick(): word/line/link range, trim, shown/copy text

src/
├── protocol.ts                 # + "viewer.pick" op, request schema, reply type, PickUnit union
├── fixtures/protocol-requests.json  # + viewer.pick sample
├── viewer_protocol.ts          # + handler (like viewer.search)
├── server.ts                   # + dispatch
├── pane/terminal.ts            # + pick() native call
├── mirror.ts                   # + pick() RPC, pinned text check in receive()
├── controller.ts               # + ClickSeries, Gesture, Picked, PendingOpen; press/drag/release; expireInput; clearing
├── controller.test.ts          # + unit tests
├── protocol.test.ts, rpc.test.ts  # + decode/type tests

tests/
├── selection.test.ts           # + integration scenarios
└── links.test.ts               # plain click opens after 300 ms
```

**Structure Decision**: Existing single-project layout; no new modules. Gesture state stays in `controller.ts` beside the drag selection it extends.

## Design

1. **Native `pick`** (`terminal.zig`): build the anchor pin from `offset + y`; for `line` call `selectLine`; for `word` resolve links over the borrowed viewport (save viewport, scroll to `offset`, update render, capture links, restore) and use the link's segments if the anchor is inside one, else `selectWord` / `selectWordBetween` with Corgi's boundary list; trim trailing `. : ! ?`; reject empty, whitespace-only and punctuation-only results; compute `copy` (full `selectionString`, or URI), `shown` (selectionString of the part clamped to the view, newlines removed) and the clamped viewer-relative `match`.
2. **Protocol** (`protocol.ts`, `viewer_protocol.ts`, `server.ts`, `pane/terminal.ts`): `viewer.pick` as in `contracts/viewer-pick.md`, handler resolves `runtime.pane(q.pane).displayed()` and calls `terminal.pick`.
3. **Mirror** (`mirror.ts`): `pick(unit, x, y, to?)` calls the RPC with `offset ?? bottom`; `pin(range, shown)` selects and stores `pinned`; `receive()` re-checks after re-applying the selection and clears on mismatch; `clearSelection()` resets `pinned`.
4. **Controller** (`controller.ts`):
   - Press path (before the existing drag-selection press): update `ClickSeries`; on count ≥ 2 in a non-app-mouse context (or with Shift), cancel any `PendingOpen`, clear `Picked`, start a `Gesture`, freeze the mirror (`holding_selection`) and fire `pick`.
   - Link press: a press inside a link when a series of ≥ 2 is forming goes to the gesture instead of `port_click`.
   - Drag: while a `Gesture` is held and the cell changes, fire `pick` with `to`.
   - Release: await the outstanding request, run the match check, `copyText(result.copy)` if non-empty, pin the highlight, unfreeze.
   - Link release (pane links, plain click): set `PendingOpen` with `due = press_at + 300` instead of queueing `open_url`; Ctrl+click and sidebar/menu ports unchanged.
   - `expireInput`: open a due `PendingOpen`.
   - Clearing `Picked`: any press, `sendInput` (also at the bottom), `scroll`, resize, copy-mode entry, focus change, pane close.
5. **Tests**: unit tests for series and deferral rules; integration scenarios mirroring the spec's acceptance scenarios; `links.test.ts` advances 300 ms before expecting `open_url`.

## Risks

- **Ordering**: release can arrive before the pick reply. Release awaits the gesture's pending promise; mouse events are handled sequentially.
- **Scrollback trim** shifts screen rows between the click and the answer; the match check catches it (nothing copied).
- **Old daemon** without `viewer.pick`: request errors, nothing selected; compatibility noted in the commit.
- **Links across the view edge** are cut (documented limit, R4).

## Complexity Tracking

No violations to justify.
