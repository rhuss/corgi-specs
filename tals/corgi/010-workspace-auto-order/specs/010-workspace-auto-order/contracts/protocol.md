# Contract: protocol and saved-format additions

All additions are defaulted and additive; no protocol, viewer, checkpoint or handoff version changes.

## New request: `workspace_auto_order.configure`

Shape in `src/protocol.ts` `requests` (every field optional; omitted fields keep their value):

```text
"workspace_auto_order.configure": {
  enabled:       ["?bool", null],
  pause_after:   ["?u32", null],   // minutes, >= 1
  stale_after:   ["?u32", null],   // minutes, >= 1
  archive_after: ["?u32", null],   // minutes, >= 1; 0 means Off
}
```

Reply: `Ok & { workspace_auto_order: AutoOrder }` with the full resulting settings.

Errors: `InvalidThresholds` when the resulting thresholds are out of order (`pause_after < stale_after < archive_after`, archive Off exempt) or a value is 0 where not allowed; nothing is written.

Effects: writes `settings.json`; arms the archive guard (FR-021) when `enabled` goes false→true, `archive_after` decreases, or `archive_after` goes from Off to a value; `runtime.changed()`.

Listed in `operations`, `ReplyPayloads`, and `once()` (a mutation that must not replay on reconnect). One sample in `src/fixtures/protocol-requests.json`. Advertised through `hello.capabilities`, so a viewer can hide the setup rows for an older daemon.

## Session snapshot additions (`src/session.ts` `build()`)

```text
workspace_auto_order: {
  enabled: bool,
  pause_after: u32,     // minutes
  stale_after: u32,     // minutes
  archive_after: u32,   // minutes, 0 = Off
}
workspaces[]: {
  ...existing,
  stale_step: u8,       // 0 = active or auto-order off; 1..5 fade step
  auto_archived: bool,  // archived by auto-order, until unarchived
}
```

Schema lines in `src/fixtures/protocol.schema`:

```text
$.snapshot.workspace_auto_order.enabled: bool
$.snapshot.workspace_auto_order.pause_after: u32
$.snapshot.workspace_auto_order.stale_after: u32
$.snapshot.workspace_auto_order.archive_after: u32
$.snapshot.workspaces[].stale_step: u8
$.snapshot.workspaces[].auto_archived: bool
$.requests|workspace_auto_order.configure.enabled: optional
$.requests|workspace_auto_order.configure.enabled?: bool
$.requests|workspace_auto_order.configure.pause_after: optional
$.requests|workspace_auto_order.configure.pause_after?: u32
$.requests|workspace_auto_order.configure.stale_after: optional
$.requests|workspace_auto_order.configure.stale_after?: u32
$.requests|workspace_auto_order.configure.archive_after: optional
$.requests|workspace_auto_order.configure.archive_after?: u32
```

(Optional fields use the file's two-line form, as `pane.create.from` does.)

The pinned SHA-256 in `src/core_schema.test.ts` is refreshed with `shasum -a 256 src/fixtures/protocol.schema`.

Viewer normalization (`src/mirror.ts`): `stale_step` defaults to 0 and is clamped to 0..5; `auto_archived` defaults to false; a missing `workspace_auto_order` reads as `{ enabled: false, pause_after: 5, stale_after: 10, archive_after: 480 }` and marks the setting unsupported when the daemon lacks the capability.

## Changed request semantics: `workspace.move`

With auto-order on, a move that breaks `moveAllowed` is a no-op that still succeeds; the next snapshot restores the daemon's order in the viewer. With auto-order off, behavior is unchanged.

## Checkpoint additions (`src/persist/checkpoint.ts`, `src/fixtures/checkpoint.schema`)

```text
$.auto_order.clock: u64
$.auto_order.guard: u64
$.auto_order.applied: optional
$.auto_order.applied?.enabled: bool
$.auto_order.applied?.archive_after: u32
$.workspaces[].active_at: u64
$.workspaces[].group: enum active stale
```

(Exact optional and enum syntax follows the existing lines in `checkpoint.schema`.) `applied` records the settings last applied to the guard (`archive_after` 0 = Off), so a hand edit while the daemon is stopped still arms the guard on start.

Restore defaults: `auto_order` missing → `{clock: 0, guard: 0, applied: null}`; `active_at` missing → 0 (first seen, set to the clock by `regroup`); `group` missing or unknown → `"active"`. `workspaces.json` (`Store.save/load`) stores `active_at` and `group` per workspace with the same defaults and the top-level `auto_order` object, so a cold start without a checkpoint keeps idle times.
