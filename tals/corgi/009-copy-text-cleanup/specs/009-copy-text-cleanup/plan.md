# Implementation Plan: Clean up copied text from mouse selections

**Branch**: `009-copy-text-cleanup` | **Date**: 2026-11-13 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/009-copy-text-cleanup/spec.md`

## Summary

When a mouse selection in a pane is copied, a pure TypeScript module decides between flattening a command onto one line, dedenting a document, trimming a single line, or leaving the text raw. It works from a small snapshot of the selection (lines, start column, first row's on-screen indent, pane width, modifiers). The controller builds the snapshot at its existing copy points and passes the result to `copyText`. A new viewer preference `copy_cleanup` (`on_drag`, `with_modifier`, `off`) chooses whether a plain drag or an Alt/Ctrl drag gets the cleanup. No native or protocol changes.

## Technical Context

**Language/Version**: TypeScript on Bun (repo-pinned)

**Primary Dependencies**: none new; uses `src/text.ts` (`displayWidth`), `src/preferences.ts`, `src/corgi_setup.ts`, `src/i18n`

**Storage**: viewer preferences file (`preferences.ts`), new optional field `copy_cleanup`

**Testing**: `bun test src` (unit, beside the code), `bun typecheck.ts`, recorded-output corpus under `src/fixtures/copy_cleanup/`, manual check in Ghostty via `./go.ts` and `tools/ui_driver.ts`

**Target Platform**: Corgi viewer on macOS and Linux; Ghostty is the host terminal that must work first

**Project Type**: terminal application (daemon + viewer + CLI)

**Performance Goals**: cleanup of a 200x60 selection under 2 ms (SC-004)

**Constraints**: deterministic, no model calls; no change to the native layer or wire protocol; never rewrite app-initiated OSC 52 copies (FR-021)

**Scale/Scope**: one new module (~250 lines) plus tests, controller wiring at 4 copy points, one preference, one settings row, locale strings

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is the unfilled template, so there are no ratified principles to gate on. The plan instead follows AGENTS.md:

- One file per concern, test beside it: `src/copy_cleanup.ts` + `src/copy_cleanup.test.ts`. PASS
- Closed sets are string unions parsed once at the boundary: `CopyCleanup = "on_drag" | "with_modifier" | "off"`, parsed in `preferences.ts`. PASS
- Never read display text back as state: the settings row derives its label from the union. PASS
- Native boundary holds no policy: no native changes. PASS
- Screen widths use `text.displayWidth`. PASS
- Saved formats: the preferences file is not part of the checkpoint/handoff schema snapshots; a new field with a default needs no migration. PASS
- UI strings through i18n with locale entries (see `locales/README.md`). PASS

Post-design re-check: unchanged, PASS.

## Project Structure

### Documentation (this feature)

```text
specs/009-copy-text-cleanup/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── copy-cleanup-module.md
│   └── preferences-field.md
└── tasks.md            # created by /speckit-tasks
```

### Source Code (repository root)

```text
src/
├── copy_cleanup.ts            # NEW: classify + flatten/dedent/trim, pure
├── copy_cleanup.test.ts       # NEW: rules, edge cases, corpus, benchmark
├── fixtures/copy_cleanup/     # NEW: recorded harness output corpus (commands, documents)
├── controller.ts              # wire snapshot + cleanup into drag release, gesture finish, @ mention
├── preferences.ts             # copy_cleanup field, parse with fallback to on_drag
├── preferences.test.ts        # field round-trip and unknown-value fallback
├── corgi_setup.ts             # "Clean up copied text" choice row
locales/*.json, src/i18n.generated.ts   # new strings
docs/reference.md              # "Drag terminal text to copy it" section
```

**Structure Decision**: single project; the cleanup is a pure module consumed by the controller, so all rules are unit-testable without a PTY.

## Design

### Module `src/copy_cleanup.ts`

- `snapshot` input (see data-model.md) and one entry point `clean(snapshot, mode)` where `mode` is `"clean" | "dedent" | "raw"`; it returns `{ text, kind }` with `kind` one of `"command" | "document" | "line" | "raw"`.
- `mode` comes from a separate pure function `mode(pref, gesture)` implementing the FR-012 table, so the controller only reports what happened (plain or modifier press, triple-click, `@` mention).
- Classification order: single line → FR-010 trim; data guard (FR-004) → document; backslash command (FR-002); short command (FR-003); otherwise document.
- Wrap test (FR-003a) and no-space join (FR-007) share one `wrapColumn(width)` built from a named constant `wrap_margin`.
- Quote handling: a small per-line scanner that marks balanced `'` and `"` spans; mapping and bracket checks skip those spans.

### Controller wiring

- **Drag release** (`selection` set at the press, copied on release around `sel.moved` → `copyPane`): extend the `selection` state with the press's modifier bits (Alt `8`, Ctrl `16` in SGR) and the last drag end. On release, build the snapshot from `selectedText()`, the start in reading order (min of anchor and end), the first row's on-screen leading whitespace (from the pane's rendered rows, `terminal.text()` split by row, falling back to `lines[0]`'s own whitespace and start column 0 if the viewport scrolled), and `term.cols`.
- **Modifier drags in mouse-capturing apps** (FR-013a): the existing `app_mouse` check lets Shift through; Shift+Alt and Shift+Ctrl have bit 4 set, so they already reach Corgi's selection path. Only the modifier bits need recording.
- **Ctrl press on a link** (FR-016): in the `port_click` path, when the pane's app does not capture the mouse and the press carried Ctrl (`button === 16`), a move starts a selection with the Ctrl modifier recorded instead of being dropped. Plain Ctrl-click release still opens the link.
- **Gesture finish** (`finishGesture`): for a `line` gesture spanning more than one row, run full cleanup from `result.copy` and `result.match`; for one row, trim only; `word` gestures unchanged.
- **`@` mention** (`resolveMention`, case `selection`): run `copyCleanup.clean(snapshot, "dedent")` (namespace import; `clean` from `./prompt_session` is already imported) before the existing `clean()` sanitizer. The start column is unknown there, so the snapshot uses start column 0 (includes the first line; a mid-line selection then dedents nothing, which fails safe).
- **Unchanged paths**: copy mode (raw), sign-in screen drag copy (raw), `takeCopied` / app OSC 52 (raw).

### Preference and settings

- `Preferences.copy_cleanup: CopyCleanup = "on_drag"`. Parse: a known value is taken; an unknown string or wrong type falls back to `on_drag` without rejecting the file (like `theme`, not like the `enums` table). The type and its `parse` live in `copy_cleanup.ts`.
- Settings screen: a choice `Item` "Clean up copied text" with "On drag", "With modifier", "Off" in `corgi_setup.ts`; it returns an `Apply` of kind `copy_cleanup`, which the controller's apply switch saves with `preferences.update` (as for `theme`). Other viewers follow because the `loadPreferences` watcher callback also copies `copy_cleanup` (it copies only a few fields today) (SC-005).

## Complexity Tracking

No constitution violations to justify.
