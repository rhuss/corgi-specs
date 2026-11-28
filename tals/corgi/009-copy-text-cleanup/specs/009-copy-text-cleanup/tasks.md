# Tasks: Clean up copied text from mouse selections

**Input**: Design documents from `specs/009-copy-text-cleanup/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included. The spec's success criteria (SC-001, SC-002, SC-004) are measured by a recorded corpus and a benchmark, so tests are part of the deliverable. Tests sit beside the code (`foo.ts`, `foo.test.ts`) per AGENTS.md.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [X] T001 Create the corpus folder `src/fixtures/copy_cleanup/` with a `README.md` describing the fixture format from research.md R6: screen rows as shown (with indent), a header with `width`, `start_x`, `first_indent`, and the expected clipboard text after a `---` separator

---

## Phase 2: Foundational (blocks all stories)

- [X] T002 Create `src/copy_cleanup.ts` with the types from data-model.md (`Snapshot { lines: string[]; start_x: number; first_indent: number; width: number }`, `Mode = "clean" | "dedent" | "raw"`, `Kind = "command" | "document" | "line" | "raw"`, `Result { text; kind }`), the preference union `CopyCleanup = "on_drag" | "with_modifier" | "off"` with `parse(value: unknown): CopyCleanup | null`, the exported `wrap_margin` constant (start at 0, research R4), and `clean(snapshot, mode)` returning the raw join for `"raw"`; use `displayWidth` from `src/text.ts` for all widths
- [X] T003 Implement the per-line quote scanner in `src/copy_cleanup.ts`: marks balanced `'` and `"` spans on one line; an unbalanced quote (the apostrophe in `don't`) is a plain character (FR-004)
- [X] T004 Implement `mode(pref, gesture)` in `src/copy_cleanup.ts` for gestures `"plain" | "modifier" | "mention"`, exactly per the data-model.md table (`on_drag`: plain→clean, modifier→raw; `with_modifier`: plain→raw, modifier→clean; `off`: raw, raw; mention→dedent always)
- [X] T005 [P] Add `src/copy_cleanup.test.ts` with unit tests for `mode()` (all 9 combinations), the quote scanner, and `"raw"` mode returning the input unchanged (FR-014)

**Checkpoint**: module skeleton compiles (`bun typecheck.ts`), tests pass.

---

## Phase 3: User Story 2 - Copy an indented document with its structure intact (Priority: P1)

Built before US1 because the dedent is the safe fallback every non-command path uses.

**Goal**: indented YAML and other documents copy with the shared indent removed and nesting intact.

**Independent Test**: a 6-line nested YAML snippet indented by two spaces copies as the same YAML with top-level keys at column 0.

- [X] T006 [P] [US2] Add document fixtures to `src/fixtures/copy_cleanup/`: nested YAML (indent 2), YAML with a blank line, JSON block, stack trace, code block, two separate short commands (`cd foo` / `make test`), a command followed by its output, a drag starting inside the indent (start_x 1 of a 2-space indent), a drag starting on the first visible character, a mid-line start, and a tab-indented block; at least 10 in total (SC-002)
- [X] T007 [P] [US2] Add tests in `src/copy_cleanup.test.ts` that load every document fixture, assert `kind: "document"` (or `"line"` for one line) under `"clean"` and `"dedent"`, assert the expected text, and parse each YAML fixture's output with `Bun.YAML.parse` (or a JSON comparison of the parsed source) to check it equals the source document (SC-002)
- [X] T008 [US2] Implement single-line trim in `src/copy_cleanup.ts`: one line → trim leading and trailing whitespace, `kind: "line"` (FR-010)
- [X] T009 [US2] Implement dedent in `src/copy_cleanup.ts`: remove trailing whitespace on every line (FR-011); compute the longest whitespace prefix shared by all non-blank considered lines, comparing characters exactly so a tab is one indent character; keep blank lines and don't consider them (FR-008)
- [X] T010 [US2] Implement first-line handling in `src/copy_cleanup.ts`: the first line's indent is measured as `first_indent` (as if selected from column 0); the first line is "mid-line" when `start_x > first_indent` and is then excluded from the shared indent and copied without its leading whitespace; otherwise it takes part with indent `first_indent`, and dedent removes `max(0, shared - start_x)` leading characters from `lines[0]` (the part of the shared indent that was actually selected) (FR-009); convert between display width and characters explicitly so a tab-indented first line strips the right amount, and add a tab fixture with a nonzero `start_x`
- [X] T011 [US2] Implement the data guard in `src/copy_cleanup.ts`: a line is data when, outside balanced quotes, it is a mapping line (after indent and optional `- `, a key token directly followed by `:` and then a space or end of line), a `- item` list line, starts with `#`, or when the selection leaves an opening `{`, `[` or `(` unclosed outside quotes (FR-004); data forces `kind: "document"`

**Checkpoint**: all document fixtures pass; nothing is ever flattened yet.

---

## Phase 4: User Story 1 - Copy a wrapped command as one line (Priority: P1) MVP

**Goal**: a harness-wrapped or backslash-continued command pastes as one line.

**Independent Test**: a three-row indented `kubectl ... --kubeconfig ... -n ...` command copies as one line equal to the original command.

- [X] T012 [P] [US1] Add command fixtures to `src/fixtures/copy_cleanup/`: 2-row and 3-row harness wraps, backslash continuations (3 and 5 lines), a backslash command where the harness also wrapped one line, a URL split mid-token at the wrap column, a row filling the wrap column exactly at a word boundary, a `$ ` prompt line, a `curl -H "Content-Type: application/json"` wrap; at least 10 in total, recorded or copied from real Claude Code / Codex output where possible (SC-001)
- [X] T013 [P] [US1] Add tests in `src/copy_cleanup.test.ts` that load every command fixture and assert `kind: "command"` and the expected one-line text under `"clean"`, and that the same fixtures under `"dedent"` are never flattened (FR-020)
- [X] T014 [US1] Implement `wrapColumn(width) = width - wrap_margin` and `isWrap(prev, next, prevStart, width)` in `src/copy_cleanup.ts`: a row's on-screen end column is `(prevStart + displayWidth(prev)) % width` when the line is longer than the pane (Ghostty joined soft-wrapped rows after a reflow), else `prevStart + displayWidth(prev)`; the break is a wrap when `end + 1 + displayWidth(firstWord(next after indent)) > wrapColumn` (FR-003a); row 0 starts at `start_x`, other rows at 0. Add a fixture with a reflowed long line followed by a separate short command, which must not flatten; also a fixture where the modulo end column is exactly 0 (counts as not wrapped, fails safe)
- [X] T015 [US1] Implement command detection in `src/copy_cleanup.ts`: backslash form (two or more lines, at least one ends in `\`, every break is a backslash continuation or a wrap, FR-002); short form (2-3 lines; first line after indent and optional `$ ` starts with a token of only letters, digits, `.`, `_`, `-`, `/`, `~` not ending with `:`; at least one signal: a flag token `-` + letter or `--`, `|`, `&&`, `||`, a redirect `>`, `>>`, `<`, `2>`, `&>`, a path token starting with `/`, `./`, `../` or `~/`, or a `$ ` prompt; every break is a wrap, FR-003). Data guard (T011) wins over both
- [X] T016 [US1] Implement flattening in `src/copy_cleanup.ts`: strip each line's indent, strip a leading `$ ` prompt only (not `%`, `>`, `❯`), drop trailing `\` continuations, join with one space; join with no space only when the previous row reaches the wrap column, its last token contains `://` or `/`, and the next line does not start with `-` (FR-006, FR-007)
- [X] T017 [US1] Calibrate `wrap_margin` in `src/copy_cleanup.ts` to the smallest value (from 0 up) that classifies every command fixture as wrapped without flattening any document fixture; document the chosen value and why in a one-line comment (research R4)
- [X] T018 [US1] Wire drag-release cleanup in `src/controller.ts` (import as `import * as copyCleanup from "./copy_cleanup"`; the controller already imports `clean` from `./prompt_session`): extend the `selection` state (`{ pane, x, y, moved }`) with the press's modifier bits (`button & 8` Alt, `button & 16` Ctrl) and the last drag end `{ ex, ey }`, set where `selection` is created (pane press and the `port_click` move path) and updated on drag; at the drag-release site that calls `copyPane` (not inside `copyPane`, which copy mode also uses and which must stay raw, FR-019), build the snapshot (`lines` from `selectedText().split("\n")`, start in reading order from anchor and end, `first_indent` from the leading whitespace of that viewport row in `terminal.text().split("\n")`, `width` from `term.cols`), compute `copyCleanup.mode(this.prefs.copy_cleanup, modifier ? "modifier" : "plain")`, and copy `copyCleanup.clean(...).text` through `copyText`. Guard against a scrolled viewport: if the viewport row from `start_x` on does not begin with `lines[0]`'s first characters, fall back to `start_x = 0` and `first_indent` = leading whitespace of `lines[0]`
- [X] T019 [US1] Wire triple-click line gestures in `src/controller.ts` `finishGesture`: for `unit === "line"`, build the snapshot from `result.copy` and `result.match` (a line pick starts at column 0, so `start_x = 0` and `first_indent` = leading whitespace of `lines[0]`), use gesture `"plain"` (click series never carry modifiers, FR-017), and copy the cleaned text; a single row gets only the trim; `word` gestures stay unchanged (FR-018)

**Checkpoint**: MVP. Plain drag over a wrapped command pastes as one line; YAML still dedents.

---

## Phase 5: User Story 3 - Get the raw text when the guess is wrong (Priority: P2)

**Goal**: Alt-drag and Ctrl-drag give the selection exactly as shown.

**Independent Test**: with the default setting, Alt-drag and Ctrl-drag over an indented, wrapped command give the unchanged selection text.

- [X] T020 [US3] In `src/controller.ts`, make sure the modifier recorded at the press decides (FR-013): changes to modifiers during the drag are ignored; Shift+Alt and Shift+Ctrl in mouse-capturing panes reach the selection path through the existing `button & 4` check and count as modifier drags (FR-013a)
- [X] T021 [US3] In `src/controller.ts`, record the Ctrl modifier for a selection that starts from a link press: the `port_click` move path already starts a selection, but `PortClick` does not keep the press button. Store the press button on `PortClick` and copy its modifier bits into the new `selection`. Plain Ctrl-click release still opens the link; panes whose app captures the mouse keep today's cancel (`drag_selects === false` path) (FR-016)
- [X] T022 [P] [US3] Add controller tests in `src/controller.test.ts` (next to the existing drag, link and Ctrl-click tests): plain drag gets cleaned text; Alt-drag and Ctrl-drag give `selectedText()` unchanged; a modifier released mid-drag does not change the outcome (FR-013); Shift+Alt in a mouse-capturing pane is a modifier drag (FR-013a); Ctrl press on a link that moves selects and does not open, Ctrl-click still opens (FR-016); a multi-row triple-click gets full cleanup (FR-017); a scrolled viewport during the drag falls back as in T018

**Checkpoint**: raw copy works with both modifiers.

---

## Phase 6: User Story 4 - Choose when cleanup happens (Priority: P2)

**Goal**: the "Clean up copied text" preference switches between on drag, with modifier and off.

**Independent Test**: each of the three values gives the FR-012 table for plain and modifier drags, and a second viewer follows within a second.

- [X] T023 [US4] Add `copy_cleanup: CopyCleanup = "on_drag"` (type and `parse` imported from `src/copy_cleanup.ts`) to `Preferences` in `src/preferences.ts`; parse it outside the `enums` table so a missing value, an unknown string or a non-string reads as `"on_drag"` and the rest of the file is kept (FR-015, contract preferences-field.md); it is written with the rest of the object
- [X] T024 [P] [US4] Add tests in `src/preferences.test.ts`: round-trip of each value, absent field → `on_drag`, unknown string and number → `on_drag` with other fields preserved
- [X] T025 [US4] In `src/corgi_setup.ts`, add `"copy_cleanup"` to the `Item` union and to `list()` (near `theme` and `language`), to `labels()` ("Clean up copied text"), and to the `value()` switch (shows "On drag", "With modifier" or "Off" derived from the union); add an options case with three radio options (`mark: "on"/"off"`, `apply: { kind: "copy_cleanup", value }`) like the `theme` and `language` cases; add the `Apply` kind `{ kind: "copy_cleanup"; value: CopyCleanup }`; in the controller's apply switch in `src/controller.ts` (where `theme` is saved), set `this.host.prefs.copy_cleanup` and save with `preferences.update({ copy_cleanup })`
- [X] T026 [US4] Add the new strings through i18n per `locales/README.md`: `bun run i18n extract`, translate the new keys in the zh, ja, ko and ru locale files, then `bun run i18n generate` to refresh `src/i18n.generated.ts`
- [X] T027 [US4] In `src/controller.ts`, read `copy_cleanup` from `this.prefs` at copy time, and in the preferences watcher callback in `loadPreferences` (which today copies only `workspace_order`, `language`, `preset`, `prefix` and `keys`) add `if (saved) this.prefs.copy_cleanup = saved.copy_cleanup`, so another viewer's change applies without restart; add a test in `src/controller.test.ts` that rewrites the preferences file and checks the controller follows (SC-005)

**Checkpoint**: all three values behave per FR-012 in one and in two viewers.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [X] T028 Apply dedent to the `@` selection mention in `src/controller.ts` `resolveMention` case `"selection"`: `copyCleanup.clean({ lines, start_x: 0, first_indent: leading whitespace of lines[0], width }, copyCleanup.mode(pref, "mention"))` before the existing `clean()` sanitizer from `./prompt_session`; never flattened (FR-020); add a test in `src/controller.test.ts`
- [X] T029 Add tests in `src/controller.test.ts` that copy mode copies, the sign-in screen drag copy (`copyText(child.selectedText())`) and app OSC 52 copies (`takeCopied`) stay raw for indented, wrapped input (FR-019, FR-020a, FR-021)
- [X] T030 [P] Add a benchmark test in `src/copy_cleanup.test.ts` that builds a 200x60 snapshot and asserts `clean()` averages under 2 ms (SC-004)
- [X] T031 [P] Document the behavior, the Alt/Ctrl raw copy and the preference in `docs/reference.md` next to "Drag terminal text to copy it" (around line 71), including the Ctrl-as-right-click caveat for macOS
- [X] T032 Run `bun format.ts`, `bun typecheck.ts` and the full `bun test src`; fix anything they report
- [ ] T033 Follow quickstart.md's manual steps in Ghostty (build, `./go.ts --temp`), record whether Alt-drag and Ctrl-drag reach Corgi and whether Ctrl-press arrives as a right-click, and note the result in `specs/009-copy-text-cleanup/quickstart.md` (SC-003)
  - SKIPPED (headless run): whether Ghostty on macOS delivers Alt-drag and Ctrl-drag to Corgi, or turns a Ctrl press into a right-click, needs a person at a real Ghostty window. tools/ui_driver.ts injects SGR mouse bytes into a PTY, so it would only re-test Corgi's handling of the modifier bits, which src/controller.test.ts already covers (plain, Alt, Ctrl, Shift+Alt, Shift+Ctrl, modifier released mid-drag). SC-003 remains open.

---

## Dependencies & Execution Order

- Phase 1 → Phase 2 → Phase 3 (US2) → Phase 4 (US1) → Phases 5 (US3) and 6 (US4) → Phase 7.
- US2 comes before US1 because flattening relies on the data guard and dedent fallback.
- US3 depends on T018 (modifier recorded on the selection). US4's T023-T026 can run in parallel with US3; T027 depends on T018.
- T028 depends on T009-T010; T030 depends on T016.

## Parallel Opportunities

- T005 alongside T003-T004 once T002 exists.
- Fixture tasks T006 and T012 and their tests T007 and T013 can be written in parallel with the implementation tasks of their phase.
- T024 in parallel with T025-T026; T030 and T031 in parallel during polish.

## Implementation Strategy

1. MVP = Phases 1-4: plain drag flattens commands and dedents documents with the default behavior.
2. Add US3 (raw copy) and US4 (preference) next; both are small and independently testable.
3. Finish with the `@` mention, docs, benchmark and the manual Ghostty check.
