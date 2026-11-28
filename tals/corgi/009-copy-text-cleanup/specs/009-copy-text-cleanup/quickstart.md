# Quickstart: validate copy cleanup

## Automated

```bash
bun test src/copy_cleanup.test.ts src/preferences.test.ts
bun test src
bun typecheck.ts
```

Expected: the corpus tests show every recorded command flattening to its one-line form (SC-001), no document flattening and YAML samples round-tripping (SC-002), and the benchmark test finishing a 200x60 snapshot under 2 ms (SC-004).

## Manual in Ghostty

1. `bun build.ts --no-native` (or a full build), then `./go.ts --temp`.
2. In a pane, print an indented wrapped command, e.g.
   `printf '  kubectl --kubeconfig ~/.kube/home-config -n web get pods \\\n    -o wide\n'`, and a nested YAML block indented by two spaces.
3. Plain-drag over the command, paste into a shell prompt: one line (US1).
4. Plain-drag over the YAML, paste into a file: valid YAML, no leading indent on top-level keys (US2).
5. Alt-drag and Ctrl-drag over the same text: pasted exactly as on screen (US3, SC-003). Note whether Ctrl-press arrives as a right-click (pane menu opens); if so, record it per SC-003.
6. Open setup, set "Copy cleanup" to "With modifier": plain drag is raw, Alt-drag is cleaned. Set "Off": both raw. A second viewer follows within a second (US4, SC-005).
7. In a pane running a mouse-aware app (e.g. `htop`), Shift+Alt-drag gives a raw copy and Shift-drag a cleaned one (FR-013a).
