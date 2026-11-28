# Data Model: Pane Click Selection

All state is in memory in the viewer's controller or mirror; nothing is saved to checkpoints or handoffs.

## ClickSeries (controller)

| Field | Type | Notes |
|---|---|---|
| pane | number | Pane ID of the press |
| x, y | number | Viewer cell of the press |
| top | number | `mirror.offset ?? mirror.bottom` at the press |
| count | number | 1, 2, 3; capped at 3 |
| at | number | `clock.milliTimestamp()` of the press |

Rules: a primary press extends the series when pane, x, y and top match, `now - at <= 300`, and neither Ctrl nor Alt is held. Otherwise it starts a new series with count 1. Resize, a pane switch and a scroll set it to null.

## Gesture (controller)

| Field | Type | Notes |
|---|---|---|
| pane | number | |
| unit | `"word" \| "line"` | From count 2 or 3+ |
| anchor | `{ x, y }` | The press cell; drags extend from it |
| to | `{ x, y }` | Last drag cell |
| result | `Pick \| null` | Latest daemon answer |
| pending | `Promise<void> \| null` | Outstanding request; release awaits it |

Lifecycle: created on the 2nd/3rd press → updated on each drag that changes cell → on release, copies `result.copy` if the match check passes, then becomes a `Picked` highlight or is dropped.

## Picked (controller)

| Field | Type | Notes |
|---|---|---|
| pane | number | |
| range | `{ x, y, end_x, end_y }` | Viewer coordinates, clamped |
| shown | string | Visible text of the range, newlines removed |

Cleared by: any press, any key sent to Corgi, wheel scroll, resize, copy-mode entry, pane close, or a frame whose text in `range` no longer equals `shown`.

## PendingOpen (controller)

| Field | Type | Notes |
|---|---|---|
| url | string | |
| pane | number | |
| due | number | Press time + 300 ms |

Opened by `expireInput` once `due` passes and the button is released. Cancelled by another press in the series, pane close or focus change.

## Pick (wire reply of `viewer.pick`)

| Field | Type | Notes |
|---|---|---|
| match | `{ x, y, end_x, end_y } \| null` | Viewer-relative, clamped to the view; null when nothing selectable |
| shown | string | Visible part of the range, newlines removed |
| copy | string | Full text to copy (link URI for links, unwrapped text otherwise) |
| link | boolean | True when the range is a link |

## Mirror additions

- `pinned: string | null`: the `shown` text the current selection must keep matching; null for drag selections.
- After each `receive`, if `pinned` is set and the selected text (newlines removed) differs, call `clearSelection()`.
