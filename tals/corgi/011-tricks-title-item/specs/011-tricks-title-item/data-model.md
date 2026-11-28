# Data Model: Trick title-row items

## Title (new `tricks.View` member)

| Field | Type | Rules |
| --- | --- | --- |
| `kind` | `"title"` | discriminator |
| `spans` | `Span[]` | 1 to 16 spans, existing span rules (512 bytes, no control characters, optional `icon`) |
| `color` | `Color?` | default for spans without their own color; viewer falls back to `muted` |
| `action` | `string?` | raw: `tricks.key` rules (≤ 80 ASCII); daemon namespaces as `<instance>.<action>` |
| `slot` | `string?` | keyboard slot, ≤ 120 (raw) / 160 (wire); defaults to `action` |

Derived: `width = Σ span widths` (icon = 2). Valid when `1 ≤ width ≤ 4` (`TitleTooWide` above 4, `InvalidTitle` at 0). Unknown fields keep `UnknownField`; span problems keep `InvalidSpans` / `ControlCharacter` / `InvalidBrand`.

Per trick: at most one `title` view (`TitleExists`). It counts toward `max_views` (256) and `max_bytes` (64 KiB) like any view.

## Code-trick drawing (`trick_runner.Drawing`)

`Drawing = OverlayDrawing | TitleDrawing`

`TitleDrawing = { kind: "title"; text?: string; spans?: Span[]; color?: Color; press?: () => unknown }`

Exactly one of `text` (inline Markdown, parsed by `trick_markup`) or `spans`. `press` becomes action `"0"` before mapping, like button callbacks.

## Viewer-side

- `render.Ui.title_tricks: TrickView[]`: home machine's `title` views in daemon order, `[]` while disconnected.
- `sidebar.View.title_items: tricks.Title[]`: the same list handed to the sidebar for one frame.
- `sidebar.titleItems(start, end, title, min, widths)` → `{ placed: { x: number; w: number; index: number }[]; titleRoom: number }`; `sidebar.minTitle(text)` → minimum title width.
- `sidebar.View.title_inert: boolean`: items drawn but not pressable (dimmed sidebar).

## Lifecycle

`set (ui.set / corgi.draw)` → shown in viewers on next view sync → `replace` (same key) → `remove (ui.remove / corgi.clear / exit / crash / budget / disable / reload)`. A viewer drops items when the home connection is lost and gets them back with the next view.
