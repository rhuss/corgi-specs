# Contract: `viewer.pick` (runtime request)

Viewer → daemon. Finds the word, line or link at a cell of a pane, against the pane's full terminal state, without changing the daemon's viewport or selection.

## Request

```ts
"viewer.pick": {
  pane: "u32",
  offset: "u64",        // screen row at the top of the viewer's view (mirror.offset ?? mirror.bottom)
  unit: "word|line",
  x: "u16", y: "u16",   // anchor cell, viewer-relative
  to_x: ["?u16", null], // drag end cell; defaults to the anchor
  to_y: ["?u16", null],
}
```

## Reply

```ts
Ok & {
  match: { x: number; y: number; end_x: number; end_y: number } | null;
  shown: string;  // visible part of the range, newlines removed; "" when match is null
  copy: string;   // text to put on the clipboard; "" when match is null
  link: boolean;
}
```

## Behaviour

- `unit: "word"`, no drag: a link under the anchor (OSC 8 or detected plain URL, within the view) wins; its range is the union of its segments and `copy` is its URI. Otherwise `selectWord` with Corgi's boundary set (Ghostty's default minus `:`), then trailing `. : ! ?` trimmed repeatedly.
- `unit: "word"` with a drag end: span built from `selectWordBetween(anchor, to)` and `selectWordBetween(to, anchor)` as in Ghostty's `SelectionGesture`, then trimmed at the end.
- `unit: "line"`: `selectLine` at the anchor (with prompt boundaries); with a drag end, the union of the anchor's line and the end's line.
- An empty, whitespace-only or punctuation-only result returns `match: null`.
- Unknown pane → error `NoPane`. Coordinates outside the pane are clamped like `select`.
- The daemon's viewport, selection and render state are restored before replying.
- `shown` and the viewer's check normalize the same way: newlines and whitespace adjacent to row joins removed.
- No protocol version bump: the op is additive; an older daemon's error means "no selection".

## Native op

`native/app_bridge.zig` gains `pick` in its op enum, with request fields `unit`, `x`, `y`, `to_x`, `to_y` (and the existing `offset`), dispatching to `Terminal.pick(...)` in `native/zig/pane/terminal.zig`, which returns the reply JSON above (without `ok`).
