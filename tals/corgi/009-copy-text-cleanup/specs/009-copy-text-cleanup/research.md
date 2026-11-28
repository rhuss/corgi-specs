# Research: Clean up copied text from mouse selections

## R1: What Ghostty's selection text looks like

- **Decision**: Use `terminal.selectedText()` as the source of lines. It comes from Ghostty `selectionString` with its default trim, so trailing spaces on each row are removed and soft-wrapped rows are joined into one line; hard newlines the harness wrote stay as line breaks.
- **Rationale**: Trailing-space trimming is what makes a row's display width a reliable "where does the row end" measure for the wrap test (FR-003a, FR-007). Soft-wrap joining means the cleanup only sees harness wraps.
- **Alternatives considered**: Reading cells through a new native op (rejected: native layer change, policy at the boundary).

## R2: Where the selection starts and the first row's indent

- **Decision**: Record the press anchor and the last drag end in the controller's `selection` state; the start is the earlier of the two in reading order. Read the first row's on-screen leading whitespace from the pane's rendered rows (`terminal.text()`, one line per viewport row) at the start row.
- **Rationale**: FR-009 needs the full on-screen indent of the first row, which `selectedText()` alone cannot give when the drag starts inside or after the indent. Both inputs already exist in the viewer.
- **Alternatives considered**: Re-selecting the first row from column 0 (rejected: disturbs the visible selection); a native "row text" op (rejected: native change).

## R3: Modifier bits in SGR mouse events

- **Decision**: Shift = 4, Alt (Meta) = 8, Ctrl = 16. The press event's bits decide (FR-013).
- **Rationale**: Matches the controller's existing checks (`button & 4` for Shift, `button === 16` for Ctrl-click on links). The click series (`continuesSeries`) only continues unmodified presses, so triple-click gestures are always plain (FR-017).
- **Open check (manual)**: whether Ghostty on macOS forwards Option-drag and Ctrl-drag to the app, or turns Ctrl-click into a right-click (button 2). Covered in quickstart.md; SC-003 handles the Ctrl outcome.

## R4: Wrap column margin

- **Decision**: `wrap_margin` is a named constant. Its value is the smallest margin that classifies every recorded wrapped command in the corpus as wrapped, starting the search at 0.
- **Rationale**: A margin that is too small makes some real wraps look like separate lines, which dedents instead of flattening (safe). Too large a margin risks gluing separate commands (unsafe). Calibrating from fixtures keeps it at the safe end.
- **Alternatives considered**: Per-harness margins (rejected: YAGNI, needs harness detection).

## R5: Preference parsing

- **Decision**: Parse `copy_cleanup` separately from the `enums` table; unknown values fall back to `on_drag` and keep the rest of the file.
- **Rationale**: FR-015 requires the fallback. The `enums` table rejects the whole file on an unknown value, which would reset every other preference written by a newer build.
- **Alternatives considered**: Adding it to `enums` (rejected: whole-file reset).

## R6: Corpus

- **Decision**: Plain-text fixtures under `src/fixtures/copy_cleanup/`, each holding the screen rows as shown (with indent), the pane width, the selection start, and the expected clipboard text. At least 10 commands (2-3 row wraps, backslash continuations, URL splits, exact-fit word wraps, `$ ` prompts) and 10 documents (nested YAML, JSON, stack traces, code blocks, separate short commands, command plus output).
- **Rationale**: SC-001 and SC-002 are measured against it, and it calibrates R4.
