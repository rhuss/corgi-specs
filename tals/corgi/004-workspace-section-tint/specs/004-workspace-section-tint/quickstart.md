# Quickstart: Validate Workspace Section Tint

## Automated

```sh
bun test src/preferences.test.ts src/corgi_setup.test.ts src/sidebar.test.ts src/palette.test.ts src/controller.test.ts
bun typecheck.ts
bun test src
```

Expected: all pass. The tint tests cover SC-001 (value 0 matches today's output), SC-002 (direction on dark and light palettes), SC-003 (distance ordering at 100) and the hover color.

## By hand (sandbox)

```sh
./go.ts --sandbox sidebar
```

1. The intro lists the steps. Four workspaces fill the section: one active, `web` with a port, and the readings row shown. Agents below are working, blocked and done.
2. Open setup, then Visual flourishes. Move the cursor to **Workspace tint** and press → a few times. The workspace section lightens (on a dark terminal) while the agents keep their background.
3. Press End. Hover a non-active workspace: it sits between the section and the active row's tint.
4. Press Home. The slider reads Off and the sidebar looks as before, apart from the hover.
5. Quit and run `./go.ts --sandbox sidebar` again. The value you left is still set.

Light background: run the same steps in a terminal profile with a light background. The section darkens.

## Screenshots

```sh
bun tools/ghostty_screenshot.ts --sandbox sidebar -o /tmp/sidebar-tint.png
```
