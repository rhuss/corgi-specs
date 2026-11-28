# Contract: Saved Machine Catalog

Covers FR-005, FR-006, SC-007. Rationale in [research.md R10](../research.md#r10-the-saved-catalog).

## Files

Both in `remote/` under Corgi's state directory (`$XDG_STATE_HOME/corgi/remote/`, default `~/.local/state/corgi/remote/`). Directory 0700, files 0600, written atomically under `machines.json.lock`.

### `machines.json` (unchanged)

```json
{"version":1,"machines":[{"name":"workbox","target":"workbox","executable":"/home/me/.local/bin/corgi","socket":"/run/user/1000/corgi/corgi.sock","home":"/home/me","bridge":"/home/me/.local/lib/corgi/bin/corgi-remote-bridge"}]}
```

This feature never adds a field or a row kind to this file. An edit that only touches OpenShell machines does not rewrite it.

### `openshell.json` (new)

```json
{"version":1,"machines":[{"kind":"openshell","name":"dev","gateway":"local","sandbox":"corgi-dev","executable":"/usr/local/bin/corgi","socket":"/sandbox/.local/state/corgi/corgi.sock","home":"/sandbox","bridge":"/usr/local/lib/corgi/bin/corgi-remote-bridge"}]}
```

All eight fields are required. No credentials.

## Reading rules

- A missing `openshell.json` means no OpenShell machines.
- `version` other than 1, or a top level that is not this shape: `InvalidMachineCatalog`, as for `machines.json`.
- A row whose `kind` is a string other than `"openshell"` is skipped without error. A row with `kind: "openshell"` and a missing or invalid field: `InvalidMachineCatalog`.
- Unknown fields are dropped, as in `machines.json`.
- A name that also appears in `machines.json`: the SSH profile is used and the OpenShell row is skipped; the viewer and `machine list` say once that it is shadowed.
- Two OpenShell rows with the same name, or the same `(gateway, sandbox)`: `InvalidMachineCatalog`.
- An invalid `openshell.json` must not hide SSH machines: `machines.read()` reports the error for the OpenShell part and still returns the SSH profiles to the viewer, as an unreadable catalog is tolerated today when the selected machine is `local`.

## Compatibility

| Reader | `machines.json` | `openshell.json` |
| --- | --- | --- |
| Previous Corgi build | reads and edits as before | never opened; no sandbox is contacted |
| This build, no OpenShell machines | as before | absent |
| This build after a downgrade and re-upgrade | as before | still present and used |

No migration step and no version bump. The schema snapshots in `src/fixtures/` do not cover the catalog and are not affected.
