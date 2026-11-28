# Research: Fetches, plugin peek cards for links

Findings from reading the branch (tals/corgi#74 head `7f461382`). File references are to this branch.

## R1. Daemon-to-trick request/reply

- **Found**: Tricks only have trick→daemon calls with ids (`trick_runner.ts:283-298`, replies `{id, ok, result}` at `trick_host.ts:612-614`). Every daemon→trick message is an event on one serialized promise chain (`trick_runner.ts:391-418`), bounded by 256 events / 1 MiB (`SlowConsumer`, `:389-390`). A callback over 5 s ends in `HandlerTimeout`, which stops the trick (`:281`).
- **Decision**: Add a separate request/reply channel for peeks: daemon sends `peek.request {id, fetch, url, params}` and `peek.cancel {id}`; the trick answers `peek.reply {id, card}`, `{id, none: true}` or `{id, error}`. In the code runtime, peeks bypass `jobs` entirely and run in a per-Fetch slot (one running, at most one waiting; a newer request replaces the waiting one, which is answered `cancelled` without running).
- **Rationale**: Keeps metadata ordering untouched, satisfies FR-030 and the "one CLI process per Fetch" rule (FR-023/024) without the examples having to coordinate.
- **Alternatives**: Put peeks on `jobs` (blocked by metadata handlers, counts toward `SlowConsumer`); a second trick process per Fetch (doubles memory against the 128 MiB budget).

## R2. Deadline without stopping the trick

- **Decision**: The daemon host owns the 5 s per-peek deadline. When it passes, the host answers waiting viewers with `timed-out` and sends `peek.cancel`. The code runtime fires the callback's `AbortSignal` on `peek.cancel` and, if the callback still hasn't settled 10 s after that, closes the trick with `HandlerTimeout` (the documented grace period of FR-008). Late replies for unknown ids are ignored by the host.
- **Rationale**: The trick survives slow backends (FR-008); a runaway callback that ignores cancellation is still contained.
- **Alternatives**: Runner-only deadline (raw programs would need to implement it themselves); no grace limit (a hung callback would hold the Fetch's slot forever).

## R3. Message size

- **Found**: Every protocol line is capped at 64 KiB (`tricks.max_bytes`, `tricks.ts:10`); an oversize line is `OutputLimit` and stops the trick on both sides (`trick_host.ts:482-489`, `trick_runner.ts:487`).
- **Decision**: The code runtime normalizes the card before sending: shortens fields to the FR-018 limits and cuts the body at a UTF-8 boundary to fit 48 KiB, appending the "continued in the browser" marker (a flag, so the viewer draws the localized line). If the serialized reply still exceeds 64 KiB, it sends `{id, error: "failed"}` instead. For raw programs, an oversize line is handled like any other oversize message (trick stops); the spec's FR-018 is amended to say so.
- **Alternatives**: Raise the line limit for `peek.reply` only (the host would need to parse oversize lines before rejecting them, weakening the existing guard).

## R4. Pattern matching

- **Found**: Bun 1.4.4 ships the standard `URLPattern`.
- **Decision**: Patterns are URLPattern strings (`https://github.com/:owner/:repo/pull/:number`). The daemon compiles each with protocol and hostname matched case-insensitively (both lowercased; `new URL` already lowercases the hovered URL, and `ignoreCase` is avoided because it also folds the path), adds `port: "*"` when the hostname is a wildcard, ignores search and hash (`search: "*"`, `hash: "*"`), and matches with and without a trailing slash. Invalid patterns reject the `peek.define` command with `InvalidPattern`. Only `http`/`https` patterns are accepted.
- **Rationale**: Standard syntax, documented by MDN, nothing to invent; works the same in raw programs (strings only).
- **Alternatives**: Own matcher (more to document and test), regular expressions (don't cross JSONL, unreadable in docs).

## R5. Patterns reaching viewers, and which daemon answers

- **Found**: Trick views reach viewers in every `viewer.sync` View (`viewer_protocol.ts:200`, `protocol.ts:64`); older daemons simply lack the field. `this.machines[0]` is always the local daemon (`machine_viewer.ts:80-83,119`, `controller.ts:774`). PR #198's "first attached daemon" code is not on this branch.
- **Decision**: Add `peeks?: string[]` to `View` (all enabled patterns of that daemon, ordered). The viewer reads it only from `this.machines[0]` and sends `peek.fetch {url, viewer}` / `peek.cancel {url, viewer}` RPCs to that machine, even for links in a remote pane (FR-021). A daemon without the `peek.fetch` capability, or a View without `peeks`, means no fetched cards (FR-029).
- **Note**: `View` is covered by `src/fixtures/viewer.schema` (src/core_schema.test.ts rejects unlisted fields and pins the file's hash); the new ops need samples in `src/fixtures/protocol-requests.json`. Nothing is saved in checkpoints or handoffs (registrations and cache are in memory and rebuilt by trick restart), but `scripts/state_revision.ts` fingerprints `protocol.schema` and `viewer.schema` too, so the snapshot change still needs a state revision from `bun tools/state_revision.ts` (as 4c827029 did for the file peek ops).

## R6. Viewer card

- **Found**: The controller chooses the card in `linkTooltipReady()` (`controller.ts:10817-10884`); the file peek plugs into `render.Ui` as `{rect, draw}` (`render.ts:217-235`, draw order `1507-1521`, hover suppression at `954`, `1121`, `1209`). Delays live in `link_tooltip.ts:94-98`; `State.same()` compares target fields. The link card has a copy row but no wheel or click-to-open.
- **Decision**: New `src/fetched_card.ts` (state, geometry, draw, hit testing), a `fetched` target kind in `link_tooltip.Target`, a `fetched_card` Ui field shaped like `file_peek`. The request starts when the 150 ms delay ends (FR-006). Loading, `none` and `error` keep the plain link card geometry; `error` adds a one-line note row to the plain card (`linkTooltip.Card.note`). Clicks open through the existing `openLink(url, machine)` so the open path matches clicking the link (FR-014).

## R7. Markdown body

- **Found**: `prompt_markdown.layout(text, room)` renders everything FR-013 needs, hides HTML comments, shows images as alt text, but emits SGR strings, not `Canvas` cells, and drops link hrefs (`prompt_markdown.ts:315-323`).
- **Decision**: Add an optional `href` to `Seg` for non-reference links (additive, ignored by the prompt). The card draws its chrome with `Canvas`, flushes, then writes the visible body lines with the existing Seg writer clipped to the card's inner width, recording link column spans for hit testing. Body text is sanitized (C0/C1 controls except newline and tab removed) before layout.
- **Alternatives**: A Seg→Canvas adapter (Canvas has no italic/underline; would lose formatting).

## R8. Colors and text

- **Found**: `tricks.color()` validates theme tokens, CSS/hex, `{hue}`, `{brand}`, `{mix}` (`tricks.ts:175-218`); `trick_palette.parseColor` parses `terminal.HUE`/`brand.NAME` strings; `trick_style.rgb()` resolves and lifts brand colors to 4.5 contrast (`trick_style.ts:41-65`). `sidebar.relativeTime` formats relative times localized.
- **Decision**: Card colors accept the string forms via `parseColor` plus hex, validated in the daemon; the viewer resolves with `trick_style.rgb()` and applies the same 4.5 contrast lift against `surface` for badges and labels (FR-016). "Updated" uses `relativeTime` at draw time (FR-011).

## R9. Credentials and CLIs

- **Found**: Tricks get `agentEnv.trick(process.env)` (`CORGI_*` plus home, path, locale, timezone, terminal, tmp). The watchdog counts child processes (8 max, 128 MiB, 10% CPU).
- **Decision**: GitHub example uses `gh pr view`/`gh issue view --json ...` (one process per peek; slot serialization keeps one at a time). GitLab example checks `glab config get token --host HOST` (local, no network) before `glab api --hostname HOST ...`; an empty token means `not-signed-in` without a request (FR-024). Error kinds come from exit status and known stderr markers, never forwarded text.

## R10. Sandbox and tests

- **Found**: `tools/sandboxes/tricks.ts` copies examples into `$HOME/.config/corgi/tricks`; `tools/sandboxes/clicks.ts` prints plain and OSC 8 links; `trick_runner.test.ts` has a `harness`; `tests/tricks.test.ts` drives raw tricks end to end with `probe()`.
- **Decision**: New `fetch` sandbox world with a `demo-fetch` trick answering `https://example.test/...` from canned data (fast, slow, timeout, error, long body, "not mine"), plus the two examples installed. Unit tests per module; one integration case where a raw probe answers `peek.request`.
