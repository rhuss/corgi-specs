# Contract: Fetched card in the viewer

```
╭─────────────────────────────────────────────────────────────────╮
│ tals/corgi#224  ● Open       @tals · 3 comments · 2 hours ago   │  header: ref (strong bold), badge, meta + updated right-aligned
│ viewer: open file peeks as fast as image cards                   │  title (text bold), wraps to 2 rows max
│ tshiri/peek-delay → main · +12 −3 · 2 files · ✓ approved · ✓ CI  │  facts, joined with " · ", clipped
│ [viewer] [perf]                                                  │  labels as colored chips, clipped
├──────────────────────────────────────────────────────────────────┤
│ A file's peek used to wait a full second after the pointer …     │  body: rendered Markdown, scrollable, scrollbar on the right
│ …                                                                │
├──────────────────────────────────────────────────────────────────┤
│ ⧉  Copy link                                                     │  copy row (same label and confirmation as the plain card)
╰──────── click to open · scroll ──────────────────────────────────╯  hint on the bottom border (faint)
```

- Width: `min(88, screen − 2)`, minimum 40; height: header rows + up to 11 body rows + copy row + borders, shrinking the body to fit; below the link, else above; if it doesn't fit, the plain link card is used.
- Loading: the plain link card with a muted "Fetching…" row under the copy row.
- `none`: the plain link card, unchanged.
- `error`: the plain link card with one muted note row, e.g. "Couldn't fetch: not signed in" (localized).
- Wheel over the card scrolls the body by 3 lines; the scrollbar shows position; a "continued in the browser" muted line ends a truncated body.
- Click: on a body link → that link (http/https only); elsewhere in the header or body → `card.open` (http/https) or the hovered link; on the copy row → copy. Opening uses the same path as clicking the link in the pane.
- Colors: chrome from palette tokens (`surface`, `line`, `strong`, `text`, `muted`, `faint`); badge and label colors from the card, contrast-lifted to 4.5 against `surface`; no color means `muted`.
