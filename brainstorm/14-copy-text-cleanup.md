# Brainstorm: Clean up copied text from mouse selections

**Date:** 2026-11-13
**Status:** active
**Related:** [05-pane-click-selection.md](05-pane-click-selection.md) (double- and triple-click selection share the copy path)

## Problem Framing

Agent harnesses such as Claude Code print their output with a leading space indent, and they hard-wrap long commands onto several indented lines. When you drag over such a command in a Corgi pane, the clipboard gets several indented lines. Pasting that into a shell breaks the command or runs it in pieces. Indented documents have a milder version of the same problem: a YAML snippet copied from agent output carries the harness indent, so it has to be fixed by hand before it is valid.

[Trimmy](https://github.com/steipete/Trimmy) solves this on macOS by rewriting the clipboard after the fact. Corgi can do better, because it sees the selection itself: where the drag started, the pane width, and which modifier was held.

Success: dragging over a wrapped command gives one line that pastes and runs. Dragging over indented YAML gives valid YAML with its nesting intact. Both happen without extra steps.

Failure even if it works:
- YAML or other structured text gets flattened into one line. A wrong flatten is much worse than a wrong dedent, so detection errs toward dedent.
- There is no reliable way to get the selection exactly as shown.
- Copies an app makes on its own (a harness `/copy`, a vim yank) get rewritten.

### How it works today

- Releasing a drag copies right away: `src/controller.ts` (release handling around the captured `selection`) calls `copyPane`, then `copyText`, which sends Ghostty's selected text over OSC 52 and keeps it for Corgi's own paste.
- Triple-click line picks and double-click word picks copy through the same `copyText` (`pending_copy` / `flushPendingCopy`).
- Pane mouse modifiers today: Shift bypasses app mouse reporting, Ctrl-click opens a plain link on release in the pressed cell, Cmd-click stays with the host terminal. Alt is unused on pane drags.
- The prompt's `@` selection mention reads `selectedText()` separately (`resolveMention`).
- Viewer preferences live in `src/preferences.ts` and are shared by all viewers on a machine; closed sets are string unions.

## Approaches Considered

### A: Viewer-side cleanup at copy time (chosen)
A self-contained step between Ghostty's selected text and `copyText`. It takes the selected lines, the drag's start column, the pane width, the modifiers and the setting, and returns flattened, dedented or raw text. Whether a row ran to the right edge comes from the pane width and the line's display width; the native layer does not change.
- Pros: the decision stays in TypeScript, where AGENTS.md wants it. It's easy to unit test with recorded examples, and it only touches copies the user makes with the mouse.
- Cons: it depends on Ghostty's selection text. If trailing spaces are kept or trimmed unexpectedly, the edge check could be wrong.

### B: Cleanup in the native layer from Ghostty cell data
Use Ghostty's per-row wrap flags and exact cell extents.
- Pros: the most precise information about where rows break.
- Cons: it puts copy behavior into the native layer, against the rule that the native boundary holds no decisions belonging in TypeScript, and it's harder to test. The extra precision barely helps, because the wraps a harness adds itself are ordinary line breaks anyway.

### C: Clipboard-wide filter, like Trimmy
Rewrite everything Corgi puts on the clipboard, including copies an app makes through OSC 52.
- Pros: also covers copies an app makes on its own.
- Cons: it loses the drag geometry and which modifier was held, and it rewrites text an app copied on purpose. This is the anti-goal.

### Dropped: model-based classification
Corgi has inference built in, but a copy has to happen instantly and give the same result every time. Simple rules cover the cases discussed.

## Decision

Approach A: clean up the text in the viewer when a mouse selection is copied, using simple deterministic rules. A three-value setting chooses whether a plain drag or a modifier drag gets the cleanup.

## Key Requirements

**Two cleanup outcomes**
- **Flatten** a command into one line.
- **Dedent** everything else: remove the shared leading indent and keep the lines and their relative indentation.

**When to flatten** (the user proposed the line-count limit and the pattern checks):
1. Backslash continuations: every line except the last ends in `\`, at any length. The `\` and newline are removed and the pieces joined with one space.
2. A short selection (2 or 3 lines) that looks like a shell command: it starts with a command-like word or a path (`kubectl`, `./go.ts`, `~/bin/x`), or it has flags (`-n`, `--kubeconfig`), pipes, `&&` or redirects. A leading `$ ` prompt counts as a signal and is stripped.

**Never flatten data** (my call, since YAML is the case the user cares about most): a `key: value` or `- item` line, a line starting with `#`, or a bracket left open marks YAML, JSON or code. That wins over the flatten rules, and the selection only gets a dedent.

**Joining wrapped rows** (my call, an advantage over Trimmy): when flattening, a row that ran to the pane's right edge joins the next row with no space, because the harness probably split a token like a URL. Other rows join with one space.

**Dedent details** (my calls):
- Remove only the smallest indent that all selected lines share, never all leading whitespace, so YAML nesting survives.
- If the drag starts mid-line, the first line doesn't count when working out the shared indent.
- Blank lines are kept and don't count toward the shared indent.
- A single-line selection is only trimmed at both ends.

**Raw copy and the setting**
- Alt-drag and Ctrl-drag both act as the modifier drag (the user's choice; Ghostty is the host terminal it has to work in first).
- One preference, "Clean up copied text", with three values:

| Value | Plain drag | Alt- or Ctrl-drag |
|---|---|---|
| On drag (default) | cleaned up | raw |
| With modifier | raw | cleaned up |
| Off | raw | raw |

- The user asked for the setting and for the swap. Defaulting to "On drag" is my call, based on the user's earlier OK to have cleanup on by default.

**Other copy paths** (my calls, confirmed by the user):
- Triple-click line: trimmed only, when cleanup applies.
- Double-click word: unchanged.
- Keyboard copy mode: always raw. This is also the fallback where a host terminal swallows the modifier drag.
- `@` selection attached to a prompt: dedent only, never flattened, since it goes to an agent and not a shell.
- Copies apps make on their own through OSC 52 are never rewritten.

## Open Questions
- Does Ghostty pass Alt-drag and Ctrl-drag through to Corgi on macOS, given Option-drag rectangle selection and Ctrl-click as right-click? Check iTerm2 and Terminal.app as well.
- Does Ghostty's selection text keep or trim trailing spaces? That decides whether the "ran to the right edge" check is reliable.
- Exact pattern list for "looks like a command" and "looks like data", and a corpus of recorded harness output (Claude Code, Codex) to test against.
- Should a copy toast say what happened ("copied as one line") so a wrong guess is noticed before pasting?
- What happens to flattening when a selection mixes a command with its output?
- Setting name and where it appears on the settings screen.
