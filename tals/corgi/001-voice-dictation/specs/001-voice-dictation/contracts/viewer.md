# Contract: Viewer additions

## Action

- `voice-mute: "void"` in `src/action.ts`, titled "Mute / unmute voice".
- `Controller.perform` sends `voice.toggle`. On `NoVoice` it shows the notice "Voice is not running"; on other errors it shows the error notice.
- Every entry point (shortcut, indicator click, shortcut-help row, `corgi action voice-mute`) runs this one action.

## Binding

| Preset | Key | Table |
| --- | --- | --- |
| corgi, cmux | `prefix M` | `corgiPrefix` |
| tmux | `prefix M` | tmux table |
| herdr | `prefix M` | herdr table |

- Guarded by `bindings.test.ts` ("no preset binds a key twice").
- A new test asserts that `voice-mute` is bound in every preset and that `mute` is still bound to `prefix m` (FR-019, FR-023).

## Sidebar indicator

- **Data flow**: the snapshot's `voice` field goes into `mirror`, then the `Ui.voice` field in `render.ts`, then `side.voice`.
- **Placement**: title row, immediately left of `[ + ]`. It never moves `[ + ]` or `<` or changes row geometry. Beside the corgi badge, the "workspaces" title shortens with an ellipsis to make room, down to five cells ("work…"). The indicator is hidden when even that does not fit, when no badge shows and the full title leaves no room, and when the sidebar is collapsed. (Walkthrough finding: with the badge on, the default width 28 had left only one free cell, so the indicator never appeared.)

| State | Text | Style |
| --- | --- | --- |
| listening | `♫` | `accent`, bold |
| muted | `♪` | `faint` |
| absent | (nothing) | |

- The note is one cell. Two notes against one keep the state readable without color, as `docs/ui_styleguide.md` asks. It sits one cell left of `[ + ]` when there is room, flush against the button (whose own background sets it apart) when there is not. At the default width with the corgi badge, the title gives up one letter ("workspac…"). (Walkthrough change: the first version read `● mic` / `○ mic`, which was too long.)

- **Hit testing**: a new `Hit` tag `voice`. A click runs `voice-mute`, and `render.ts` shows the hand pointer.
- **Timing**: within 1 s for mute changes (SC-006), and within 5 s after the presence ends (FR-022).

## Shortcut help and docs

- `src/shortcut_help.ts`: a row "Mute / unmute voice" after "Mute / unmute" in the AGENTS → Manage group. It must stay within the 112×36 overlay for the corgi, tmux and herdr presets. cmux's extra Cmd rows already made its overlay scroll by one row before voice; it now scrolls by two.
- `docs/reference.md` "All shortcuts": a new row.
- `docs/workspaces.md`: says `prefix m` is sounds and `prefix M` is voice.
