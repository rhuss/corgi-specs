# Brainstorm: Fetches, plugin peek cards for links

**Date:** 2026-11-25
**Status:** active
**Issue:** pending (posting to tals/corgi blocked by a GitHub incident on 2026-11-25)

## Problem Framing

Corgi's peek shows what is behind a name in a pane: a file's lines (#189, #205, #224) or a picture for an image link. A link to another system, such as a GitHub issue or PR, a GitLab merge request, a Jira ticket or a Google Doc, only gets the plain link card with "Copy link". Hovering such a link should show a card that summarizes the item: its reference, title, state, a few facts, labels and the description rendered as Markdown, scrollable like a file peek.

It started as "a GitHub/GitLab peek" and widened into a plugin point, because every backend needs its own URL matching, API calls and credentials. GitHub and GitLab are the first providers, not the feature.

Success: hovering a GitHub/GitLab link opens a filled card about as fast as a file peek, and adding Jira or Google Docs means writing a small plugin, not changing Corgi.

Non-goals and anti-goals:
- No AI-written gist of the item. The rendered description is enough.
- Corgi stores no credentials, and there is no keychain or per-plugin settings form for now. Plugins find their own credentials (`gh auth token`, `glab`, `gcloud`, `~/.config/...`).
- Plugins don't draw. A card from one backend must look like its siblings, and layout stays in the viewer, as Tricks intends.
- A broken or slow plugin must never block the plain link card.

## Approaches Considered

### A: A peek hook in Tricks, GitHub and GitLab as bundled tricks (recommended)
A trick registers `on("peek:link", { match }, cb)` with URLPattern strings and returns a structured card. Corgi draws it in the peek layout, caches it by `ttl`, and falls back to the plain link card.
- Pros: one architecture from the start. Reuses Tricks' process supervision, reload, KV, palettes, settings toggle, and the "tricks of the daemon the viewer attached to first" rule from #198 (credentials stay local even for links in SSH panes).
- Cons: stacks on #74 (Tricks, unmerged), so it can't land before Tricks.

### B: Built-in GitHub/GitLab peek first, open it to Tricks later
Core provider interface shaped like A, with GitHub/GitLab built in, exposed as a Tricks hook once #74 lands.
- Pros: ships independently. GitHub links work with no trick enabled.
- Cons: two PRs, and the interface is designed before its real consumers exist.

### C: Tricks draw the whole card
Extend trick overlays to scrollable, full-Markdown cards.
- Pros: most freedom for plugins.
- Cons: against Tricks' rule that layout happens in the viewer and against its limits (12 lines, 512-byte spans, inline Markdown only). Cards from different plugins would look inconsistent.

### Dropped
- `gh`/`glab` only, no plugin point: solves the first ask, but every further backend would be core code.
- Unauthenticated public REST only: no private repos, 60 requests/hour.

## Decision

Leaning A, with B as the fallback if #74 stalls. The user chose to put the design to the maintainer first, through an upstream issue that proposes the API and asks whether it belongs in the Tricks API or should be an API of its own. Working name: **Fetches** (a corgi learns tricks, fetch comes first, and it fetches what is behind the link). Alternatives offered: **Sniffs**, **Treats** ("Tricks & Treats").

## Key Requirements

- URL-matched providers. Patterns are declared at registration as URLPattern strings (they cross the raw JSONL boundary as plain text). Hostname wildcards cover self-hosted GitLab (`https://*/:project+/-/merge_requests/:iid`). Viewers receive the patterns, so they know a link has a provider without a round trip.
- Structured card model, drawn by Corgi: `ref`, `title`, `badge {text, color}`, `meta` (header right), `facts` (PR branch, diff, checks), `labels {text, color}`, `body` (block Markdown, scrollable), `open` (click target), `ttl`.
- Lifecycle: the fetch starts with the hover delay, like the file peek's read. An `AbortSignal` fires when the pointer leaves. Five-second budget. A loading state shows until it returns.
- Fallback: `null` means "not mine" and gives the plain link card. An error or timeout gives the plain card with a short note.
- Cache per URL for `ttl`.
- Credentials are the plugin's job. Tricks inherit only `CORGI_*` and basic env vars, so an env token needs a `CORGI_` name or a file. (User decision: no keychain.)
- Bundled examples: GitHub issue/PR (`gh`), GitLab MR/issue (`glab`, self-hosted). Jira and Google Docs serve as design examples for the API.
- GitHub PR/GitLab MR card: state badge (open, draft, merged, closed), author, updated, labels, `head → base`, diff size, review and CI status, description. (My proposal, accepted in the issue draft.)
- Raw JSONL: `peek.request {id, url, params}` → `peek.reply {id, card|null}`.

## Open Questions

- Tricks hook or own API, and does the name fit? (Asked upstream.)
- Fetch-specific limits if it lives in Tricks (replies over 64 KiB for long descriptions, network wait vs the 5 s callback budget).
- Should the built-in file peek become a provider on the same pipeline?
- Card `actions` in the model from the start, to make room for a later "Summarize" action?
- Comments on the card: none, a count, or the latest few?
- Which Markdown renderer the card body uses (`prompt_markdown.ts` is the candidate) and how images in descriptions are handled.

## Follow-up Ideas

- **Summarize action on any peek.** A button on file, log and fetched peeks that asks a model for a gist of what the card shows. Separate from this feature (the user explicitly kept AI summaries out of the Fetch card).
