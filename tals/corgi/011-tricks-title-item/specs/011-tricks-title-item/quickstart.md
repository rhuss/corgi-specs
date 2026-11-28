# Quickstart: validate title items

## Unit tests

```sh
bun test src/tricks.test.ts src/trick_runner.test.ts src/sidebar.test.ts src/render.test.ts src/controller.test.ts
bun test src
bun typecheck.ts
```

Expected: new cases for validation (width, `TitleExists`, error names), host ordering, view-level action helpers, sidebar layout sweeps (widths up to 60, 0/1/2 items, with/without scope, framed), hit testing, press routing without machine switch; all pass with the rest of the suite.

## By hand in the tricks sandbox

```sh
./go.ts --sandbox tricks
```

1. In the sandbox's Tricks folder, add `title-demo/trick.toml` (`version = 1`, `id = "title-demo"`, `entry = "main.mjs"`) and `main.mjs`:

   ```js
   export async function register(on, corgi) {
     let on_ = await corgi.get("on", true);
     const draw = () =>
       corgi.draw("dot", {
         kind: "title",
         text: on_ ? "●" : "○",
         color: on_ ? corgi.palette.hot : corgi.palette.faint,
         press: async () => { on_ = !on_; await corgi.set("on", on_); draw(); },
       });
     draw();
   }
   ```

2. `corgi tricks reload`. Expected: `●` in red left of `[ + ]`.
3. Click it: it turns into a faint `○`; click again: back to `●`.
4. `prefix U`: the item is focused first (reverse video); Enter toggles it.
5. Narrow the sidebar: the title shortens to "work…", then the item disappears; `[ + ]` and `<` never move.
6. Disable the trick in Settings → Tricks: the item disappears and the row matches a build without the feature.
