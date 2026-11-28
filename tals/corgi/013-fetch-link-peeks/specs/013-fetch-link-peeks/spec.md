# Feature Specification: Fetches, plugin peek cards for links

**Feature Branch**: `013-fetch-link-peeks`

**Created**: 2026-11-25

**Status**: Draft

**Input**: Brainstorm `corgi-specs/brainstorm/18-fetch-link-peeks.md`, upstream discussion https://github.com/tals/corgi/issues/225. Hovering a link to another system (GitHub issue or PR, GitLab merge request or issue, Jira, Google Docs) shows a card that summarizes the item, filled by a plugin ("Fetch") that a trick registers for the URLs it knows.

## Context

Corgi already shows a card when the pointer rests on something in a pane: a file's lines for a file name (the file peek) and a picture for an image link (the link card). Any other link gets the plain link card, which only offers "Copy link". This feature adds a third kind of card, the **fetched card**, whose content comes from a trick that registered itself for matching URLs. Corgi owns how every fetched card looks and behaves. The trick only supplies data.

Terms used below:
- **Fetch**: a trick's registration for a set of URL patterns, plus the callback that turns a matching URL into card data.
- **Fetched card**: the card Corgi draws from that data.
- **Plain link card**: today's link card with "Copy link" (and a thumbnail for local images).

## Clarifications

### Session 2026-11-25

- Q: When two Fetches match the same URL, which one is asked first? → A: Tricks in order of their manifest id (alphabetical), and within one trick in registration order; a "not mine" answer passes to the next.
- Q: What are the size limits for card data? → A: Reference and title up to 256 characters each, badge text up to 24, up to 4 header metadata items and 6 facts of up to 80 characters each, up to 12 labels of up to 40 characters, a body of up to 48 KiB (longer bodies are truncated with a "continued in the browser" line before the reply is sent), and one reply of up to 64 KiB in total, which is Tricks' existing per-message limit.
- Q: Which links can a Fetch match? → A: Every link the plain link card handles today, both links that programs mark explicitly and URLs detected in plain text, limited to `http` and `https` addresses.
- Q: Where are Fetch failures reported besides the card note? → A: An exception or invalid card data from a Fetch is written to the server log once per distinct failure per trick and does not stop the trick. Each peek has its own five-second deadline: when it passes, the peek is cancelled and the card shows "timed out", and the trick keeps running.

### Session 2026-11-25 (spec review)

- Q: What happens to the trick when a peek runs past its deadline? → A: Only that peek is cancelled; the trick keeps running. The trick is stopped only by the resource watchdog, or when a cancelled callback is still running after a grace period.
- Q: How is the 64 KiB per-message limit of Tricks respected? → A: Replies are capped at 64 KiB and bodies at 48 KiB; the code runtime truncates the body before sending.
- Q: How do peeks share a trick's single callback queue? → A: Cancelled peeks still waiting are dropped, at most one peek per Fetch runs at a time, peeks run alongside event callbacks, and peeks don't count toward the event queue limits.
- Q: When does the fetch start? → A: When the hover delay ends (150 ms), not when it starts, to keep CLI processes within the trick's resource budget; the cache covers repeated hovers.
- Q: May the GitLab Fetch contact any host a URL names? → A: No. For hosts the GitLab CLI is not configured for, it answers "not signed in" without any network request.
- Q: What does a click on a link inside the description open? → A: That link; a click anywhere else in the body opens the item.
- Q: Do sub-paths like `/pull/224/files` match? → A: Only if a Fetch registers them; the bundled examples register their common sub-paths explicitly.
- Q: Where does the card cache live? → A: In the daemon that runs the tricks, shared by all viewers attached to it.
- Q: How is "last updated" kept fresh in a cached card? → A: Card data has an optional timestamp, which Corgi formats as a relative time each time it draws the card.
- Q: Do Fetches get credential environment variables such as `GH_TOKEN`? → A: No; tricks keep their limited environment, and the guide documents that sign-ins through environment variables need a `CORGI_` variable or the CLI's own config.
- Q: Which addresses may a card's click open? → A: Only `http` and `https` addresses; any other address from a Fetch is ignored and the click opens the hovered link.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Peek at a GitHub issue or pull request (Priority: P1)

A developer reads an agent's output that mentions `https://github.com/tals/corgi/pull/224`. They rest the pointer on the link. Within a moment, a card opens under it showing `tals/corgi#224`, a colored state badge ("Open", "Draft", "Merged" or "Closed"), the author, when it was last updated, the title, its labels, and for a pull request the branches, the size of the change, the review state and the checks state. Below that, the description is rendered as formatted text and can be scrolled with the wheel. A click opens the pull request in the browser. Copying the link still works from the card.

**Why this priority**: GitHub links are the most common links in agent output for this audience, and this story alone proves the whole pipeline (registration, matching, fetching, drawing, caching, fallback).

**Independent Test**: Install the bundled GitHub Fetch, sign in to the GitHub command line tool, hover an issue link and a pull request link in a pane, and compare the card against the item on github.com.

**Acceptance Scenarios**:

1. **Given** the GitHub Fetch is installed and the user is signed in to the GitHub CLI, **When** the pointer rests on a link to an open issue, **Then** a fetched card opens with the reference, an "Open" badge, the author, the update time, the title, the labels in their colors, the comment count, and the rendered description.
2. **Given** the same setup, **When** the pointer rests on a link to a merged pull request, **Then** the badge reads "Merged", and a facts line shows the head and base branches, the lines added and removed with the number of files, the review state, and the combined checks state.
3. **Given** a fetched card is open with a description longer than the card, **When** the user turns the wheel over it, **Then** the description scrolls, and the card indicates that there is more to read.
4. **Given** a fetched card is open, **When** the user clicks its body, **Then** the item opens in the default browser, as clicking the link itself would.
5. **Given** a fetched card is open, **When** the user activates the card's copy row, **Then** the link is copied and the row confirms it, as on the plain link card.
6. **Given** the card for a link was shown less than its cache lifetime ago, **When** the pointer rests on the same link again, **Then** the filled card appears without a loading state.

---

### User Story 2 - Peek at a GitLab merge request, including self-hosted GitLab (Priority: P2)

A developer working with a company GitLab instance hovers `https://gitlab.example.com/group/sub/project/-/merge_requests/42`. The bundled GitLab Fetch fills the same kind of card: reference `group/sub/project!42`, state badge, author, labels, branches, change size, approvals and pipeline state, and the rendered description.

**Why this priority**: The user explicitly needs merge requests, and self-hosted GitLab proves that patterns can match any host.

**Independent Test**: Install the bundled GitLab Fetch, sign in to the GitLab CLI for a gitlab.com project and for a self-hosted instance, and hover a merge request and an issue link from each.

**Acceptance Scenarios**:

1. **Given** the GitLab Fetch is installed and the GitLab CLI is signed in to the link's host, **When** the pointer rests on a merge request link on that host, **Then** a fetched card opens with the merge request's details, laid out like the GitHub card.
2. **Given** a project nested in subgroups, **When** the user hovers its merge request link, **Then** the reference shows the full project path.
3. **Given** the GitLab CLI is not signed in to the link's host, **When** the user hovers the link, **Then** the plain link card is shown with a short note that the item could not be fetched.

---

### User Story 3 - Write a Fetch for another system (Priority: P3)

A developer wants Jira tickets in their agent output to show a card. They write a small trick that registers for `https://*.atlassian.net/browse/:key`, reads a token from a file of their own, calls the Jira API, and returns the ticket's key, status, assignee, priority, title and description as card data. After saving the file, hovering a Jira link shows the card. They never touch Corgi's code or draw anything themselves.

**Why this priority**: This is what turns a GitHub feature into a plugin point, but the first two stories already deliver user value without it being documented.

**Independent Test**: Following only the Tricks guide, write a Fetch for a test URL scheme served by a local stub, save it, and hover a matching link.

**Acceptance Scenarios**:

1. **Given** a trick that registers a Fetch for a URL pattern, **When** the trick is saved and reloads, **Then** links matching the pattern get a fetched card, and links that don't match are unchanged.
2. **Given** a Fetch callback that returns "not mine" for a matching URL, **When** the user hovers it, **Then** the plain link card is shown with no note.
3. **Given** a trick written as a raw line-based program in another language, **When** it answers a peek request with card data, **Then** the card is drawn the same way as for a JavaScript trick.
4. **Given** a Fetch is disabled or its trick fails or is removed, **When** the user hovers a link it matched, **Then** the plain link card is shown, and no stale card from that Fetch appears.

---

### Edge Cases

- **Slow backend**: the card shows a loading state with the copy row usable. If no data arrives within the peek's five-second deadline, the peek is cancelled, the card falls back to the plain link card with a "timed out" note, and the trick keeps running.
- **Pointer sweeps across many links**: peeks for links the pointer already left are dropped before they run, so a sweep never queues a backlog or stops the trick.
- **GitLab link on an unknown host**: the GitLab Fetch answers "not signed in" without contacting the host, so hovering a link can't be used to make the user's machine call an arbitrary server.
- **Link inside the description**: a click on it opens that link; a click elsewhere in the body opens the item.
- **Pointer leaves early**: the fetch in progress is cancelled. A later hover of the same link starts a new fetch unless a cached card exists.
- **Pointer moves from one fetched link to another**: the first fetch is cancelled and the card follows the new link; the first card's data never appears under the second link.
- **Fetch returns an error** (not signed in, item not found, no permission, network down): plain link card with a short, single-line note such as "Couldn't fetch: not signed in". The note never contains a token or the full error output.
- **Two Fetches match the same URL**: one is chosen deterministically, and if it answers "not mine" the next one is asked.
- **URL with query or fragment** (for example `#issuecomment-123` or `?w=1`): still matches the item's pattern; the click opens the URL as it was written.
- **Very long description**: the card body is capped; beyond the cap, the body ends with a line saying the rest is in the browser.
- **Images, HTML or tables in the description**: images are shown as their alt text or a placeholder, raw HTML is shown as text without being interpreted, and unsupported structure degrades to readable text.
- **Label colors with poor contrast** against the card background: colors are adjusted to stay legible on light and dark themes.
- **Small terminal**: when the fetched card doesn't fit, the plain link card is used, as the file peek and thumbnails already do.
- **Link in a pane on an SSH machine**: the Fetch runs where the viewer's own tricks run (the daemon the viewer attached to first), so the local sign-ins are used.
- **Image link that also matches a Fetch**: a local image keeps its picture card; Fetches apply to remote URLs.
- **Fetch callback returns malformed data**: invalid fields are dropped or the card falls back to the plain link card; the viewer never crashes and the trick's failure is reported where other trick failures are.

## Requirements *(mandatory)*

### Functional Requirements

**Registration and matching**

- **FR-001**: A trick MUST be able to register a Fetch with one or more URL patterns and a callback, both from the code API and from the raw line-based protocol.
- **FR-002**: URL patterns MUST support named parts (such as owner, repository, number), a wildcard host for self-hosted servers, and a multi-segment part for nested project paths. Matching MUST compare the scheme and host case-insensitively, accept an explicit port where the pattern's host is a wildcard, ignore a trailing slash, and ignore the query and fragment. The callback MUST receive the matched URL as written and its named parts.
- **FR-003**: Viewers MUST know which links have a Fetch without asking the trick at hover time, so a link with no matching pattern gets the plain link card with no added delay. Fetches apply to every `http` or `https` link the plain link card handles, whether a program marked it as a link or it was detected in plain text.
- **FR-004**: When several Fetches match a URL, they MUST be asked in order of their trick's manifest id (alphabetical), and within one trick in registration order. A "not mine" answer MUST pass the URL to the next match.
- **FR-005**: Disabling, failing, removing or reloading a trick MUST withdraw or replace its patterns and discard its cached cards.

**Fetching lifecycle**

- **FR-006**: The fetch MUST start when the hover delay ends and the card opens; a cached card MUST be used instead when one exists.
- **FR-007**: The callback MUST receive a cancellation signal that fires when the pointer leaves the link or moves to another one.
- **FR-008**: Each peek MUST have its own five-second deadline. When it passes, Corgi MUST fire the cancellation signal, show the plain link card with a "timed out" note, and keep the trick running. The trick MAY be stopped only by the resource watchdog, or when a cancelled callback is still running after a documented grace period.
- **FR-030**: Peeks MUST NOT block or be blocked by a trick's event callbacks, and MUST NOT count toward the event queue limits. At most one peek per Fetch runs at a time; a peek whose link the pointer has left MUST be dropped before it runs.
- **FR-009**: While a fetch is running, the card MUST show a loading state, and its copy row MUST work.
- **FR-010**: A "not mine" answer MUST show the plain link card without a note. An error MUST show the plain link card with a single-line note derived from the error kind, never raw error text from external tools. A Fetch reports one of these error kinds: not signed in, not found, no permission, or unavailable (network down or required tool missing). Corgi adds two of its own: timed out, and failed (an exception or invalid card data). Notes are Corgi's own localized strings.

**Card content and behavior**

- **FR-011**: Card data MUST support: a short reference, a title, a state badge with text and color, a few header metadata items, a few fact items, labels with colors, a block of formatted text (the body), the address a click opens, a cache lifetime, and an optional "updated" timestamp that Corgi formats as a relative time each time it draws the card. At least one of the reference or the title is required; every other field is optional. Counts and sizes follow FR-018.
- **FR-012**: Corgi MUST draw every fetched card itself, in one shared layout derived from the file peek (header row, body, hint row), so cards from different Fetches look alike. Tricks MUST NOT draw fetched cards.
- **FR-013**: The body MUST render headings, emphasis, inline code, code blocks, lists, quotes and links as formatted terminal text, and MUST be scrollable with the wheel.
- **FR-014**: A click on the card body MUST open the card's address (by default, the hovered link) the same way clicking a link does today. Only `http` and `https` addresses from a Fetch are accepted; any other address is ignored and the hovered link opens instead. A click on a link inside the rendered body MUST open that link instead, under the same `http`/`https` rule.
- **FR-015**: The card MUST keep a copy row that copies the hovered link, with the same confirmation as the plain link card.
- **FR-016**: Colors given by a Fetch MUST accept the same color names Tricks already accept (theme tokens, terminal hues, brand names) and hex values, and MUST be adjusted for legibility on the card background.
- **FR-017**: Text from a Fetch MUST be sanitized: terminal control sequences MUST NOT reach the screen, HTML comments in the body MUST be hidden (as Corgi's reply Markdown already does, which keeps issue and pull request templates out of the card), and other raw HTML MUST be shown as text.
- **FR-018**: Card data MUST respect these documented limits (characters are Unicode code points; KiB sizes are UTF-8 bytes): reference and title up to 256 characters each, badge text up to 24, up to 4 header metadata items and up to 6 facts of up to 80 characters each, up to 12 labels of up to 40 characters, a body of up to 48 KiB, and a reply of up to 64 KiB in total (Tricks' existing per-message limit, which this feature does not raise). Fields over their limit MUST be shortened, extra items dropped, and a body over its limit truncated with a visible "continued in the browser" line rather than rejected; the code runtime MUST truncate the body before sending so a long description never exceeds the message limit. For code tricks, a reply that still exceeds the total limit after truncation MUST be sent as a failed peek, not as a trick failure. Raw programs MUST keep their replies within the message limit themselves; an oversize line is handled like any other oversize trick message.
- **FR-028**: An exception or invalid card data from a Fetch MUST be written to the server log once per distinct failure per trick, without stopping the trick. Tricks' resource watchdog (memory, CPU, process count) applies to Fetches as to the rest of the trick.

**Caching**

- **FR-019**: Corgi MUST cache a fetched card per URL (ignoring the fragment) for the lifetime the Fetch gave, within a documented default and maximum. The cache lives in the daemon that runs the tricks and is shared by all viewers attached to it. Errors MUST NOT be cached beyond the retry delay.
- **FR-020**: A cached card MUST be shown without a loading state.

**Where it runs and credentials**

- **FR-021**: Fetches MUST run in the tricks of the daemon the viewer attached to first, including for links shown in panes on SSH machines.
- **FR-022**: Corgi MUST NOT store, prompt for, or pass credentials for Fetches. Each Fetch finds its own credentials. Tricks keep their limited environment (`CORGI_` and basic variables); Fetches get no wider one. The guide MUST explain this, and that sign-ins through variables such as `GH_TOKEN` or `GITLAB_TOKEN` need a `CORGI_` variable or the CLI's own keyring or config file.

**Bundled Fetches and documentation**

- **FR-023**: Corgi MUST ship a GitHub Fetch example covering issues and pull requests on github.com, using the user's GitHub CLI sign-in. It MUST register common sub-paths (such as `/pull/N/files` and `/pull/N/commits`) explicitly, and run at most one CLI process at a time.
- **FR-024**: Corgi MUST ship a GitLab Fetch example covering merge requests and issues on gitlab.com and self-hosted hosts, using the user's GitLab CLI sign-in. It MUST register common sub-paths (such as `/-/merge_requests/N/diffs`) explicitly, and run at most one CLI process at a time. For a host the GitLab CLI is not configured for, it MUST answer "not signed in" without making any network request.
- **FR-025**: Both examples MUST degrade to the plain link card with a note when their CLI is missing ("unavailable") or not signed in for the link's host ("not signed in").
- **FR-026**: The Tricks guide and the bundled authoring instructions (`corgi --skill tricks`) MUST document the Fetch API, the card data, limits, ordering, caching and credentials, with a Jira Fetch as a worked example.
- **FR-027**: The tricks sandbox MUST let a developer try fetched cards without network access or real sign-ins.

**Compatibility**

- **FR-029**: New viewer and daemon operations for Fetches MUST be capability-advertised, as Tricks' existing viewer additions are. A viewer or daemon without the capability MUST keep showing the plain link card, and no existing protocol version changes for this feature alone.

### Key Entities

- **Fetch registration**: belongs to one trick; holds URL patterns and a callback; ordered among other registrations.
- **Peek request**: one hover of one link; carries the URL, the named parts that matched, and a cancellation signal; answered by card data, "not mine", or an error.
- **Card data**: reference, title, badge, header metadata, facts, labels, body, open address, cache lifetime, optional updated timestamp; validated and sanitized before drawing.
- **Cached card**: card data for one URL from one Fetch, with its expiry; held by the daemon and shared by its viewers; discarded when the Fetch changes.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For a GitHub issue or pull request, on a connection where a `gh api` round trip to github.com takes under 500 ms and after the GitHub CLI has run once, the filled card appears within 1.5 seconds of the pointer coming to rest in at least 9 of 10 hovers.
- **SC-002**: Hovering a link again within its cache lifetime shows the filled card at the normal hover delay, with no loading state, every time.
- **SC-003**: Links with no matching Fetch show the plain link card with no added delay compared to before this feature.
- **SC-004**: A Fetch that hangs, fails or returns garbage never leaves the user without the plain link card for more than the five-second deadline, never crashes or freezes the viewer, and never stops the trick on its own.
- **SC-007**: Sweeping the pointer across 50 matching links in a row never stops the trick and leaves no more than one CLI process per Fetch running.
- **SC-005**: A developer can write a working Fetch for a new system from the guide alone in under 60 lines of code, without changing Corgi.
- **SC-006**: The GitHub and GitLab cards show the same facts the item's web page shows in its header (state, author, labels, branches, change size, review and checks state), checked against at least five real items each.

## Assumptions

- This builds on Tricks (tals/corgi#74) and is stacked on it. The upstream discussion (#225) may still move Fetches into an API of their own; the card model and behavior in this spec hold either way.
- The bundled GitHub and GitLab Fetches ship as examples next to the existing example tricks and are installed the same way. They are not installed automatically, because they run the user's CLIs. Whether one should be installed automatically is left to the maintainer.
- The hover delay is the one the link card uses (150 ms after #224).
- Comments are shown as a count in the header metadata, not as content. Card actions (such as a future "Summarize") are out of scope, but the card data stays extensible so they can be added.
- The file peek stays as it is and does not become a Fetch.
- Images in descriptions are not downloaded or shown.
- Default cache lifetime is five minutes; the maximum is one hour; a failed fetch is retried on the next hover after 30 seconds.
- Jira and Google Docs Fetches are documentation examples only, not shipped.
