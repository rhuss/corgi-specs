# Quickstart: validating Fetches

## Automated

```sh
bun typecheck.ts
bun test src/url_pattern.test.ts src/peeks.test.ts src/trick_runner.test.ts src/fetched_card.test.ts src/prompt_markdown.test.ts src/link_tooltip.test.ts src/controller.test.ts
bun test src
bun build.ts --test && bun integration.ts tricks
```

Expected: all pass; `tricks` includes a raw program answering `peek.request` with a card that a viewer draws.

## Sandbox (no network)

```sh
./go.ts --sandbox fetch
```

The world installs `demo-fetch` and prints links in the "links" tab. Rest the pointer on each:

| Link | Expected |
|---|---|
| `https://example.test/issues/1` | filled card with badge, meta, labels, rendered body |
| `https://example.test/issues/long` | body scrolls with the wheel, ends with "continued in the browser" |
| `https://example.test/issues/slow` | "Fetching…" for about 2 s, then the card |
| `https://example.test/issues/hang` | "Fetching…", then after 5 s the plain card with "timed out"; the trick is still running (`corgi tricks list`) |
| `https://example.test/issues/auth` | plain card with "Couldn't fetch: not signed in" |
| `https://example.test/other` | plain card, no note ("not mine") |
| `https://example.org/x` | plain card immediately (no pattern) |

Then: hover `issues/1` again (no loading state); click the body (opens the browser); click a link inside the body (opens that link); use the copy row; sweep the pointer over all links quickly and check `corgi tricks list` shows `demo-fetch` running.

## Real backends

1. `gh auth status` and `glab auth status` succeed.
2. Copy `examples/tricks/github-fetch` and `examples/tricks/gitlab-fetch` into `${XDG_CONFIG_HOME:-$HOME/.config}/corgi/tricks/`, then `corgi tricks reload`.
3. In a pane: `echo https://github.com/tals/corgi/pull/224 https://github.com/tals/corgi/issues/225` and a GitLab MR URL; hover each and compare with the web page (SC-006).
4. Hover a MR link on a host `glab` doesn't know: "not signed in", and no request leaves the machine.
