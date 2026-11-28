
### tricks-current-ownership

- **Source**: deep-review
- **Date**: 2026-11-22
- **Reference**: 011-tricks-title-item
- **Summary**: `tricks_current` is set and cleared in the status setter, `viewer.receive`, a save/restore around synthesized replies and the snapshot path.

> An explicit "from the daemon" flag on `receive` would stop a future caller from marking stale drawings current.

### shared-runner-width-table

- **Source**: deep-review
- **Date**: 2026-11-22
- **Reference**: 011-tricks-title-item
- **Summary**: The code-trick runner approximates Ghostty widths per codepoint; rare codepoints still differ, and a daemon rejection of an id-less `ui.set` ends the trick.

> Sharing Ghostty's width table with the runner, or making title-set rejections non-fatal, would close the gap.

### fr023-snapshot-carrier

- **Source**: deep-review
- **Date**: 2026-11-22
- **Reference**: 011-tricks-title-item
- **Summary**: Title items now also travel in an optional `session.snapshot.tricks` field for a polled home machine, which FR-023's wording does not cover.

> Reword FR-023 and the compatibility notes so the spec matches the second carrier.
