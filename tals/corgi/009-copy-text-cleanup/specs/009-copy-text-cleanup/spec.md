# Feature Specification: Clean up copied text from mouse selections

**Feature Branch**: `009-copy-text-cleanup`

**Created**: 2026-11-13

**Status**: Draft

**Input**: Brainstorm `corgi-specs/brainstorm/14-copy-text-cleanup.md`: clean up text copied from mouse selections in Corgi panes. Flatten commands to one line, dedent everything else, Alt- or Ctrl-drag for a raw copy, and a three-value "Copy cleanup" preference.

## Context

Agent harnesses such as Claude Code print output with a leading space indent and hard-wrap long commands onto several indented lines. Dragging over such a command in a Corgi pane copies several indented lines, and pasting them into a shell breaks the command or runs it in pieces. Indented documents such as YAML copied from agent output carry the harness indent and need hand-editing before they are valid.

Corgi copies a mouse selection to the clipboard as soon as the drag is released. This feature cleans up that text at copy time, using what Corgi knows about the selection (where the drag started, the pane width, the modifier held), instead of rewriting the clipboard after the fact the way clipboard tools like Trimmy do.

## Clarifications

### Session 2026-11-13

- Q: Must the SC-001 corpus be recorded harness output? → A: No (decided during the walkthrough); hand-made commands that follow Claude Code's layout, checked against at least one recorded Claude Code command, are enough. The same applies to the SC-002 document corpus.

- Q: How should a selection of 2-3 separate short commands, one per line (such as `cd foo` then `make test`), be told apart from one command the harness wrapped? → A: A row break counts as a harness wrap only when the next line's first word would not have fit at the end of the row within the pane width (with a small right margin calibrated against recorded harness output); if any break in a 2-3 line selection is not a wrap, the selection is a document, not a command.
- Q: What counts as a "command-like word" at the start of a command? → A: A token made only of letters, digits, `.`, `_`, `-`, `/` and `~` that does not end with `:`.
- Q: Should cleanup strip harness decoration glyphs such as `⏺`, `⎿` or box-drawing borders? → A: No; harness-specific glyphs are out of scope for this feature and are copied as they are.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Copy a wrapped command as one line (Priority: P1)

A user sees a long shell command in an agent's output, wrapped by the harness onto two or three indented lines. They drag over it and paste into a shell. The command arrives as one line and runs.

**Why this priority**: This is the problem that motivated the feature; it happens many times a day when following an agent's instructions.

**Independent Test**: Show a three-row indented `kubectl ... --kubeconfig ... -n ...` command in a pane, drag over all rows, and check that the clipboard holds a single line equal to the original command.

**Acceptance Scenarios**:

1. **Given** a command wrapped by the harness onto 2 rows, each indented by two spaces, **When** the user drags over both rows, **Then** the clipboard holds the command on one line, with no leading indent and a single space where each row break was.
2. **Given** a multi-line command where every line except the last ends in a backslash, **When** the user drags over all its lines (any number), **Then** the clipboard holds one line with the backslashes and line breaks removed and the pieces separated by a single space.
3. **Given** a command whose first row ran to the wrap column because the harness split a long token such as a URL, **When** the user drags over it, **Then** the rows are joined with no space at that break, so the token is whole.
4. **Given** a command line starting with a `$ ` prompt, **When** the user drags over it, **Then** the prompt marker is removed from the copied text.

---

### User Story 2 - Copy an indented document with its structure intact (Priority: P1)

A user drags over a YAML snippet (or a stack trace, or a code block) that a harness printed with a leading indent. The clipboard holds the same lines with the harness indent removed and the relative indentation untouched, so the YAML is valid as pasted.

**Why this priority**: The user named YAML as the case that matters most; flattening it would be a failure, so this behavior must be correct before command flattening is trusted.

**Independent Test**: Show a 6-line nested YAML snippet indented by two spaces, drag over it, and check that the clipboard text parses as the same YAML document with no leading indent on the top-level keys.

**Acceptance Scenarios**:

1. **Given** a nested YAML block where every line starts with the same two-space harness indent, **When** the user drags over it, **Then** the clipboard holds every line, the two shared spaces removed from each, and deeper lines keep their extra indentation.
2. **Given** a 2-line selection such as `name: web` and `  image: nginx`, **When** the user drags over it, **Then** it is never flattened, because a `key: value` line marks it as data.
3. **Given** a selection whose drag started in the middle of the first line, **When** the user releases the drag, **Then** the shared indent is computed from the following lines only, and the first line is kept as selected.
4. **Given** blank lines inside the selection, **When** the text is cleaned up, **Then** the blank lines are kept and ignored when computing the shared indent.

---

### User Story 3 - Get the raw text when the guess is wrong (Priority: P2)

A user wants the selection exactly as shown on screen. They hold Alt or Ctrl while dragging and get the raw text.

**Why this priority**: Any guessing needs a reliable escape hatch, but the escape hatch matters only once cleanup exists.

**Independent Test**: With the default setting, Alt-drag and Ctrl-drag over an indented, wrapped command and check that the clipboard holds the rows exactly as Ghostty selected them.

**Acceptance Scenarios**:

1. **Given** the default setting, **When** the user Alt-drags or Ctrl-drags over indented text, **Then** the clipboard holds the selected text unchanged.
2. **Given** the default setting, **When** the user Ctrl-clicks a plain link without dragging, **Then** the link still opens as it does today.

---

### User Story 4 - Choose when cleanup happens (Priority: P2)

A user who prefers to ask for cleanup explicitly, or who wants it off, changes the "Copy cleanup" preference.

**Why this priority**: The user asked for the setting and for the swap; it lets cleanup be opt-in for people who distrust guessing.

**Independent Test**: Set the preference to each of its three values and check plain and modifier drags against the table in FR-012.

**Acceptance Scenarios**:

1. **Given** the preference is "With modifier", **When** the user plain-drags, **Then** the copy is raw; **When** they Alt- or Ctrl-drag, **Then** the copy is cleaned up.
2. **Given** the preference is "Off", **When** the user drags with or without a modifier, **Then** the copy is always raw.
3. **Given** the preference is changed in one viewer, **When** another viewer on the same machine copies, **Then** it follows the new value, and the value survives a restart.

---

### Edge Cases

- A selection that mixes a command line with output lines below it: the break before the output is not a harness wrap (FR-003a), so it is dedented, not flattened.
- Output the harness wrapped for an older, narrower pane width: its breaks do not count as wraps at the current width, so it is copied as a document; this fails safe.
- A 2-3 line selection of prose that happens to start with a word that could be a command: without flags, pipes, `&&`, redirects, a path or a `$ ` prompt it is not flattened.
- Two or three separate short commands, one per line (`cd foo`, `make test`): the breaks are not harness wraps (FR-003a), so the selection is dedented and keeps its lines.
- Harness decoration glyphs (`⏺`, `⎿`, box-drawing borders) inside the selection: copied as they are; stripping them is out of scope.
- A single-line selection: only leading and trailing whitespace is trimmed, regardless of what it contains.
- A selection with no indent at all: dedent leaves it unchanged.
- A command the harness wrapped onto 4 or more rows without backslashes: it exceeds the 2-3 line limit, so it is dedented and keeps its rows; Alt- or Ctrl-drag does not help here, and the user selects fewer rows or copies it another way.
- A drag that starts inside the harness indent (for example at column 1 of a two-space indent): the first line's indent is measured as if selected from column 0 (FR-009), so the shared indent is not shrunk.
- Lines indented with tabs: a tab counts as one indent character; only an indent prefix shared exactly by all considered lines is removed.
- A bracket left open (`{`, `[`, `(`) or a line starting with `#`: the selection is treated as data and never flattened.
- A selection made while an app captures the mouse (Shift-drag today): cleanup applies the same way, and Shift with Alt or Ctrl gives the modifier drag (FR-013a).
- A drag in the opposite direction (bottom-right to top-left): the "start column" is the selection's first cell in reading order.
- The host terminal never delivers Alt or Ctrl with the drag: keyboard copy mode remains a way to get a raw copy.

## Requirements *(mandatory)*

### Functional Requirements

**Classification**

- **FR-001**: When a mouse drag selection is copied with cleanup enabled, the system MUST classify the selected text as one of: single line, command, or document.
- **FR-002**: A selection MUST be classified as a command when at least one line ends in a backslash continuation and every row break is either a backslash continuation or a harness wrap (FR-003a), for any selection of two or more lines, unless FR-004 applies.
- **FR-003**: A selection of 2 or 3 lines MUST be classified as a command when all of these hold, unless FR-004 applies:
  - its first line (after the indent and an optional `$ ` prompt) starts with a command-like word: a token made only of letters, digits, `.`, `_`, `-`, `/` and `~` that does not end with `:`;
  - the text, outside balanced quotes, contains at least one command signal at the start of a token: a flag (a whitespace-separated token starting with `-` followed by a letter or `-`, such as `-n` or `--name`), a pipe, `&&`, `||`, a redirect (`>`, `>>`, `<`, `2>`, `&>`), a path (a token starting with `/`, `./`, `../` or `~/`), or a leading `$ ` prompt;
  - every row break is a harness wrap (FR-003a).
- **FR-003a**: The system MUST use one **wrap column** for all wrap decisions: the pane width minus a fixed right margin of N cells, where N is a named constant set from the corpus (SC-001) and checked against recorded Claude Code output. A row break MUST count as a harness wrap only when the next line's first word would not have fit, together with one separating space, between the row's last character and the wrap column; the next line's first word is measured after its indent. A break that is not a wrap means the lines were separate on purpose. A row the terminal soft-wrapped, and a break whose next word is wider than a row, never count as a harness wrap.
- **FR-004**: A selection MUST NOT be classified as a command when any of its lines looks like data: a mapping line (after the indent and an optional `- `, a key token directly followed by `:` and then a space or the end of the line; text inside quotes never counts, so `curl -H "Content-Type: application/json"` is not data), a `- item` list line, a line starting with `#`, or an opening bracket left unclosed in the selection (brackets inside quotes do not count). Quotes count only when balanced on their line; an unbalanced quote such as the apostrophe in `don't` is a plain character. Data detection takes precedence over FR-002 and FR-003.
- **FR-005**: Every multi-line selection that is not a command MUST be classified as a document.

**Cleanup**

- **FR-006**: A command MUST be copied as one line: leading indent removed from every line, a leading `$ ` prompt removed, backslash continuations removed, and lines joined with a single space. Other prompt markers (`%`, `>`, `❯`) are out of scope and are not stripped.
- **FR-007**: When flattening, lines are joined with one space, except that a row MUST be joined to the next with no space when the harness split a word there: the row reaches the wrap column (FR-003a), the next line does not start with a flag, a shell operator (`|`, `&&`, `;`, `>`, `<`, `2>`, `&>`) or a new path (`~/`, `./`, `../`, or `/` right after a word ending in `/` other than a scheme such as `https:/`), and the rejoined word (including any part carried from earlier rows) is wider than a row, since a harness moves a word that fits down whole. A word split over several rows is carried across all of them. A line ending in an escaped backslash (`\\`) is not a continuation.
- **FR-008**: A document MUST be copied with the shared leading indent removed: the longest whitespace prefix common to all considered lines. Blank lines are kept and are not considered. Relative indentation, line order and line count are preserved.
- **FR-009**: The first line's indent MUST be measured as if it had been selected from column 0: the selection's start column plus the first line's own leading whitespace. When the selection starts mid-line (strictly after the first non-whitespace character of the first line), the first line MUST NOT be considered when computing the shared indent, and it MUST be copied as selected without its leading whitespace.
- **FR-010**: A single-line selection MUST be copied with leading and trailing whitespace trimmed; when it is cleaned up (not for a dedent-only `@` mention), a leading `$ ` prompt MUST also be removed. Nothing else changes.
- **FR-011**: Trailing whitespace on each line of a cleaned-up multi-line selection MUST be removed.

**Raw copy and the preference**

- **FR-012**: The system MUST provide a viewer preference "Copy cleanup" with three values, behaving as:

  | Value | Plain drag | Alt-drag or Ctrl-drag |
  |---|---|---|
  | On drag (default) | cleaned up | raw |
  | With modifier | raw | cleaned up |
  | Off | raw | raw |

- **FR-013**: Alt and Ctrl MUST both count as the modifier for a drag; either one alone is enough. The modifier state of the press that starts the drag decides; modifiers pressed or released during the drag do not change it.
- **FR-013a**: When the pane's app captures the mouse, Shift MUST keep starting a Corgi selection as it does today, and Shift together with Alt or Ctrl MUST count as a modifier drag.
- **FR-014**: A raw copy MUST put the selected text on the clipboard exactly as the copy does today. If cleanup fails for any reason, the copy MUST fall back to the raw text.
- **FR-015**: The preference MUST persist across viewer restarts in the viewer preferences file as `copy_cleanup` with the values `on_drag`, `with_modifier` and `off`, be shared by all viewers on the machine, and be changeable from the settings screen. A missing or unknown value MUST behave as `on_drag`.
- **FR-016**: Ctrl-click on a link without dragging MUST keep opening the link as it does today. In a pane whose app does not capture the mouse, a Ctrl press on a link that moves to another cell before release MUST become a modifier drag selection and MUST NOT open the link. In a pane whose app captures the mouse, today's behavior is kept.

**Scope of copy paths**

- **FR-017**: A triple-click line copy of a single line MUST get only the single-line trim (FR-010). A triple-click drag that spans more than one line MUST get full cleanup. Both apply only when cleanup applies to a plain drag under FR-012; a click series never carries Alt or Ctrl, so triple-click copies always count as a plain drag.
- **FR-018**: Double-click word copies, including double-click drags, MUST be unchanged.
- **FR-019**: Keyboard copy mode copies MUST always be raw.
- **FR-020**: A pane selection attached to a prompt with `@` MUST be dedented (FR-008) and MUST NOT be flattened, regardless of the preference. Its start column is not known there, so it is taken as 0 (the first line takes part in the shared indent); a selection that started mid-line is then left undedented, which is safe.
- **FR-020a**: Drag copies outside panes, such as on the sign-in screen, MUST stay raw.
- **FR-021**: Text that an app copies on its own (for example through a clipboard escape sequence) MUST NOT be changed.
- **FR-022**: The copy confirmation MUST say what cleanup did to the copied text: "Copied as one line" when a command was joined, "Copied without indent" when a shared indent was removed, and "Copied to clipboard" otherwise, including when cleanup left the text unchanged.

### Key Entities

- **Selection snapshot** (when the first selected row has scrolled out of view by release, its start column is taken as 0): the selected lines as text, the column where the selection starts in reading order, the on-screen leading whitespace width of the first selected row, the pane width, and the modifiers held on the press that started the selection.
- **Cleanup preference**: one of "On drag", "With modifier", "Off"; default "On drag".
- **Cleanup result**: the text that reaches the clipboard and how it was produced (flattened, dedented, trimmed or raw).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For a corpus of at least 10 commands that follow Claude Code's layout (a two-space indent, words wrapped at the pane width, a word wider than a row split at the edge), each either wrapped onto 2-3 rows or backslash-continued (including URL-bearing ones and long split arguments), plus at least one command recorded from real Claude Code output, 100% paste as a single line equal to the command written on one line. The corpus includes rows that fill the wrap column exactly at a word boundary.
- **SC-002**: For a corpus of at least 10 indented documents (YAML, JSON, stack traces, code blocks) that follow Claude Code's layout, plus at least one document recorded from real Claude Code output, 0 are flattened, and every YAML sample parses to the same document as its source.
- **SC-003**: Alt-drag produces a byte-identical raw copy in Ghostty on macOS with the default setting. Ctrl-drag does too, unless the check in Assumptions shows that Ghostty delivers a Ctrl press as a right-click; in that case Ctrl-drag is documented as unavailable there.
- **SC-004**: Copying a selection shows no added delay the user can notice: cleanup of a full 200x60 selection finishes in under 2 ms in a unit benchmark.
- **SC-005**: Switching the preference takes effect in every open viewer on the machine within one second, without a restart.

## Assumptions

- Ghostty is the host terminal that must work first; Alt-drag and Ctrl-drag behavior in iTerm2 and Terminal.app is checked but not required.
- The selection text Corgi receives today already joins rows that the terminal soft-wrapped; rows the harness wrapped itself arrive as separate lines.
- Whether a row reached the wrap column can be derived from the row's display width, its starting column and the pane width.
- Cleanup is deterministic and rule-based; no model is involved.
- The copy confirmation is unchanged; announcing what cleanup did is out of scope for this feature.
- Mirror panes (panes shown from another viewer) copy the same way as local panes.
- Ghostty on macOS may deliver a Ctrl-click as a right-click, which opens Corgi's pane menu instead of starting a selection; this must be checked, and Alt-drag remains available if it happens.
