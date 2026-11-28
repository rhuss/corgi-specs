# UI Contract: Workspace Section Tint

## Setup → Visual flourishes

| Element | Contract |
| --- | --- |
| Option label | `Workspace tint` (translatable) |
| Lead | `Workspace section background.` (translatable) |
| Value text | `Off` at 0, otherwise `N%` |
| Bar | same glyphs as the corgi slider (`━`, `●`, `─`) |
| Ends | `0 Off` at the left, `100 Strong` at the right (translatable) |
| Keys (cursor on this option) | ←/→ ±5, Home 0, End 100; ↑/↓ move between options |
| Mouse | click or drag on the bar sets the value in 5 percent steps; release saves |
| Setup list value for Visual flourishes | unchanged: shows corgi brightness |

## Sidebar rendering

| Region | Value 0 | Value > 0 |
| --- | --- | --- |
| Workspace section cells (rows above the rule; whole list in the workspaces drawer), excluding the border column | today's background | `section_bg` |
| Active or dragged workspace rows | selected tint | selected tint (unchanged) |
| Hovered non-active workspace rows | `mix(bg, selected, 50)` | `mix(section_bg, selected, 50)` |
| `[ + ]` button | surface (unchanged) | surface (unchanged) |
| Split rule row, agent section, scope header, search row | today's | today's |
| Right border column, workspace scrollbar | today's | today's |

## Preference file

`viewer.json` key `workspace_tint`: integer 0..100. Missing or invalid reads as 0.
