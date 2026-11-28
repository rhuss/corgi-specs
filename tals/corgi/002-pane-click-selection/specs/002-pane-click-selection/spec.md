# Feature Specification: Pane Click Selection

**Feature Branch**: `002-pane-click-selection`

**Created**: 2026-10-28

**Status**: Draft

**Input**: User description: brainstorm `brainstorm/05-pane-click-selection.md` and upstream issue [tals/corgi#21](https://github.com/tals/corgi/issues/21): double-click a word in a terminal pane to select and copy it, triple-click to select and copy the line, the way Ghostty, Claude Code and Codex do.

## Clarifications

### Session 2026-10-28

- Q: When should a double- or triple-click selection be copied: on the press that completes the series, or on release? → A: On release of that press (after any drag extension), so one copy and one confirmation per gesture.
- Q: Should Ctrl+click on a link, which opens links even in mouse-aware apps, also wait for the double-click window? → A: No. Only plain clicks wait; Ctrl+click opens immediately as today, since Ctrl+double-click is not a selection gesture.
- Q: The viewer's pane copies carry no soft-wrap, prompt or scrollback data; where are word and line ranges worked out? → A: Against the pane's full terminal state held by the daemon, through a request per gesture (like the existing search request). The viewer's flattened copy is never used to find boundaries.
- Q: How does the highlight survive new output, given that freezing the pane stops output and re-applying at fixed coordinates drifts onto other text? → A: The highlight stays only while the selected cells still show the selected text; it clears when that text changes, the view scrolls, or the user clicks, types or enters copy mode.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Double-click copies a word (Priority: P1)

A user sees a file path, commit hash, identifier, URL or `path:line` reference in a terminal pane and double-clicks it. The whole token is highlighted and copied to the clipboard, and the usual "copied" confirmation appears. No dragging or copy mode is needed.

**Why this priority**: This is the core of the request and the most frequent use: grabbing one token out of agent or shell output.

**Independent Test**: Print known tokens into a pane (`src/pane/terminal.ts`, `2ff6e18`, `terminal.ts:42`, `localhost:8080`), double-click each, and compare the clipboard with the expected token.

**Acceptance Scenarios**:

1. **Given** a pane showing `open src/pane/terminal.ts now`, **When** the user double-clicks on `pane`, **Then** `src/pane/terminal.ts` is highlighted and is the clipboard content, and the copy confirmation is shown.
2. **Given** a pane showing `error at terminal.ts:42:7`, **When** the user double-clicks the reference, **Then** the clipboard holds `terminal.ts:42:7`.
3. **Given** a pane showing `edit src/a.ts.` at the end of a sentence, **When** the user double-clicks the path, **Then** the clipboard holds `src/a.ts` without the trailing period, and the highlight covers only `src/a.ts`.
4. **Given** a token that soft-wraps from one screen row onto the next, **When** the user double-clicks either part, **Then** the whole token is selected and copied as one string without a line break.
5. **Given** a token next to a bracket or quote, such as `("src/a.ts")`, **When** the user double-clicks it, **Then** only `src/a.ts` is copied.
6. **Given** an agent pane whose spinner redraws several times a second, **When** the user double-clicks a word elsewhere in the pane, **Then** the word is selected and copied.

---

### User Story 2 - Triple-click copies a line (Priority: P2)

A user triple-clicks a line of output (a command, an error message, a log line) and the whole line is highlighted and copied, including the parts that wrapped onto following screen rows.

**Why this priority**: The maintainer and the issue both ask for it, and it matches the host terminals users already know. It builds on the same click counting as P1.

**Independent Test**: Print a line longer than the pane width, triple-click it, and compare the clipboard with the original line.

**Acceptance Scenarios**:

1. **Given** a pane showing a single unwrapped line, **When** the user triple-clicks it, **Then** that line (without leading and trailing blanks) is copied and the copy confirmation is shown.
2. **Given** a logical line that soft-wraps across three screen rows, **When** the user triple-clicks any of those rows, **Then** the full logical line is copied as one line.
3. **Given** a shell with prompt marking (OSC 133) showing `$ ls -la`, **When** the user triple-clicks `ls`, **Then** the clipboard holds `ls -la` without the `$ ` prompt.

---

### User Story 3 - Selecting a link instead of opening it (Priority: P2)

A user wants to copy a clickable link in a pane rather than open it. A single click still opens the link; a double-click selects and copies the link and does not open the browser.

**Why this priority**: URLs are among the most common things to copy, and without this the first click of a double-click would open the browser.

**Independent Test**: Show a link in a pane (a plain `https://` URL, and a hyperlink whose visible text differs from its target); single-click it and confirm it opens after the double-click window; double-click it and confirm it is copied and does not open.

**Acceptance Scenarios**:

1. **Given** a clickable link in a pane, **When** the user single-clicks it and makes no further click, **Then** the link opens once the double-click window has passed.
2. **Given** a pane showing `see https://example.com/a for details`, **When** the user double-clicks anywhere on the URL, **Then** the link does not open, the URL's cells are highlighted, and the clipboard holds `https://example.com/a`.
3. **Given** a URL that contains brackets, such as `https://en.wikipedia.org/wiki/Foo_(bar)`, **When** the user double-clicks it, **Then** the whole URL is copied.
4. **Given** a hyperlink whose visible text is `docs` and whose target is `https://example.com/docs`, **When** the user double-clicks it, **Then** the link's cells are highlighted and the clipboard holds `https://example.com/docs`.
5. **Given** a clickable link, **When** the user presses on it and drags away before releasing, **Then** the link does not open (unchanged from today).

---

### User Story 4 - Mouse-aware apps keep their clicks (Priority: P2)

A user running an app that has asked for mouse input (vim, htop, an agent TUI) keeps getting normal clicks in that app. Holding Shift while double- or triple-clicking selects and copies anyway, just as Shift+drag does today.

**Why this priority**: Breaking clicks in mouse-aware apps is an explicit failure condition.

**Independent Test**: Run an app with mouse reporting on, double-click inside it and confirm the app receives the clicks and nothing is copied; repeat with Shift held and confirm the word is copied.

**Acceptance Scenarios**:

1. **Given** an app in the pane has turned on mouse reporting, **When** the user double-clicks without modifiers, **Then** every press and release goes to the app and Corgi selects nothing.
2. **Given** the same app, **When** the user Shift+double-clicks a word, **Then** Corgi selects and copies the word and the app receives none of those clicks.
3. **Given** the same app, **When** the user Shift+triple-clicks a line, **Then** Corgi selects and copies the line.

---

### User Story 5 - Extending a word or line selection by dragging (Priority: P3)

After a double-click, the user keeps the button down on the second press and drags; the selection grows a whole word at a time. After a triple-click, dragging grows it a whole line at a time. On release the selection is copied.

**Why this priority**: Expected by Ghostty users but not essential for the first useful version.

**Independent Test**: Double-click-and-drag across three words and confirm all three are copied whole even when the pointer stops mid-word.

**Acceptance Scenarios**:

1. **Given** a row `alpha beta gamma delta`, **When** the user double-clicks `beta` and drags (button held) to the middle of `gamma`, **Then** `beta gamma` is copied on release.
2. **Given** several lines of output, **When** the user triple-clicks one line and drags down two rows, **Then** the three whole lines are copied on release.
3. **Given** a double-click drag, **When** the user drags backwards past the start word, **Then** the selection covers from the dragged-to word to the end of the original word.

---

### Edge Cases

- Double-clicking a blank cell, or a cell that holds only whitespace between words, copies nothing and shows no copy confirmation.
- Double-clicking a boundary character (such as `(` or `|`) selects the run of boundary characters around it, as Ghostty does, with leading and trailing whitespace trimmed; if nothing but whitespace remains, nothing is copied.
- A token made only of trimmable punctuation (for example `...`) copies nothing.
- Two clicks in different cells, or further apart than the double-click window, count as two single clicks.
- Clicks after the third (fourth, fifth) in a quick series behave like a triple-click.
- A wide character (CJK, emoji) inside a token is included whole.
- A click series is reset when the pane's view scrolls, the pane is resized, or a different pane is clicked. Output that redraws the pane (spinners, progress bars) does not reset it.
- Double-clicking while copy mode is active keeps copy mode's existing behaviour; this feature does not change copy mode.
- If the pane closes or another pane gets focus while a link open is pending, the open is cancelled.
- If the pane's terminal cannot answer the selection request (the pane exited, or the request fails), nothing is selected or copied and no error is shown.
- If the pane's output moves between the click and the daemon's answer, so the returned text no longer matches what the viewer shows at that range, nothing is highlighted or copied.
- A click while the view is scrolled back into history selects from the history the user sees.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Corgi MUST recognise a double-click in a terminal pane as two primary-button presses on the same cell, each within the double-click window of the previous press, and a triple-click as three such presses. Plain and Shift presses count toward a series; a press with Ctrl or Alt ends the series and is handled as today.
- **FR-002**: The double-click window MUST be 300 ms, measured from the previous press, and MUST be the same value used to delay link opening (FR-009).
- **FR-003**: A double-click MUST select the word under the pointer on the second press and copy it to the system clipboard when that press is released, showing the existing copy confirmation once per gesture.
- **FR-004**: Word boundaries MUST be Ghostty's default boundary set with `:` removed: tab, space, `'`, `"`, `│`, `` ` ``, `|`, `;`, `,`, `(`, `)`, `[`, `]`, `{`, `}`, `<`, `>`, `$`. Tokens containing none of these characters (paths, `path:line[:col]` references, `host:port` values, hashes, identifiers, most URLs) MUST be selected whole.
- **FR-005**: Trailing `.`, `:`, `!` and `?` MUST be trimmed repeatedly from the end of a selected word (`foo...` becomes `foo`). The highlight MUST cover exactly the text that is copied.
- **FR-006**: Word selection MUST continue across soft-wrapped rows and MUST NOT continue across hard line ends.
- **FR-007**: A triple-click MUST select the logical line under the pointer, following soft wraps, omitting leading and trailing whitespace, and not extending past a shell prompt mark into the prompt, and MUST copy it. A triple-click on the prompt itself selects the prompt's own region, as Ghostty does.
- **FR-008**: Word and line ranges MUST be worked out against the pane's full terminal state (soft-wrap flags, prompt marks and scrollback), using the same terminal engine Corgi already runs for the pane, never against the viewer's flattened display copy. The request MUST identify the clicked cell relative to the view the user sees, including the viewer's current scroll offset into scrollback.
- **FR-008a**: Before highlighting or copying, Corgi MUST check that the returned text matches what the viewer currently shows in the returned range. On a mismatch (the pane's output moved between the click and the answer), nothing is highlighted or copied.
- **FR-009**: In a terminal pane, a plain (unmodified) single click on a link MUST open it at the later of its release and the end of the double-click window, provided no further press came in the window; a second press within the window, or pointer movement to another cell before release, MUST cancel the open. Ctrl+click on a link MUST keep opening on release without waiting for the window. Links outside terminal panes (sidebar ports, menus) MUST keep their current behaviour.
- **FR-010**: Clickable links include both explicit hyperlinks and the plain http(s) URLs Corgi already detects. A double-click inside a link MUST highlight all of that link's cells (across wrapped rows) and copy the link's target, instead of using word boundaries. Which link (if any) lies under the double-clicked cell, its full range and its target MUST be worked out against the pane's full terminal state in the same request as word lookup (FR-008); the viewer's own link list is used only to decide what a single click opens.
- **FR-011**: When an app in the pane has turned on mouse reporting, unmodified clicks MUST go to the app unchanged and MUST NOT start a word or line selection.
- **FR-012**: Shift+double-click and Shift+triple-click MUST select and copy even when the app has mouse reporting on, and those clicks MUST NOT be sent to the app.
- **FR-013**: Dragging with the button held after a double-click (including one on a link) MUST extend the selection by whole words; after a triple-click, by whole lines. The extended selection MUST be copied on release.
- **FR-014**: After a double- or triple-click selection is copied, its highlight MUST stay visible while the selected cells still show the selected text, and MUST clear when that text changes, the pane's view scrolls (including wheel scrolling), the pane is resized, or the user clicks, types or enters copy mode. Output elsewhere in the pane MUST NOT clear it and MUST keep flowing. Plain drag selection MUST keep its current behaviour (copied and cleared on release).
- **FR-015**: A selection that is empty or whitespace-only MUST NOT be copied and MUST NOT show the copy confirmation; in particular, a failed or empty word lookup MUST NOT fall back to copying the whole screen.
- **FR-016**: Single-click focus, single-click drag selection, right-click menus, wheel scrolling and copy mode MUST behave as they do today.
- **FR-017**: The feature MUST apply to every terminal pane in which drag selection works today. The sign-in overlay's own selection is out of scope.

### Key Entities

- **Click series**: the sequence of primary presses on one pane cell within the double-click window; carries its count (1, 2, 3+), cell, pane, modifiers and time of the last press. Reset by scroll, resize, pane change or a Ctrl/Alt press.
- **Selection granularity**: character (drag), word (double-click), line (triple-click) or link (double-click on a link); decides how a drag extends the selection.
- **Pending link open**: a plain link click waiting for the double-click window to pass; cancelled by another press, pane close or focus change.
- **Selection result**: the range the pane's terminal returns for a word, line or link lookup, with the exact text shown in that range and the text to copy (the link target for links); used for the highlight, for the match check before copying (FR-008a), and for checking whether the highlighted cells still show that text.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For a reference set of at least 20 tokens (paths, hashes, URLs including bracketed ones, `path:line`, `host:port`, identifiers, tokens with trailing punctuation, tokens wrapped across rows), a double-click copies exactly the expected token in 100% of cases.
- **SC-002**: For wrapped lines and wrapped tokens, Corgi's selection matches what Ghostty selects for the same text, except where FR-004, FR-005 and FR-010 deliberately differ.
- **SC-003**: A single click on a link opens it within half a second of the button's release.
- **SC-004**: A series of two or more presses on a link never opens it.
- **SC-005**: In an app with mouse reporting on, 100% of unmodified clicks reach the app, and none produce a Corgi selection.
- **SC-006**: All existing selection, link and mouse tests keep passing, except link tests that assume a plain click opens immediately; those are updated to wait past the 300 ms window and still pass.
- **SC-007**: Double-click works in a pane whose agent redraws continuously: in 10 attempts on a pane with a running spinner, all 10 copy the clicked word.
- **SC-008**: During at least 5 working days of daily use in a fork (manual validation the maintainer asked for), there are zero lost clicks in mouse-aware apps and zero unwanted link opens.

## Assumptions

- The double-click window is fixed at 300 ms and is not configurable in this version; the same cell is required between presses of a series.
- Copying uses the existing clipboard path and copy confirmation; this feature adds no new size limit.
- The boundary character set is not user-configurable in this version.
- The host terminal delivers individual press and release events with Shift encoded, as it does for drag selection today.
- One request to the daemon per selection gesture (and per drag step while extending) is fast enough over the local connection that the user perceives no delay.
- Delaying plain-click link opening moves Corgi closer to its UI style guide, which says links should not steal selection.
- The work is validated by the user running it as a daily-driver fork before an upstream PR, as the maintainer asked.
