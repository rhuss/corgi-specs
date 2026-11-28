# Contract: title items

## Raw JSONL (trick → daemon)

```json
{"op":"ui.set","key":"mic","view":{"kind":"title","spans":[{"text":"♫","bold":true}],"color":"accent","action":"toggle-1"}}
{"op":"ui.remove","key":"mic"}
```

Errors (reply `error`): `TitleTooWide`, `TitleExists`, `InvalidTitle`, plus existing `UnknownField`, `InvalidSpans`, `ControlCharacter`, `InvalidBrand`, `InvalidColor`, `InvalidKey`, `TooManyViews`, `ViewsTooLarge`.

Press (daemon → trick), unchanged shape:

```json
{"event":"ui.press","action":"toggle-1","viewer":3}
```

## Code tricks

```js
corgi.draw("mic", { kind: "title", text: "**♫**", color: corgi.palette.accent, press: () => toggle() });
corgi.clear("mic");
```

`corgi.draw` throws `TitleTooWide`, `TitleExists`, `InvalidTitle` or `AmbiguousDrawing` (both `text` and `spans`) synchronously.

## Viewer wire (daemon → viewer)

The `tricks` array of a view frame may contain `{"kind":"title","spans":[…],"color":…,"action":"<instance>.<action>","slot":"<instance>.<slot>"}`. Title entries come after all other kinds, sorted by trick ID. Older viewers drop entries they cannot parse. `tricks.press` is unchanged: `{ action, viewer }`.
