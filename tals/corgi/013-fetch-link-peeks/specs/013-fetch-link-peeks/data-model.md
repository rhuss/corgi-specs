# Data Model: Fetches

All state is in memory. Nothing is written to checkpoints, handoffs or KV.

## FetchRegistration (daemon, per trick instance)

| Field | Type | Notes |
|---|---|---|
| trick | manifest id | ordering key 1 (alphabetical) |
| fetch | string | id chosen by the trick, unique within the trick; ordering key 2 is registration order |
| patterns | compiled URLPattern[] | `http`/`https` only; 1..16 per Fetch; ≤ 512 bytes each |
| source | string[] | the original pattern strings, sent to viewers |

Lifecycle: created by `peek.define`; replaced by a new `peek.define` with the same `fetch`; removed by `peek.remove` or when the trick stops for any reason (`kill()`), which also drops its cache entries and answers its in-flight peeks with `failed`. Limit: 16 Fetches per trick.

## PeekRequest (daemon)

| Field | Type | Notes |
|---|---|---|
| id | string | daemon-generated, unique per trick |
| url | string | as written in the pane |
| key | string | url without fragment; cache and dedupe key |
| params | Record<string,string> | named groups from the matching pattern (pathname and hostname groups merged) |
| candidates | FetchRegistration[] | remaining matches in order, for "not mine" fall-through |
| viewers | Set<viewer id> | viewers waiting; cancel only when the last one cancels |
| deadline | timer | 5 s per candidate attempt |

States: `waiting` → `running` → (`card` | `none` → next candidate | `error` | `timed-out` | `cancelled`). Only one running request per FetchRegistration; at most one waiting (newest wins).

## Card (wire, normalized once in the daemon by `peeks.card()`)

| Field | Type | Limit | Required |
|---|---|---|---|
| ref | string | 256 chars | ref or title |
| title | string | 256 chars | ref or title |
| badge | {text, color?} | text 24 chars | no |
| meta | string[] | 4 items × 80 chars | no |
| facts | string[] | 6 items × 80 chars | no |
| labels | {text, color?}[] | 12 items × 40 chars | no |
| body | string (Markdown) | 48 KiB UTF-8 | no |
| truncated | boolean | | set when the body was cut |
| open | string | http/https only, else dropped | no |
| updated | number (Unix ms) | | no |
| ttl | number (seconds) | default 300, clamped 0..3600 | no |

Validation: strings have C0/C1 controls replaced by spaces (body keeps `\n` and `\t`); over-long strings are cut with "…"; extra items dropped; colors must parse as a theme token, `terminal.HUE`, `syntax.NAME`, `brand.NAME` or CSS/hex, else the color is dropped (default chrome color). A card with neither `ref` nor `title` is invalid → `failed`.

## PeekResult (daemon → viewer)

`{ card: Card } | { none: true } | { error: ErrorKind }`

ErrorKind (string union, parsed once): `not-signed-in` | `not-found` | `no-permission` | `unavailable` | `timed-out` | `failed`. Unknown kinds from a trick map to `failed`.

## CacheEntry (daemon)

| Field | Type | Notes |
|---|---|---|
| key | string | url without fragment |
| result | PeekResult | `none` is cached like a card; errors only for the 30 s retry delay |
| trick, fetch | ids | for invalidation |
| expires | ms timestamp | now + ttl (cards, none), now + 30 s (errors) |

Bounded to 256 entries, least recently used evicted.

## FetchedCardState (viewer)

| Field | Type | Notes |
|---|---|---|
| url | string | hovered link |
| phase | `loading` \| `card` \| `none` \| `error` | |
| card | Card \| null | |
| error | ErrorKind \| null | |
| scroll | number | body line offset |
| layout | cached body lines for the current width and palette | |
| links | {row, start, end, href}[] | link spans in visible body rows |
