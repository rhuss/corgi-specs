# Research: Trick title-row items

All open questions from the spec are settled there. This file records the technical decisions the code forces.

## R1. Drawing shape: new `View` kind, action on the view

- **Decision**: Add `Title` to the `tricks.View` union: `{ kind: "title"; spans: Span[]; color?: Color; action?: string; slot?: string }`. Add view-level helpers `tricks.viewActions(view)` and `tricks.mapViewActions(view, map, slot)` that cover `content` trees for `decorate`/`overlay` and the top-level `action`/`slot` for `title`.
- **Rationale**: A title item is one line of spans with one optional press, so a full `content` tree would invite layouts the spec forbids (FR-002). Putting `action` on the view keeps validation trivial. Every place that today calls `tricks.actions(view.content)` or `tricks.mapActions(view.content, …)` (`TrickHost.views()`, `TrickHost.press()`, `Controller` `trick-press` owner lookup, `Runner.save()`) switches to the view-level helpers, which closes the stale-press gap the spec review flagged.
- **Alternatives**: (a) `content` restricted to a single button: renders `[ x ]` chrome and widens items by four cells; rejected. (b) A new `surface` value on `decorate`: surfaces are per agent and carry a `where` selector; a title item belongs to no agent; rejected.

## R2. Width measurement in the daemon and in the code-trick runner

- **Decision**: `tricks.view()` and `tricks.command()` gain an optional `measure: (text: string) => number` argument used only for `title` views; the width is `titleWidth(spans, measure)` (icons = 2). The daemon (`TrickHost`, `ui.set`) passes `text.displayWidth` (Ghostty widths) and is authoritative (`TitleTooWide`). The runner validates code-trick drawings synchronously with `Bun.stringWidth`, so `corgi.draw` throws `TitleTooWide` before sending. Viewers that call `tricks.views()` at the wire boundary pass no measure; the sidebar re-measures with `trickUi.width` and drops what does not fit.
- **Rationale**: `text.displayWidth` reads the native width table over FFI. The daemon loads the native layer anyway; the trick runner (`corgi __trick`) does not, and loading it there would cost memory inside the 128 MiB trick budget. Bun's width agrees with Ghostty on everything but rare ambiguous-width glyphs; in that case the daemon's answer wins (a code trick receives an `id: null` error and stops, which is the existing behavior for rejected commands).
- **Alternatives**: Counting code points (wrong for icons and wide glyphs); loading the native layer in the runner (budget cost).

## R3. One title item per trick (`TitleExists`)

- **Decision**: `TrickHost` `ui.set` rejects a `title` view when the trick already holds a `title` view under another key. The runner mirrors the check against its own `patches` so `corgi.draw` throws synchronously.
- **Rationale**: Ownership is known only per running trick; the daemon is the source of truth, the runner check is a convenience for code tricks.

## R4. Deterministic order

- **Decision**: `TrickHost.views()` emits all non-title views as today, then title views sorted by `manifest.id` (ties impossible: IDs are unique per daemon). Viewers draw title items in the order received.
- **Rationale**: `running` is in load order, which changes on reload; the viewer never sees trick IDs (actions are namespaced with a random instance UUID). Sorting at the source needs no wire change. Use a code-unit compare, not `localeCompare`.

## R5. Which machine's items a viewer shows

- **Decision**: The controller's home machine is `this.machines[0]` (the first adopted machine, the viewer's first connection). The render UI gets a new `title_tricks: TrickView[]` field: the home machine's title views while its connection is up, `[]` otherwise. Overlays and decorations keep following the shown machine (`this.runtime.tricks`).
- **Rationale**: `controller.runtime` follows the shown machine, which would make a laptop-only trick vanish while a remote machine is shown. `machine.runtime.tricks` is only replaced when a view arrives, so the disconnect rule (FR-022) is applied where the field is derived, not by mutating runtime state.

## R6. Press routing without switching machines

- **Decision**: In `trick-press`, look the action up among title views of the home machine first; when found, call `tricks.press` on the home machine's connection and skip `onMachine()`. Otherwise keep today's lookup and machine switch.
- **Rationale**: FR-018. The existing switch stays for overlay and decoration buttons, whose drawings live on the shown machine.

## R7. Layout and hit testing in the sidebar

- **Decision**: A pure function in `sidebar.ts`, `titleItems(start, end, title, min, widths)` → `{ placed: { x, w, index }[], titleRoom }`, computes positions right to left from `[ + ]`: each item takes `w + 1` cells (its gap on the `[ + ]` side), the title (or scope selector) keeps one blank cell before the first item. Without a scope, the title shrinks to `max(min_title, …)` where `min_title` is the width of the title clipped to at most 4 cells without splitting a wide character, plus the ellipsis. Items are dropped from the end of the order until the rest fit. A private `titleLayout()` on the sidebar `View` derives the arguments from badge, scope and `title_items`; `drawTitle()` and `hit()` both call it. `drawTitle()` shortens the title and draw items (reverse video when focused); pressable items push `trickUi.Hit`s into `trick_controls` (title hits are inserted before other hits so they lead the focus cycle). While the sidebar is drawn dimmed (`title_inert`, set by render when `none !== null`) and in `drawTitleRow()`, items are drawn but push no hits. `hit()` returns `none` for cells covered by an item so clicks never fall through.
- **Rationale**: Matches #36's `voiceLabel()` geometry, generalized to several items; keeps `[ + ]`, `<` and the scope rect untouched because their positions depend only on width and scope, never on items. A pure layout function makes the width sweep tests (SC-002, SC-003) cheap.

## R8. Compatibility

- **Decision**: No protocol, viewer-protocol, checkpoint or handoff version change; no state revision. Older viewers drop `title` views in `tricks.views()` (per-view try/catch). Older daemons never send them.
- **Rationale**: Tricks drawings are not saved state; the wire field is an existing array of views.
