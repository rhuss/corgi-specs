# Brainstorm: aprofile Registry Support

**Date:** 2026-11-09
**Status:** active
**Issue:** https://github.com/tals/corgi/issues/270

Companion brainstorm on the aprofile side: `aprofile/brainstorm/003-corgi-integration.md`
(self-contained profile folders, registry `model` field). Related here: 07-agent-identity-color
(issue [#44](https://github.com/tals/corgi/issues/44)), 09-custom-build.

## Problem Framing

aprofile ("agent profile") manages side-by-side setups of coding harnesses. Each profile has its own
config folder (`CLAUDE_CONFIG_DIR` or `CODEX_HOME`), an exec-style wrapper script that sets the
endpoint, key, model and model aliases, and an entry in a machine-readable registry at
`~/.local/share/aprofile/registry.json` (`format_version` 1). Each entry carries `harness`, `name`,
`label`, `color`, `icon`, `auth_kind`, `primary`, `config_dir`, `wrapper_path`, `share`,
`history_group`, and (added by the aprofile side) `model`.

The author runs ten such profiles daily and wants Corgi's picker to list exactly those, each
launching correctly, showing its model and its color.

Today Corgi can list a profile folder (`corgi account add … --dir`), but launches it by setting only
the config-folder variable. For an API-key profile that misses the key and endpoint, unless the
folder is self-contained (which the aprofile side adds). Saved custom commands launch through a
shell but are capped at six.

Corgi already reads one external account list: Omarchy's
(`~/.local/state/omarchy/agents/accounts/<provider>.json`, `src/accounts.ts:177`), read only, never
written. aprofile's registry is the same kind of source.

Strategy: offer this as a patch to Tal. If it is not accepted, the author carries it in a custom
build (09-custom-build). The patch should therefore be small, follow the Omarchy precedent, and
touch as little else as possible.

Success: with the patch, the picker shows each aprofile profile under its label, launches it
through its wrapper, shows the profile's model, and its agents carry the profile's color.

Anti-goals:

- Corgi writes into aprofile's files.
- Duplicate rows: a registry profile also listed as a recorded or observed account.
- A patch so large or aprofile-specific that it cannot be maintained in a custom build.

## Approaches Considered

### A: Registry reader beside the Omarchy reader, wrapper launch, model, color via a Trick (chosen)
- Discovery: read `registry.json` (respecting `XDG_DATA_HOME`), add each profile of a supported
  harness as an account with `config_dir` as its folder and `label` as its name, like `omarchy()`.
  Missing or malformed file means no accounts; unknown `format_version` is ignored.
- Launch: an account that came from the registry starts through its `wrapper_path` instead of the
  bare binary with the config-folder variable. The wrapper is exec-style, so process detection
  still sees the real harness, and usage and plan still read from the folder.
- Model: shown from the registry's `model` when present, otherwise Corgi's current lookup.
- Color: a Trick on top of [#74](https://github.com/tals/corgi/pull/74) maps
  `agent.account.directory` to the registry's `config_dir` and draws `color` on the rail marker.
- Pros: small, mirrors existing code; color needs no new core UI.
- Cons: depends on #74 (a draft with conflicts) for color; the launch path gains a second way to
  start an account.

### B: Generic external account sources
- Corgi defines a neutral account-source format or plugin point; Omarchy and aprofile become two
  sources.
- Pros: more general, maybe easier to argue upstream.
- Cons: larger change, refactors the Omarchy reader, harder to carry in a custom build. aprofile
  does not want to write a Corgi-defined file (that was its Omarchy export, now removed).

### C: Color in core instead of a Trick
- Corgi reads `color` and draws it itself (as 07-agent-identity-color planned).
- Pros: no dependency on Tricks.
- Cons: overlaps with #74, which already implements #44; likely rejected upstream.

## Decision

Approach A: discovery, wrapper launch and model in the core patch, color through a Trick on #74.

## Key Requirements

- Read-only access to `registry.json`; never write it.
- Registry profiles appear under their `label`, deduplicated against accounts Corgi already knows
  by canonical folder (the same rule `known()` applies today).
- Launch through `wrapper_path`; resume of a conversation from such an account also goes through
  the wrapper.
- Model from the registry's `model`; fall back to the existing lookup.
- Color from the registry's `color`, drawn by a Trick through #74's account marker.
- `corgi account remove` (forget) works for registry accounts as it does for Omarchy's.
- The patch is self-contained enough to rebase in a custom build.

## Open Questions

- Does the launcher pass extra arguments (resume IDs, YOLO flags) through the wrapper unchanged?
  The aprofile wrapper forwards `"$@"`, so it should.
- Corgi's "Sign in" flow for a signed-out registry account: run the wrapper's login or Corgi's own?
- Should a registry account still set the config-folder variable itself (harmless, the wrapper sets
  it too) for code paths that read it before launch?
- Headless agents (`corgi headless start … --account DIR`): launch through the wrapper too?
- How to pitch it to Tal: aprofile-specific reader like Omarchy's, or framed as "external account
  registries" with aprofile as the first?
- Does the color Trick ship as an example in Corgi or in aprofile's repository?

---

## Revisit: 2026-12-05

### Updated Problem Framing

Reading `registry.json` would make Corgi depend on aprofile, the smaller project. The consumer
should own the contract: Corgi defines an account-source format, and aprofile (or any other profile
manager) provides it.

aprofile keeps the freedom to put settings into its wrappers that a folder cannot hold. Today those
are the Codex model (Codex rewrites `config.toml` on `/model`), the model of a profile at share
level `all`, `oauth-token` sign-in, keys read from variables the wrapper clears, and the `APROFILE_*`
variables. So an entry carries an optional launch command, not just a folder.

It must work with remote machines: the command runs on the machine whose daemon starts the agents,
and its configuration is per machine. Corgi already works this way: each daemon builds
`launcher.catalog` from its own accounts and its own `settings.json` (`src/server.ts:951`), and a
viewer on another computer lists that.

State on this machine: Claude's default account already is `claude/private`, because the daemon
inherited `CLAUDE_CONFIG_DIR`. `codex/private` is missing because Codex's default is `~/.codex`.
Workaround until then: `corgi account add codex private --dir <config_dir>`.

### New Approaches Considered

How Corgi finds sources:

- **A: commands listed in the machine's `settings.json`, JSON on stdout (chosen).** Always
  current; aprofile writes nothing anywhere; listing a command is the user's consent to run it,
  which matters because entries carry launch commands. Costs a setting, plus a process run during
  discovery that needs a timeout and a cache.
- **B: drop-in folder Corgi owns** (`accounts.d/<tool>.json`). Rejected: aprofile would write into
  Corgi (aprofile Principle V), a stale file leaves rows behind, and any writer of that folder can
  make Corgi run commands.
- Dropped: Corgi running every `corgi-accounts-*` on PATH (unasked execution during discovery);
  settings pointing at a file each tool keeps in its own folder (a setting and a stale file).

What an entry carries:

- Discovery only (provider, folder, name, model). Rejected: caps aprofile at what a folder holds.
- Discovery plus an optional launch command (chosen).

### Updated Decision

The Corgi-owned format (Approach B of 2026-11-09) replaces the aprofile-specific registry reader.
Its earlier objections no longer hold: the source is a command, so aprofile writes no Corgi-defined
file and stays pull-only, and the Omarchy reader stays as it is.

Shape, as a proposal to settle with tals (the setting and field names are Claude's proposals):

- A `settings.json` key `account_sources`: a list of commands as argument arrays, for example
  `[["aprofile", "export", "--format", "corgi"]]`. Each machine has its own; that machine's daemon
  runs them and starts the agents.
- Output: `{"version": 1, "accounts": [{"provider", "dir", "name", "model"?, "command"?}]}`.
- Rows are deduplicated by canonical `dir` against accounts Corgi already knows, the rule `known()`
  applies today.
- `command` contract: exec-style, so Corgi still sees the agent's process; passes Corgi's arguments
  through unchanged; uses `dir`. An argument array, never a shell string. Without `command`, Corgi
  starts the agent the usual way with the folder variable.
- A failing, slow or malformed source contributes no rows.
- aprofile side: `aprofile export --format corgi` prints the format from its registry, with
  `wrapper_path` as `command`.

Next step: a short issue on tals/corgi with a concrete use case, before any code (upstream rule 4).

### Open Threads

- Sign-in for a signed-out source account: through `command`, or Corgi's own sign-in in `dir`?
- Resume and headless agents (`corgi headless start … --account`) through `command`.
- Timeout, cache lifetime, and where a failing source's error shows up.
- Removing a source row in Manage agents: hidden until shown again, like Omarchy's accounts?
- Color: a Trick on #74 as planned, or a `color` field in the format?
