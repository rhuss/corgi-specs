# Tasks: Fetches, plugin peek cards for links

**Input**: Design documents from `specs/013-fetch-link-peeks/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/trick-api.md, contracts/card-ui.md, quickstart.md

**Tests**: Included. AGENTS.md keeps tests beside the code (`foo.ts`, `foo.test.ts`); every new module gets one.

**Conventions for every task**: follow AGENTS.md TypeScript style (namespace imports, string unions parsed once, no display text read back as state, palette tokens only, `i18n.t` for visible strings, Prettier via `bun format.ts`). Run the named test file after each task.

## Interfaces (shared names across tasks)

```ts
// src/url_pattern.ts (T002)
export type Pattern; // opaque compiled pattern
export function compile(source: string): Pattern | null;
export function match(pattern: Pattern, url: string): Record<string, string> | null; // null also for an unparseable url

// src/peeks.ts, wire vocabulary (T004), used by trick_runner, trick_host, server, controller
export type ErrorKind = "not-signed-in" | "not-found" | "no-permission" | "unavailable" | "timed-out" | "failed";
export function errorKind(value: unknown): ErrorKind;
export type Card = { ref?; title?; badge?; meta?; facts?; labels?; body?; truncated?; open?; updated?; ttl? }; // data-model.md
export function card(raw: unknown): Card | null;
export type Result = { card: Card } | { none: true } | { error: ErrorKind };
export function result(raw: unknown): Result;

// src/peeks.ts, daemon side (T007)
export class Registry {
  constructor(send: (instance: unknown, message: object) => void, log: (trick: string, failure: string) => void, now?: () => number);
  define(instance: unknown, trick: string, fetch: string, match: string[]): void; // replaces and drops that Fetch's cache
  remove(instance: unknown, fetch: string): void;
  withdraw(instance: unknown): void;
  reply(instance: unknown, id: string, raw: unknown): void; // unknown/cancelled id ignored
  patterns(): string[];
  fetch(url: string, viewer: number): Promise<Result>;
  cancel(url: string, viewer: number): void;
}

// src/trick_host.ts Host (T009), called by viewer_protocol.ts and server.ts (T012)
peeks(): string[];
peek(url: string, viewer: number): Promise<peeks.Result>;
cancelPeek(url: string, viewer: number): void;

// raw/runner wire (T006): peek.reply may carry `message?: string` (≤ 512 chars) with `error: "failed"`;
// the daemon logs it once per distinct (trick, message) and never forwards it to viewers.

// src/link_tooltip.ts (T016): Target.fetched?: boolean; Card.loading?: boolean; Card.note?: peeks.ErrorKind (localized at draw time)
// src/fetched_card.ts (T017), imported as `fetchedCard`: State, geometry(), draw(), hit(), wheel()
// protocol ops (T012): "peek.fetch" {url, viewer} -> Result; "peek.cancel" {url, viewer} -> {}
// View.peeks?: string[] (T012); machine runtime `peeks: string[]` (T014)
```

## Phase 1: Setup

- [ ] T001 Confirm the baseline on this branch: run `bun typecheck.ts` and `bun test src/tricks.test.ts src/trick_runner.test.ts src/link_tooltip.test.ts src/file_peek.test.ts src/prompt_markdown.test.ts`, and record any pre-existing failures in specs/013-fetch-link-peeks/tasks.md under Notes

## Phase 2: Foundational (blocks all stories)

**Purpose**: the pattern matcher, the card vocabulary, and the trick/daemon/viewer pipeline that every Fetch uses.

- [ ] T002 [P] Create src/url_pattern.ts with `compile(source: string): Pattern | null` and `match(pattern, url): Record<string,string> | null` on Bun's `URLPattern`: accept only `http`/`https` patterns of at most 512 bytes; match protocol and hostname case-insensitively (parse the URL with `new URL`, which lowercases both, and lowercase the pattern's protocol and hostname; don't pass `ignoreCase`, which in Bun 1.4.4 also folds the path); when the hostname is a wildcard (`*` or `*.domain`) allow any port; ignore search and hash; treat a trailing slash on the URL path as absent; merge hostname and pathname named groups into params (research R4)
- [ ] T003 [P] Create src/url_pattern.test.ts covering: named parts (`/:owner/:repo/pull/:number`), multi-segment part (`/:project+/-/merge_requests/:iid` with nested groups), wildcard host with and without port, `*.atlassian.net`, uppercase host, query and fragment ignored, trailing slash, non-http pattern rejected, oversize pattern rejected, unparseable URL returns null
- [ ] T004 Create src/peeks.ts vocabulary: `ErrorKind` union `"not-signed-in" | "not-found" | "no-permission" | "unavailable" | "timed-out" | "failed"` with `errorKind(value): ErrorKind` mapping unknown to `"failed"`; `Card` type and `card(raw): Card | null` normalizing per data-model.md ("ref 256 chars", "title 256 chars", "at least one of ref or title", "badge text 24 chars", "meta 4 items × 80 chars", "facts 6 items × 80 chars", "labels 12 items × 40 chars", "body 48 KiB UTF-8", "open http/https only, else dropped", "updated Unix ms", "ttl default 300, clamped 0..3600"); replace C0/C1 controls with spaces (body keeps `\n` and `\t`); cut over-long strings with "…"; validate colors with `trick_palette.parseColor` or CSS/hex via `palette.css`, dropping invalid ones; `Result = {card} | {none: true} | {error: ErrorKind}` and `result(raw)` normalizer
- [ ] T005 Create src/peeks.test.ts for `card()`, `errorKind()` and `result()`: limits, truncation at code points, control stripping, color validation, `open` scheme filter, missing ref and title rejected, ttl clamping, `updated` from Date/ISO/ms
- [ ] T006 Extend src/tricks.ts: add `peek.define {fetch ≤80 chars, match: string[] 1..16}`, `peek.remove {fetch}`, `peek.reply {id, card | none | error, message?}` (`message` only with `error: "failed"`, ≤ 512 chars, for the server log) to the command union and `command()` parser (errors `InvalidPattern`, `InvalidFetch`, `TooManyFetches` at 16 per trick); add `peek.request {id, fetch, url, params}` and `peek.cancel {id}` to the daemon→trick message types; extend src/tricks.test.ts for each
- [ ] T007 Add the daemon side to src/peeks.ts: `Registry` holding Fetch registrations per trick instance ordered by manifest id then registration order; `define`/`remove`/`withdraw(trick)` (a `define` that replaces a Fetch also drops that Fetch's cache entries, FR-005); `reply()` ignores unknown or cancelled ids; `patterns(): string[]` in asking order; request lifecycle per data-model.md PeekRequest (one running and at most one waiting per Fetch, newest waiting wins and the replaced one resolves `cancelled`), 5 s deadline per attempt that resolves `timed-out` and sends `peek.cancel`, "not mine" fall-through to the next candidate, overall 8 s cap; in-flight join per key (url without fragment) across viewers with per-viewer cancel (cancel the trick request only when the last viewer cancels); LRU cache of 256 entries keyed by url without fragment, cards and `none` kept for ttl, errors for 30 s; `withdraw(trick)` drops cache entries and resolves in-flight requests `failed`; log exceptions/invalid cards once per distinct failure per trick through an injected logger (FR-028)
- [ ] T008 Extend src/peeks.test.ts with a fake trick transport: ordering by manifest id, fall-through on none, deadline → timed-out plus cancel sent and trick not stopped, replaced waiting request, two viewers joining one request, cancel by one viewer keeps the other, cache hit/expiry/fragment-insensitive key, error retry after 30 s, withdraw clears cache and in-flight, redefining a Fetch drops its cache, reply for an unknown or cancelled id ignored, logging once per distinct failure (same `message` twice logs once; the message never appears in the Result)
- [ ] T009 Wire src/trick_host.ts: route `peek.define`/`peek.remove`/`peek.reply` to the daemon `Registry` (manifest id as ordering key); send `peek.request`/`peek.cancel` to the trick's stdin through the existing writer (respecting `SlowConsumer` on the host side); ignore replies for unknown ids; call `registry.withdraw(instance)` in `kill()` next to clearing views; invalidate the View when patterns change; expose `peeks()`, `peek(url, viewer)` and `cancelPeek(url, viewer)` on `Host` (see Interfaces), with the Registry's logger writing through the existing `log.warn`
- [ ] T010 Extend src/trick_runner.ts: new `on("peek:link", { match }, callback)` overload (only during `register()`, counted in the 256-handler cap); after registration send one `peek.define` per call with fetch ids `"1"`, `"2"`, …; handle `peek.request` outside `jobs` in a per-Fetch slot (one running, newest waiting replaces older which is dropped without running); give the callback `{url, params, signal}` with an `AbortController` aborted on `peek.cancel`; a `peek.cancel` for a request still waiting in the slot drops it without running (FR-030); if a cancelled callback hasn't settled 10 s later, `close(Error("HandlerTimeout"))`; map return values (card → normalize with `peeks.card` and truncate body at a UTF-8 boundary to 48 KiB with `truncated: true`, null/undefined → none, `{error}` → error, throw → `failed` with the exception's message in `message`); if the serialized reply exceeds `tricks.max_bytes` send `{error: "failed"}`; peeks never count toward the 256-event / 1 MiB queue limits
- [ ] T011 Extend src/trick_runner.test.ts with the `harness`: registration sends `peek.define`; a peek runs while a slow metadata callback is pending; cancel aborts the signal; cancel of a waiting request drops it without running; same-Fetch requests don't overlap and a newer waiting request replaces the older; grace close after 10 s with a fake clock; truncation of a 100 KiB body; oversize reply → failed; thrown error → failed; registration after `register()` returns throws `RegistrationClosed`
- [ ] T012 Extend src/protocol.ts: `View.peeks?: string[]`; ops `peek.fetch {url, viewer} → Result` and `peek.cancel {url, viewer} → {}` with request/reply types, listed in `protocol.capabilities`; include `peeks: s.tricks.peeks()` in the View built in src/viewer_protocol.ts; handle both ops in src/server.ts through `this.tricks.peek()` / `this.tricks.cancelPeek()`, answering `peek.fetch` with `this.defer(cl, reply, null, ...)` so a slow fetch never holds the control connection's later requests (HACKING.md, tagged replies)
- [ ] T013 Refresh the wire snapshots per HACKING.md "Change protocols or saved formats" and AGENTS.md "Saved formats": add `$.view.peeks: optional` and `$.view.peeks?[]: string` to src/fixtures/viewer.schema (src/core_schema.test.ts rejects unlisted View fields); add `peek.fetch` and `peek.cancel` samples to src/fixtures/protocol-requests.json (src/protocol.test.ts requires one per op) and their request lines to src/fixtures/protocol.schema if that file lists the op; update the pinned sha256 hashes of viewer.schema (and protocol.schema if changed) in src/core_schema.test.ts; then run `bun tools/state_revision.ts "Advertise Fetch link patterns in the viewer View"`, because `scripts/state_revision.ts` fingerprints protocol.schema and viewer.schema and src/persist/state_formats.test.ts fails without a new revision (precedent: 4c827029 added revision 08e793e2e4fa for the file peek ops). No protocol version changes; mark nothing with `XXX: Remove for next protocol bump.`
- [ ] T014 Keep the first machine's patterns in the viewer: store `peeks` from `View` on the machine runtime in src/viewer.ts next to `machine.runtime.tricks` (missing → `[]`); carry it in the View that src/machine_connection.ts synthesizes from `machine.runtime` (next to `tricks: machine.runtime.tricks`); add `JSON.stringify(frame.peeks ?? [])` to the `seen` key in src/machine_stream.ts so a pattern-only change still wakes the viewer (extend src/machine_stream.test.ts); and record whether the machine's hello advertised `peek.fetch` in src/machine_connection.ts (where `hello.capabilities` is read)

**Checkpoint**: a code trick can register a Fetch, the daemon answers `peek.fetch` with a normalized, cached result, and viewers receive the pattern list.

## Phase 3: User Story 1 - Peek at a GitHub issue or pull request (P1) 🎯 MVP

**Goal**: hovering a matching link shows the fetched card; the GitHub example fills it.

**Independent Test**: `./go.ts --sandbox fetch` rows in quickstart.md, then the GitHub links in "Real backends".

- [ ] T015 [P] [US1] Add optional `href?: string` to `Seg` in src/prompt_markdown.ts for non-reference links (label segs carry the href; the prompt ignores it); test in src/prompt_markdown.test.ts that link label segs carry `href` and reference links don't
- [ ] T016 [P] [US1] Extend src/link_tooltip.ts: `Target.fetched?: boolean` included in `same()`; `Card.note?: peeks.ErrorKind` (state, localized only when drawn, per AGENTS.md "never read display text back as state") and `Card.loading?: boolean` drawn as one muted row under the copy row; `geometry()` adds that row; update src/link_tooltip.test.ts for the extra row and `same()`
- [ ] T017 [US1] Create src/fetched_card.ts: `State` per hovered url (`phase: "loading" | "card" | "none" | "error"`, card, error, scroll, cached layout keyed by width and palette generation, visible link spans); `geometry(width, height, anchor, card)` per contracts/card-ui.md (width `min(88, screen − 2)` min 40, header rows: ref+badge+meta/updated, title up to 2 rows, facts, labels; body up to 11 rows; copy row; borders; below else above; null when it doesn't fit); `draw(w, rect, state, pointer)` with `Canvas` chrome in palette tokens, badge/label colors resolved by `trick_style.rgb` with contrast lifted to 4.5 against `surface`, `updated` via `sidebar.relativeTime(Math.floor(updated / 1000), Math.floor(Date.now() / 1000))` (it takes Unix seconds), facts joined with " · ", body lines from `prompt_markdown.layout(sanitized body, inner width)` written clipped after the Canvas flush, scrollbar like `file_view.ts`, "continued in the browser" muted line when `truncated`, hint " click to open · scroll " on the bottom border; `hit(rect, x, y)` returning `{kind: "copy"} | {kind: "link", href} | {kind: "open"} | null`; `wheel(state, up)` by 3 lines
- [ ] T018 [US1] Create src/fetched_card.test.ts: geometry below/above/does-not-fit, header with long ref and meta, title wrap to 2 rows, label chips clipped, body scroll bounds, truncated marker, hit testing for copy row, body link and open, relative time redraw; body sanitizing (an HTML comment from an issue template is hidden, `<b>raw</b>` shows as text, an image shows its alt text, an ESC/OSC sequence never reaches the output); a label color too dark for the `surface` token is lifted to at least 4.5 contrast (FR-016, FR-017)
- [ ] T019 [US1] Wire src/controller.ts: in `linkTooltipReady()` treat an http(s) link as `{link, fetched: true}` when `this.machines[0]` advertises `peek.fetch` and a pattern from its `peeks` matches (`url_pattern`, compiled once per pattern list) and `fetchedCard.geometry` fits; when the 150 ms delay ends call `peek.fetch {url, viewer}` on `this.machines[0]` (also for links in remote panes), keep one `fetchedCard.State`, ignore replies for other urls, call `peek.cancel` when the target changes or the tooltip cancels; `fetchedCard()` for compose returns the card for `phase === "card"`, and `linkCard()` returns the plain card with `loading` or `note` (localized error text) otherwise; in `linkMouse()` handle wheel over the card (scroll, swallow sideways), press/release on the copy row (`copy-link`), on a body link (`openLink(href, this.machine)` if http/https) and elsewhere (`openLink(card.open ?? link.uri, this.machine)`); include the card in `linkHoverContains`
- [ ] T020 [US1] Wire src/render.ts: `Ui.fetched_card: {rect, draw} | null` (default null), add it to the `on_*` pointer tests that suppress pane link underline and sidebar hover, set the hand cursor over it, draw it after the link card in the same z-order slot with `cover(rect)` and hidden cursor
- [ ] T021 [US1] Add controller flow tests in src/controller.test.ts with a fake first machine answering `peek.fetch`: matching link → loading row → card; non-matching link → plain card with no RPC; error → note; none → plain card; wheel scrolls; click body opens `card.open`; click body link opens that link; non-http `open` falls back to the hovered link; copy row copies; moving to another link cancels and never shows the first card; remote pane link still asks `machines[0]`; daemon without capability → plain card; second hover of a link whose reply is cached in the daemon shows the card with no loading row (SC-002); a rejected `peek.fetch` RPC (connection lost) leaves no stuck loading row
- [ ] T022 [US1] Add localized strings via `i18n.t` in src/fetched_card.ts and src/controller.ts ("Fetching…", " click to open · scroll ", "continued in the browser", and one note per ErrorKind such as "Couldn't fetch: not signed in", "Couldn't fetch: timed out"); run `bun run i18n extract`, translate in locales/zh.json, locales/ja.json, locales/ko.json, locales/ru.json, run `bun run i18n generate` to update src/i18n.generated.ts
- [ ] T023 [P] [US1] Create examples/tricks/github-fetch/trick.toml (`version = 1`, `id = "github-fetch"`, description, `entry = "main.ts"`) and examples/tricks/github-fetch/main.ts registering `https://github.com/:owner/:repo/issues/:number`, `.../pull/:number`, `.../pull/:number/files`, `.../pull/:number/commits` in a single `on("peek:link", {match: [...]}, cb)` call (one Fetch, so the runner's per-Fetch slot keeps it to one `gh` process at a time, FR-023); run `gh issue view N -R owner/repo --json title,state,stateReason,author,labels,body,comments,updatedAt` or `gh pr view N -R owner/repo --json title,state,isDraft,author,labels,body,comments,updatedAt,headRefName,baseRefName,additions,deletions,changedFiles,reviewDecision,statusCheckRollup` with `Bun.spawn` and the callback's `signal`; build ref `owner/repo#N`, badge Open/Draft/Merged/Closed with `terminal.green`/`muted`/`terminal.magenta`/`terminal.red`, meta `@author` and "N comments", `updated`, facts `head → base`, `+A −D`, `N files`, review and combined checks state, labels with `#color`; leave `open` unset so a click opens the URL as written (query and fragment kept); map missing `gh` to `unavailable`, auth errors to `not-signed-in`, 404 to `not-found`, 403 to `no-permission`, never forwarding stderr; tests/tricks.test.ts copies all of examples/tricks into its trick root, so update the example count in `test_examples_draw_account_colors_flair_attention_and_durable_completions` (`assertEqual(list.tricks.length, 5)`) for each new example
- [ ] T024 [US1] Create tools/sandboxes/fetch.ts world: seed `demo-fetch` (code trick under `$HOME/.config/corgi/tricks/demo-fetch`) answering `https://example.test/issues/:id` from canned data for `1`, `long` (60 KiB body), `slow` (2 s), `hang` (ignores the signal for 7 s), `auth` (`not-signed-in`), and `https://example.test/:other` returning null; also copy examples/tricks/github-fetch; open a "links" tab that prints all quickstart.md links (plain text and OSC 8, like tools/sandboxes/clicks.ts); tools/sandbox.ts discovers worlds from the tools/sandboxes directory, so no registration is needed

**Checkpoint**: MVP. GitHub and sandbox links show fetched cards; failures fall back cleanly.

## Phase 4: User Story 2 - GitLab merge requests, including self-hosted (P2)

**Goal**: the GitLab example fills the same card for gitlab.com and self-hosted hosts without contacting unknown hosts.

**Independent Test**: quickstart.md "Real backends" steps 3 and 4 with GitLab links.

- [ ] T025 [P] [US2] Create examples/tricks/gitlab-fetch/trick.toml and examples/tricks/gitlab-fetch/main.ts registering `https://*/:project+/-/merge_requests/:iid`, `.../-/merge_requests/:iid/diffs`, `https://*/:project+/-/issues/:iid` in a single `on("peek:link", ...)` call (one Fetch, one `glab` process at a time, FR-024), leaving `open` unset; first run `glab config get token --host HOST` (no network) and answer `{error: "not-signed-in"}` when empty; then `glab api --hostname HOST projects/<url-encoded project>/merge_requests/IID` (plus `/approvals`) or `/issues/IID`; ref `project!IID` / `project#IID`, badge Open/Draft/Merged/Closed, meta author and "N comments", `updated`, facts `source → target`, `+A −D` from `changes_count`/diff stats where available, approvals and pipeline status, labels; error mapping as in T023
- [ ] T026 [US2] Add a small pure helper test for the GitLab example's URL-to-API mapping and host check (nested subgroups, port in host, encoded project path) in examples/tricks/gitlab-fetch/main.test.ts (run with `bun test examples/tricks/gitlab-fetch`; `bun test src` does not reach it), assert that an unconfigured host answers `not-signed-in` without spawning `glab api`, and copy gitlab-fetch in tools/sandboxes/fetch.ts

## Phase 5: User Story 3 - Write a Fetch for another system (P3)

**Goal**: plugin authors can write Fetches in code or as raw programs from the docs alone.

**Independent Test**: following docs/tricks.md only, a raw probe and a code trick answer a test pattern (tests/tricks.test.ts).

- [ ] T027 [US3] Add an integration case to tests/tricks.test.ts: a raw `probe` program sends `peek.define`, answers `peek.request` with a card, and the viewer shows its title after a pointer rest (send the SGR hover report `\x1b[<35;X;YM` to the viewer PTY and wait for the text, as tests/links.test.ts does for the link card); a second case answers `none` and checks the plain card; a third ignores the request and checks the "timed out" note while `corgi tricks list` still shows the trick running
- [ ] T028 [US3] Document Fetches in docs/tricks.md: new "Link cards (Fetches)" section after "Drawing hooks" (API, patterns and ordering, card fields and limits from data-model.md, error kinds, lifecycle with deadline/cancel/grace, cache, where it runs, credentials and the limited environment with `GH_TOKEN`/`GITLAB_TOKEN` guidance), a worked Jira example (`https://*.atlassian.net/browse/:key`, token read from a file) kept under 60 lines (SC-005), the GitHub/GitLab examples in "More examples", and `peek.define`/`peek.remove`/`peek.reply`/`peek.request`/`peek.cancel` rows in the "Raw JSONL" tables
- [ ] T029 [P] [US3] Add a "Link cards" section to assets/corgi-tricks-skill.md with a minimal Fetch, the card fields, and how to verify with the `fetch` sandbox

## Phase 6: Polish & Cross-Cutting

- [ ] T030 Run `bun format.ts`, `bun typecheck.ts` (includes the i18n check), `bun test src` and `bun test examples/tricks`; fix failures
- [ ] T031 Run `bun build.ts --test` and `bun integration.ts tricks` (rerun with `--jobs 1` if flaky); fix failures
- [ ] T032 Walk through quickstart.md "Sandbox" with `./go.ts --sandbox fetch` (or `bun tools/ui_driver.ts` scripted hover/scroll/click) and record results under Notes; check SC-007 by sweeping across the links and confirming `demo-fetch` keeps running
- [ ] T033 Walk through quickstart.md "Real backends" where `gh`/`glab` sign-ins are available (manual; record "not run" under Notes otherwise): time 10 hovers of a github.com pull request after one warm-up `gh` call and confirm at least 9 fill within 1.5 s (SC-001); compare five GitHub and five GitLab items against their web page headers (SC-006); hover a MR on a host `glab` doesn't know and confirm "not signed in"

## Dependencies & Execution Order

- Phase 1 → Phase 2 → Phase 3 (MVP) → Phases 4 and 5 (independent of each other) → Phase 6.
- Within Phase 2: T002/T003 and T004/T005 in parallel; T006 before T007, T009, T010; T004 before T010; T007 before T008, T009, T012; T009 before T012; T012 before T013, T014.
- Within Phase 3: T015, T016, T023 in parallel; T017 before T018, T019; T002, T014, T016 before T019; T019 before T020, T021, T022; T024 after T023.
- US2 needs only Phase 2 and the Phase 3 viewer (T017 to T020); US3 needs Phase 2 and T019/T020.

## Parallel Examples

- Phase 2: `T002 + T004` (different new files), then `T003 + T005`.
- Phase 3: `T015 + T016 + T023`.
- Phases 4 and 5: `T025 + T028 + T029`.

## Implementation Strategy

MVP is Phases 1 to 3: the pipeline plus the GitHub card and the sandbox. Then GitLab (Phase 4) and the plugin-author material (Phase 5), then the full verification pass. One logical change: commit as a single `tricks: ...` commit at the end per AGENTS.md, unless review asks for a split.

## Notes

(filled in during implementation)
