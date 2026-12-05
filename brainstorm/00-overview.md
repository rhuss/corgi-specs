# Brainstorm Overview

Last updated: 2026-12-05

## Sessions

| # | Date | Topic | Status | Spec | Issue |
|---|------|-------|--------|------|-------|
| 01 | 2026-10-26 | voice-dictation | active | - | - |
| 02 | 2026-10-26 | voice-glossary | parked | - | - |
| 03 | 2026-10-26 | voice-transcript-recording | active | - | - |
| 04 | 2026-10-26 | voice-speaker-separation | parked | - | - |
| 05 | 2026-10-28 | pane-click-selection | active | - | [#21](https://github.com/tals/corgi/issues/21) |
| 06 | 2026-10-28 | inline-sidebar-rename | active | - | [#42](https://github.com/tals/corgi/issues/42) |
| 07 | 2026-10-28 | agent-identity-color | active | - | [#44](https://github.com/tals/corgi/issues/44) |
| 08 | 2026-11-02 | workspace-section-tint | active | - | - |
| 09 | 2026-11-04 | custom-build | active | - | - |
| 10 | 2026-11-05 | bun-build-cleanup | idea | - | - |
| 11 | 2026-11-09 (rev. 2026-12-05) | aprofile-registry (Corgi-owned account sources) | active | - | [#270](https://github.com/tals/corgi/issues/270) |
| 12 | 2026-11-11 | openshell-machine-provider | active | - | - |
| 13 | 2026-11-11 (rev. 2026-11-21) | standalone-patch-build-tool (debaser) | active | - | - |
| 14 | 2026-11-13 | copy-text-cleanup | active | - | - |
| 15 | 2026-11-17 | workspace-auto-order | active | - | - |
| 16 | 2026-11-19 | corgi-voice-extraction | active | corgi-voice `001-corgi-voice-extraction` | - |
| 17 | 2026-11-25 | cross-session-recall | active | - | - |
| 18 | 2026-11-25 | fetch-link-peeks | active | - | [#225](https://github.com/tals/corgi/issues/225) |

## Open Threads
- How `corgi voice --ssh host` reaches the remote daemon (socket forwarding vs stdio bridge) (from #01)
- How the voice app identifies its target viewer, especially remotely (from #01)
- Capture tools and device enumeration on macOS and Linux (from #01)
- Corgi-owned model cache location (from #01)
- Mute shortcut per preset and indicator placement per the UI style guide (from #01)
- Whether "next" needs a new daemon/CLI command for Jump to attention (from #01)
- Minimum protocol change and behavior with older viewers (from #01)
- Per-project glossary file location and name (from #02)
- Target pane working directory for remote runtimes (from #02)
- Warning near Whisper's 224-token prompt limit (from #02)
- Default values and ranges for `recording.threshold` and `recording.max_chunk` (from #03)
- Existing-file handling and allowed characters in typed transcript names (from #03)
- Creating the transcript folder and reporting when it cannot be written (from #03)
- History mark for recorded-but-not-typed passages (from #03)
- `REC` in the `Mode` row or its own row (from #03)
- Timestamp format of the default transcript filename (from #03)
- Voice fingerprints vs separate audio sources, once pause-based recording has been used (from #04)
- Double-click window and same-cell tolerance (from #05)
- Whether plain-text (non-OSC 8) URLs also count as links (from #05)
- Persistent highlight vs output and scrolling (from #05)
- Whether mirror panes need the new selection ops (from #05)
- Trailing-trim character set (from #05)
- Double-click window and interaction with drag start and workspace switching (from #06)
- Inline field with long names and narrow sidebars (from #06)
- Whether to close the 256 KB reopen gap for chosen agent names (from #06)
- Whether the centered dialog stays for keyboard-only rename (from #06)
- Identity color variable name and value format (from #07)
- Dimmed vs focused color on both themes and light terminals (from #07)
- Focused colored row: full identity color or mix toward accent (from #07)
- Grouped rail with mixed agent colors in one workspace (from #07)
- Where the account color is set (settings UI, CLI) (from #07)
- Identity color for headless agents (from #07)
- Tint cap relative to the selected-row tint (from #08)
- Faking a light background in the sandbox (from #08)
- Tint in the framed sidebar and scope header row (from #08)
- Tint vs ghost row and glide animations (from #08)
- Tint setting name and storage format (from #08)
- Custom-build config file format and schema (from #09)
- `--version` marker and verbose patch list format (from #09)
- Whether upstream wants a Sentry tag for custom builds and how they interact with update channels (from #09)
- Resolver command template contract: passing context, detecting success (from #09)
- Retry limits and the "no changes outside conflicted files" check (from #09)
- Configuring branch name and backup for several custom builds (from #09)
- Migrating INTEGRATION.md and the integration-rebase skill onto the new script (from #09)
- Handoff prompts for fork branches the user does not own (from #09)
- Why bun leaves the compile temp file behind, and whether a newer Bun fixes it (from #10)
- Whether the `-dirty` check should ignore untracked files (from #10)
- How to test that a build leaves no `.*.bun-build` file (from #10)
- Whether to also ignore `.*.bun-build` in `.gitignore` (from #10)
- Sign-in for a signed-out source account: through `command`, or Corgi's own sign-in in `dir` (from #11)
- Resume and headless agents through a source's `command` (from #11)
- Timeout, cache lifetime, and where a failing account source's error shows up (from #11)
- Removing a source row in Manage agents: hidden until shown again, like Omarchy's accounts? (from #11)
- Color: a Trick on #74, or a `color` field in the account-source format (from #11)
- Is a provider-neutral machine transport acceptable upstream, and is OpenShell a direction Corgi wants? (from #12)
- Is `@nvidia/openshell-sdk` acceptable as a Corgi dependency while it is distributed through GitHub Packages? (from #12)
- Is a sandbox the right Corgi machine boundary, or should an OpenShell gateway be the machine and its sandboxes become workspaces? (from #12)
- Where should the Corgi sandbox image and protocol-pinned release live? (from #12)
- Should Corgi-led agent account management remain available inside OpenShell sandboxes, or should OpenShell providers be the only credential source? (from #12)
- Which OpenShell sandbox paths survive stop/start, and should Corgi state live under `/workspace`? (from #12)
- Should opening a stopped sandbox's workspace start it automatically or require an explicit action? (from #12)
- How should Corgi distinguish OpenShell policy denials from gateway, authentication, and network failures? (from #12)
- Does the OpenShell SDK expose enough metadata to tell an installed agent from one a provider supplies credentials for? (from #12)
- What replaces SSH's second-connection recovery and separate data connection on the exec-stream transport? (from #12)
- Second phase: one standard Corgi image or a per-project sandcast image? (from #12)
- Second phase: is clone-in and push-out enough for long-lived sandboxes, or is syncing a local checkout wanted? (from #12)
- debaser: recipe and patch-list file format, and how a recipe names what it extends (from #13)
- debaser: where per-patch acceptance checks are written and how expected output is matched (from #13)
- debaser: how a project-repo recipe is found and trusted on first use (from #13)
- debaser: failure-parser interface that keeps the core language-free (from #13)
- debaser: turning `tests/custom_build.test.ts` into a behavior contract (scenario list or ported tests) (from #13)
- debaser: which of shared rerere, bisection, check caching and carry-commit mode join v1 (from #13)
- debaser: binary-size and Bun Worker spike under `bun build --compile` (from #13)
- Whether Ghostty passes Alt-drag and Ctrl-drag through on macOS (also iTerm2, Terminal.app) (from #14)
- Whether Ghostty selection text keeps trailing spaces (reliability of the right-edge check) (from #14)
- Pattern lists for "looks like a command" vs "looks like data", plus a recorded harness-output test corpus (from #14)
- Whether the copy toast should say "copied as one line" (from #14)
- Flattening when a selection mixes a command with its output (from #14)
- Cleanup setting name and its place on the settings screen (from #14)
- Whether dragging within the active group stays allowed under auto-order (from #15)
- What counts as a running process for the auto-archive guard (from #15)
- Threshold validation, and "pause after" not shorter than "stale after" (from #15)
- Whether auto-order settings appear on the setup screen or only in `settings.json` (from #15)
- Idle clocks and pause state across a daemon restart (from #15)
- Fade palette tokens and how the fade combines with the section tint (#08) and selected row (from #15)
- Manual order when auto-order is switched off again (from #15)
- Notice in the viewer after an auto-archive (from #15)
- Older viewers and the new group and idle-age fields (from #15)
- Is about 500 ms per remote send acceptable, or should the tool call the remote `corgi` over Corgi's SSH connection directly (saving local startup), or speak the daemon's HTTP/WebSocket protocol ([#144](https://github.com/tals/corgi/pull/144))? (from #16)
- Whether the parked voice brainstorms, glossary (02) and speaker separation (04), now belong to `corgi-voice`. (from #16)
- Keeping transcript reading cheap during recall (from #17)
- Ranking signals for candidate sessions (name, directory, recency, matches, live state), input for a `corgi recall` command (from #17)
- Excluding the calling session and mention-only sessions (roundup summaries) from recall (from #17)
- Recall when the live source session is asleep or busy (from #17)
- Feeding confirmed recall summaries into cc-memory (relates to cc-memory #22) (from #17)
- Showing the pane ID in the hover card or pane menu (from #17)
- Fetches as a Tricks hook or an API of its own, and the name (from #18)
- Fetch-specific limits inside Tricks: replies over 64 KiB, network wait vs the 5 s budget (from #18)
- Whether the file peek becomes a provider on the same pipeline (from #18)
- Card `actions` from the start, leaving room for a "Summarize" action on any peek (from #18)
- Comments on a Fetch card: none, a count, or the latest few (from #18)
- Markdown renderer for card bodies and images in descriptions (from #18)

## Parked Ideas
- Voice glossary for domain vocabulary (#02)
  Reason: deferred until voice dictation (01) lands upstream
- Speaker separation by voice (#04)
  Reason: overkill for now; tinydiarize dropped (English only, one model), voice fingerprints or separate audio sources are the candidates if revisited
