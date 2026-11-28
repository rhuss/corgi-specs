# Quickstart: Pane Click Selection

## Automated

```bash
bun build.ts                      # native + TS
bun typecheck.ts                  # types and formatting
bun test src                      # unit: click series, link deferral, protocol
bun build.ts --test
bun integration.ts selection links  # --jobs 1 if flaky
```

Expected: all green. `tests/links.test.ts` plain-click case opens the link only after `viewer.advance(0.3)`.

## Manual (the fork trial the maintainer asked for)

Run `./go.ts --temp`, open a shell pane, and compare each step against the same text in Ghostty.

1. `printf 'open src/pane/terminal.ts now\nerror at terminal.ts:42:7\nserve localhost:8080\nedit src/a.ts.\n'`. Double-click each token. Clipboard: `src/pane/terminal.ts`, `terminal.ts:42:7`, `localhost:8080`, `src/a.ts`. The "copied" toast shows each time; the highlight stays until the next click or key.
2. `printf 'https://en.wikipedia.org/wiki/Foo_(bar)\n'`. Single-click: browser opens after a short delay. Double-click: no browser, clipboard holds the full URL.
3. Print a path longer than the pane width so it wraps. Double-click its second half: the whole path is copied without a line break.
4. With shell integration (OSC 133) on, run `ls -la` and triple-click the command: clipboard holds `ls -la`. Triple-click a long wrapped output line: the full line is copied.
5. Open `vim` (mouse on) or `htop`. Double-click: the app gets the clicks, nothing copied. Shift+double-click a word: copied.
6. Double-click `beta` in `alpha beta gamma delta`, keep the button down and drag to the middle of `delta`: `beta gamma delta` is copied on release.
7. In an agent pane with a running spinner, double-click a word 10 times: all 10 copy.
8. Double-click a word, then let output scroll the pane: the highlight disappears when the word moves; until then it stays.
9. Known limit: a URL that wraps across the top or bottom edge of the view is cut at the edge.

Keep the build as your daily driver for at least 5 working days and note any lost clicks in mouse-aware apps or unwanted link opens (SC-008).
