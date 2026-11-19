# Brainstorm: corgi-voice Extraction

**Date:** 2026-11-19
**Status:** active

## Problem Framing

Voice dictation (01) and transcript recording (03) were built as an upstream Corgi feature in [tals/corgi#36](https://github.com/tals/corgi/pull/36) and the `005-voice-transcripts` branch. The PR has grown to about 8.8k lines, and besides `src/voice/` it reaches into the daemon, controller, protocol, a saved-state migration, the sidebar and `signin.ts`. In [tals/corgi#108](https://github.com/tals/corgi/issues/108) both sides agreed that voice needs only a small delivery interface from Corgi, and tals asked to keep #36 a draft while Tricks ([#74](https://github.com/tals/corgi/pull/74)) evolves. On Nov 9 the author committed to refactoring #36 onto that interface.

The decision here: voice leaves Corgi entirely and becomes a standalone tool, `rhuss/corgi-voice`, that drives Corgi only through the `corgi` CLI. Dictation and transcript recording both move.

Success: dictation into the focused pane of the last-used viewer works as today, locally and for panes on Corgi remote machines, with no change to Corgi itself; recording works as on `005-voice-transcripts`; #36 can be closed with a pointer.

Anti-goals: a fork of Corgi in disguise (copying large parts of its UI and native layer), a tool that breaks on every upstream refactor, or one that ever presses Enter in a pane.

## Findings

- `corgi message` landed in [#113](https://github.com/tals/corgi/pull/113), but it always presses Enter. `corgi pane send ID|current TEXT|--stdin` without `--enter` matches voice's "never press Enter" rule.
- No CLI target for "the focused pane" exists (upstream help: "current means CORGI_PANE, never UI focus"). It is not needed: `corgi list --json` and `corgi list --all-machines` return each machine's attached `viewers` with `id`, `pane` (focused pane), `workspace`, `active` (grows with each viewer's latest input; highest is the one used last) and `watched` (terminal window has OS focus).
- A daemon reports a viewer's focused `pane` only while that viewer shows its machine (`viewer.syncRequest` sends `focus` only for the visible machine), so the machine with a non-null `pane` is the one being looked at.
- Verified live on 2026-11-19 against the saved machine `marovo` (through the custom build at `corgi-integration`): `corgi --machine marovo pane send 9 "..."` typed into a throwaway `cat` pane without Enter, and the pane was closed afterwards.
- Remote send latency was about 500 ms per call: roughly 170 ms local `corgi` startup, 90 ms SSH round trip over Corgi's own multiplexed connection (`ControlPersist=600`, shared with the viewer's control lane), and 270 ms remote `corgi` startup. A local send costs about 170 ms. #36 reports about 156 ms today.
- The voice code imports about 19 Corgi modules:
  - Daemon plumbing (`protocol`, `rpc`, `websocket_socket`, `discovery`, `terminal_keys`): replaced by the CLI.
  - UI building blocks (`palette`, `name_dialog`, `new_workspace`, `scroll_thumb`, `frame_diff`, `text`, `pane/terminal`): `frame_diff` is Zig behind FFI, and `name_dialog` (715 lines) and `new_workspace` (732 lines) pull in `sidebar`, `workspace`, `providers`, `launch/command` and `text_area` transitively.
  - Small utilities (`errors`, `subprocess`, `json`, `failure`, `os`, `log`, `build_config`).

## Approaches Considered

### A: Keep the voice logic, rewrite the screen layer
Port capture, segmenter, Whisper and model setup, settings, session, transcript, reading, tuning and turns nearly unchanged; write a new screen layer (plain TypeScript redraw instead of `frame_diff`, an own file prompt instead of the new-workspace dialog); copy the small pure pieces (palette tokens with `terminal_palette`, `scroll_thumb`, text width).
- Pros: plain Bun, no Zig and no native layer; the CLI is the only contract with Corgi; the heavy, independent parts carry over.
- Cons: dialog and menus have to be redone; the look drifts from Corgi over time.

### B: Copy the Corgi modules it uses
- Pros: works fastest; looks exactly like today.
- Cons: the transitive closure drags in much of Corgi plus the Zig 0.17 and Ghostty build, frozen at one commit; a fork in all but name.

### C: Import Corgi's source as a pinned dependency
- Pros: the look stays current.
- Cons: Corgi is not a library and its internals change almost daily; still needs the native build; couples the tool to internals the CLI contract was meant to avoid.

### Dropped: a TUI framework such as Ink
Adds weight and changes the feel of a one-screen tool.

## Decision

Approach A. `rhuss/corgi-voice` keeps the voice logic, gets its own screen layer, and talks to Corgi only through the `corgi` CLI. No Corgi change is required.

## Key Requirements

- Separate repository `rhuss/corgi-voice` (user's choice).
- Scope covers dictation from `001-voice-dictation` and transcript recording from `005-voice-transcripts` (`r`/`R`, reading view, threshold 20 as in cc-deck, dropping sound-event markers such as `*clap*`).
- The tool's own screen is the only place showing voice state; mute lives in the tool (user's choice).
- Target resolution: from `corgi list --all-machines`, the viewer with a non-null focused `pane`; highest `active` within a machine, `watched` as the tie-breaker across machines (my proposal: `active` counters are per daemon and not comparable).
- Delivery: `corgi [--machine X] pane send ID --stdin`, never `--enter`.
- No viewer attached: the tool holds off and says so, as today.
- The SSH bridge (`voice/bridge.ts`) is dropped in favor of Corgi's remote machines (my proposal, verified for delivery).
- TypeScript on Bun, reusing the existing code (my proposal: the code is already TypeScript on Bun).
- Follow-up: once `corgi-voice` works, close #36 with a pointer (my proposal).
- Follow-up: open an issue for a Trick hook so the sidebar can show voice state again (user's request, later).

## Open Questions

- Is about 500 ms per remote send acceptable, or should the tool call the remote `corgi` over Corgi's SSH connection directly (saving local startup), or speak the daemon's HTTP/WebSocket protocol ([#144](https://github.com/tals/corgi/pull/144))?
- How the tool finds the `corgi` binary (PATH, a shell alias such as `corgi-custom`, an explicit setting).
- Whether the parked voice brainstorms, glossary (02) and speaker separation (04), now belong to `corgi-voice`.
- How errors from `pane send` (hibernated or exited pane, unreachable machine) map onto the history's `✗` rows.
- Where models and settings live once the tool no longer runs under Corgi (`~/.cache/corgi/voice/` today).
- Whether `corgi-voice` keeps a Corgi-like look by reading Corgi's theme or the terminal's palette.
