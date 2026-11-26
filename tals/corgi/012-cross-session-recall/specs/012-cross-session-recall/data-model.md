# Data Model: Cross-Session Recall

Recall stores nothing. The `corgi skill` command writes only skill files on request.

## Bundled skill (asset)

| Field | Source | Rule |
| --- | --- | --- |
| key | registry | closed set: `corgi`, `recall` |
| name | front matter | `corgi` or `corgi-recall` (FR-007); used as the installed folder name |
| description | front matter | for `recall`, names recall and handover triggers (FR-003); shown by `corgi skill list` |
| text | asset file | printed verbatim by `show`, written verbatim by `install`; recall under 120 lines (FR-006) |

## Skill folder

| Field | Rule |
| --- | --- |
| provider | one whose adapter `accounts.shared.dirs` includes `skills`: claude, codex, pi, omp |
| account | `""` for the default, or a known account dir |
| path | `join(root, "skills")`; folders with the same `realpath` are one folder |

## Installed skill state (per bundled skill × folder)

| State | Condition | `install` does | `uninstall` does |
| --- | --- | --- | --- |
| absent | no `skills/<name>/SKILL.md` | writes it (`written`) | nothing (`absent`) |
| current | file text equals bundled text | nothing (`already current`) | removes it (+ empty folder) |
| outdated | front matter `name` matches, text differs | rewrites it (`refreshed`) | removes it (+ empty folder) |
| foreign | front matter `name` differs or unreadable | refuses (`conflict`) | refuses (`conflict`) |
| skipped | provider home does not exist | nothing | nothing |

Transitions happen only through `corgi skill install|uninstall` (FR-042).

## Candidate conversation, recall answer, handover message

Unchanged from the first plan: candidates come from `corgi grep` headers plus `corgi list --json` (`result.panes[]` and `headless_sessions` with `agent.provider`/`agent.session`); answers carry conclusions with citations (name or title, date, folder, `provider:session`; memory as `FILE:LINE`); a handover has one live target, a self-contained body, a literal reply address (`CORGI_PANE` or `headless:` + `CORGI_HEADLESS_ID`), and is sent only after confirmation, reporting the delivery outcome as printed.
