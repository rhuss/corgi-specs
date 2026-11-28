# Contract: `settings.json` keys and setup screen

## `settings.json` (beside `workspaces.json`, editable by hand)

```json
{
  "workspace_auto_order": true,
  "workspace_pause_after": 5,
  "workspace_stale_after": 10,
  "workspace_archive_after": 480
}
```

- `workspace_archive_after` may be `"off"`.
- Durations are whole minutes. Non-integers, values below 1 and wrong types are malformed and fall back per key; then the order rule may reset all three (see data-model.md).
- `settings.update` merges, so other keys are kept.

## Setup screen (Corgi setup, daemon-wide section next to smart links and auto retry)

| Row | Control | Values |
|---|---|---|
| Auto-order workspaces | toggle | On / Off |
| Pause after | radio list | 1, 2, 5, 10, 15 min |
| Stale after | radio list | 3, 5, 10, 15, 30, 60 min |
| Archive after | radio list | 1, 2, 4, 8, 12, 24 h, Off |

- A value from the file that is not a preset is shown as an extra, selected option so the screen never lies about the current value.
- Choosing a value that breaks `pause < stale < archive` sends the request; the daemon answers `InvalidThresholds` and the controller shows a notice explaining the required order. Nothing changes.
- Threshold rows are shown whether or not auto-order is on, so they can be set before switching on.
- Rows are hidden for a daemon whose `hello.capabilities` lacks `workspace_auto_order.configure`.
- All labels go through `i18n.t` and are translated in `locales/{ja,ko,ru,zh}.json`.
