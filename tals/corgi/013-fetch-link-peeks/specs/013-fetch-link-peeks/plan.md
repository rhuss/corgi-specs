# Implementation Plan: Fetches, plugin peek cards for links

**Branch**: `013-fetch-link-peeks` | **Date**: 2026-11-25 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `specs/013-fetch-link-peeks/spec.md`

## Summary

Tricks gain a `peek:link` hook. A trick registers URL patterns; the daemon compiles them, tells viewers the pattern list, and answers a viewer's `peek.fetch` by asking the matching Fetches in order over a new request/reply channel that bypasses the trick's event queue, with a per-peek 5 s deadline that cancels the peek but keeps the trick running. The daemon normalizes and caches the card; the viewer draws it as a file-peek-style card with a rendered, scrollable Markdown body, or falls back to the plain link card with a note. GitHub and GitLab Fetches ship as example tricks; a `fetch` sandbox world exercises every path without network access. Research: [research.md](research.md).

## Technical Context

**Language/Version**: TypeScript on Bun 1.4.4 (native layer untouched)
**Primary Dependencies**: none new; Bun's built-in `URLPattern`; existing `prompt_markdown`, `canvas`, `trick_style`, `palette`
**Storage**: in-memory only (daemon cache, 256 entries LRU)
**Testing**: `bun test src` (unit), `bun integration.ts tricks` (integration), `bun typecheck.ts` (types, format, i18n check)
**Target Platform**: macOS and Linux viewers and daemons, local and SSH machines
**Project Type**: terminal application (daemon + viewer + CLI) with a plugin runtime
**Performance Goals**: no added delay for non-matching links (pattern match is local); cached cards at the normal 150 ms hover delay; first fetch bounded by 5 s
**Constraints** (Global Constraints, copied from the spec): Tricks per-message 64 KiB; per-peek deadline 5 s; card limits per FR-018; cache default 5 min, max 1 h, error retry 30 s; hover delay 150 ms; `http`/`https` only; watchdog 128 MiB / 8 processes / 10% CPU; no protocol version bumps (capability-advertised additions only); all UI strings localized; colors from palette tokens
**Scale/Scope**: up to 16 tricks × 16 Fetches × 16 patterns; one hovered card per viewer

## Constitution Check

The project constitution is the unfilled template, so there are no ratified gates. AGENTS.md rules serve as the gate and are followed: one file per concern with tests beside it; closed sets as string unions parsed once (`ErrorKind`, peek message types in `tricks.ts`); wire values normalized once (`peeks.card()`); UI colors from palette tokens; i18n for every visible string; additive View field with refreshed `viewer.schema`/`protocol-requests.json` snapshots and, because `scripts/state_revision.ts` fingerprints the protocol and viewer schemas, a new state revision via `bun tools/state_revision.ts` (nothing new is saved in checkpoints or handoffs); only `serve`/`__handoff` log, once per distinct failure. Post-design re-check: no violations.

## Project Structure

### Documentation (this feature)

```text
specs/013-fetch-link-peeks/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── trick-api.md
│   └── card-ui.md
└── tasks.md            # created by /speckit-tasks
```

### Source Code (repository root)

```text
src/
├── url_pattern.ts            # NEW compile/match http(s) URLPatterns (case-insensitive host, wildcard-host ports, ignore search/hash/trailing slash)
├── peeks.ts                  # NEW daemon: Fetch registry, ordering, request lifecycle, deadline, fall-through, cache, Card/ErrorKind normalization
├── fetched_card.ts           # NEW viewer: card state, geometry, draw (Canvas chrome + Seg body), hit testing, wheel
├── tricks.ts                 # peek.define / peek.remove / peek.reply command parsing; peek.request / peek.cancel message types
├── trick_runner.ts           # on("peek:link", {match}, cb) overload; per-Fetch slots outside `jobs`; AbortSignal; grace; card truncation
├── trick_host.ts             # route peek.* commands to peeks.ts; send peek.request/cancel; withdraw Fetches in kill()
├── protocol.ts               # View.peeks?; peek.fetch / peek.cancel ops and capabilities
├── viewer_protocol.ts        # include peeks in View
├── server.ts                 # handle peek.fetch / peek.cancel
├── viewer.ts                 # keep the first machine's peeks list on machine.runtime
├── machine_connection.ts     # peek.fetch capability from hello; carry peeks in the synthesized View
├── machine_stream.ts         # include peeks in the frame's `seen` key
├── link_tooltip.ts           # Target.fetched, Card.note / Card.loading, geometry for note row
├── controller.ts             # choose fetched card, start/cancel requests, input (wheel, click, copy), compose
├── render.ts                 # Ui.fetched_card, hover suppression, draw order
├── prompt_markdown.ts        # Seg.href for non-reference links
└── *.test.ts                 # beside each module
examples/tricks/github-fetch/ # NEW trick.toml + main.ts
examples/tricks/gitlab-fetch/ # NEW trick.toml + main.ts
tools/sandboxes/fetch.ts      # NEW sandbox world with demo-fetch
docs/tricks.md                # new "Link cards (Fetches)" section, raw JSONL table rows, Jira example
assets/corgi-tricks-skill.md  # authoring section for Fetches
locales/*.json, src/i18n.generated.ts  # new strings
src/fixtures/viewer.schema    # View.peeks
src/fixtures/protocol-requests.json, src/fixtures/protocol.schema  # peek.fetch / peek.cancel samples
src/core_schema.test.ts       # pinned schema hashes
src/fixtures/state_revisions/, src/persist/  # new state revision from tools/state_revision.ts
tests/tricks.test.ts          # integration: raw probe answers peek.request; example count 5 → 7
```

**Structure Decision**: Single project; new behavior in three new modules (`url_pattern`, `peeks`, `fetched_card`) plus additive changes at existing seams identified in research R1 to R8.

## Phases

1. **Foundation**: `url_pattern.ts`; `tricks.ts` message vocabulary; `peeks.ts` normalization (`card()`, `errorKind()`), limits.
2. **Trick side**: runner overload and slots; host routing, deadline, grace, withdrawal on stop.
3. **Daemon ↔ viewer**: `View.peeks`, ops, capabilities, server handlers, cache and in-flight join; viewer/protocol schema snapshots and a state revision.
4. **Viewer**: `prompt_markdown` href; `fetched_card.ts`; link card note/loading; controller wiring; render integration; i18n.
5. **Examples, sandbox, docs**: GitHub and GitLab Fetches; `fetch` sandbox; guide and skill.
6. **Verification**: unit tests per module, controller flow tests, integration case, typecheck/format, sandbox walkthrough per quickstart.

## Complexity Tracking

| Addition | Why Needed | Simpler Alternative Rejected Because |
|---|---|---|
| Separate peek channel beside `jobs` | FR-008/FR-030: a slow fetch must not stop the trick or block metadata | Reusing `jobs` stops the trick on timeout and counts toward `SlowConsumer` |
| Daemon-side cache | FR-019: shared by viewers, invalidated with the trick | Viewer cache can't be invalidated on trick stop and duplicates work per viewer |
