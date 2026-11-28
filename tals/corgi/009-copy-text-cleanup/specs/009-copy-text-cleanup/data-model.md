# Data Model: Clean up copied text

## Snapshot

What the controller hands to the cleanup for one copy.

| Field | Type | Meaning |
|---|---|---|
| `lines` | `string[]` | The selected text split on `\n` (from `selectedText()` or a pick's `copy`) |
| `start_x` | `number` | Column of the first selected cell in reading order (0 when unknown) |
| `first_indent` | `number` | Display width of the first selected row's leading whitespace on screen (for line picks and `@` mentions: the leading whitespace of `lines[0]`) |
| `width` | `number` | Pane width in cells |

Rules:
- Row `i`'s end column on screen is `start_x + displayWidth(lines[0])` for the first line and `displayWidth(lines[i])` for the others (lines are trailing-trimmed). A line wider than the pane was soft-wrapped and joined by Ghostty; its last row ends at that value modulo `width`.
- The first line's indent is `first_indent`; it is "mid-line" when `start_x > first_indent` (strictly after the first non-whitespace character, FR-009).

## Mode

`"clean" | "dedent" | "raw"`, derived from the preference and the gesture:

| Preference | Plain drag / triple-click | Alt or Ctrl drag | `@` mention |
|---|---|---|---|
| `on_drag` | clean | raw | dedent |
| `with_modifier` | raw | clean | dedent |
| `off` | raw | raw | dedent |

## Result

| Field | Type | Meaning |
|---|---|---|
| `text` | `string` | What goes to the clipboard |
| `kind` | `"command" \| "document" \| "line" \| "raw"` | How it was produced (for tests and later feedback) |

## CopyCleanup preference

`"on_drag" | "with_modifier" | "off"`, default `"on_drag"`; stored as `copy_cleanup` in the viewer preferences file. Missing or unknown values read as `"on_drag"`.
