# Contract: Fetch API for tricks

## Code tricks

```ts
export function register(on, corgi) {
  on("peek:link", { match: ["https://github.com/:owner/:repo/pull/:number"] },
    async ({ url, params, signal }) => {
      // return a Card, null ("not mine"), or { error: ErrorKind }
    });
}
```

- `on("peek:link", options, callback)` is a new overload. `options.match` is a non-empty array of URLPattern strings (http/https). Registration is only allowed during `register()`, like other hooks; each call is one Fetch (ids `"1"`, `"2"`, … in registration order).
- Callback argument: `url` (as written in the pane), `params` (named groups), `signal` (`AbortSignal`, aborted on cancellation or when the 5 s deadline passes).
- Return value:
  - a Card object (see data-model.md, fields `ref`, `title`, `badge`, `meta`, `facts`, `labels`, `body`, `open`, `updated`, `ttl`); `updated` may be a `Date`, an ISO string or Unix ms.
  - `null` or `undefined`: not mine.
  - `{ error: "not-signed-in" | "not-found" | "no-permission" | "unavailable" }`.
  - A thrown exception becomes `failed` and is logged once per distinct message.
- The runtime normalizes and truncates the card before sending (FR-018).
- Callbacks for the same Fetch never overlap. Peek callbacks run independently of event callbacks.
- A callback still running 10 s after cancellation stops the trick with `HandlerTimeout`.

## Raw JSONL programs

Trick → daemon:

| Message | Fields | Meaning |
|---|---|---|
| `peek.define` | `fetch` (string ≤ 80), `match` (string[]) , optional `id` | register or replace a Fetch |
| `peek.remove` | `fetch`, optional `id` | withdraw a Fetch |
| `peek.reply` | `id` (from the request), one of `card`, `none: true`, `error`; optional `message` (≤ 512 chars) with `error: "failed"` | answer a request; `message` goes to the server log once per distinct failure, never to viewers |

Daemon → trick:

| Message | Fields | Meaning |
|---|---|---|
| `peek.request` | `id`, `fetch`, `url`, `params` | answer within 5 s |
| `peek.cancel` | `id` | stop working on it; a late reply is ignored |

Errors for invalid commands come back as today (`{id, error}`): `InvalidPattern`, `TooManyFetches`, `InvalidFetch`. A `peek.reply` for an unknown or cancelled id is ignored. Raw programs must keep each line within 64 KiB.

## Daemon ↔ viewer

| Op | Request | Reply |
|---|---|---|
| `peek.fetch` | `{ url, viewer }` | `{ card } \| { none: true } \| { error }` |
| `peek.cancel` | `{ url, viewer }` | `{}` |

- Both ops are listed in `protocol.capabilities`; a viewer uses fetched cards only when the first machine advertises `peek.fetch`.
- `View.peeks?: string[]`: enabled pattern strings in asking order. Missing means none. Additive field; older viewers ignore it.
- `peek.fetch` resolves from the cache when possible, joins an in-flight request for the same key, and otherwise starts one. It never takes longer than the deadline plus the fall-through attempts, each bounded to 5 s, with an overall cap of 8 s (then `timed-out`).
