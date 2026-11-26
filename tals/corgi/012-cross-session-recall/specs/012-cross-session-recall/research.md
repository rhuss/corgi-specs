# Research: Cross-Session Recall

## R1: Where agents get Corgi's skills today

- **Decision**: Ship recall as a separate bundled skill, installed on request by a `corgi skill` command into provider skill folders.
- **Rationale**: `src/prompt_tools.ts` embeds `assets/corgi-skill.md` whole into the Corgi prompt on every session; agents in panes only see a hint in `corgi --help`. Skill folders list only the description and load the body on demand.
- **Alternatives**: a section in `corgi-skill.md` (rejected: wrong audience, always loaded); manual print-and-redirect install (first implementation, replaced by evolve); a new `corgi recall` ranking command (deferred end goal).

## R2: Command shape (revised by evolve)

- **Decision**: a `corgi skill` group (`list`, `show`, `install`, `status`, `uninstall`); `corgi --skill` stays exactly as on main.
- **Rationale**: `--skill` is a pre-existing flag-shaped meta command (like `--help`) that agents are told to run; a selector on it put the new feature on the one non-word command. A word group matches `corgi integration`, `corgi account` and the rest, and gives install/status/uninstall one home.
- **Alternatives**: `--skill recall` selector (first implementation, dropped); an opt-in step of `corgi integration` (rejected: mixes skills into the hooks command and complicates what plain `uninstall` removes).

## R3: Matching live sessions

- **Decision**: a `provider:session` from `corgi grep` is live when `corgi list --json` has a pane or headless session whose `agent.provider` and `agent.session` match.
- **Rationale**: those fields exist today (checked against a running daemon); no new fields (FR-032).

## R4: Reply address

- **Decision**: pane agents use `CORGI_PANE`; headless senders use `headless:` plus `CORGI_HEADLESS_ID`.

## R5: Recall without a runtime

- **Decision**: grep and `memory get` work without the daemon; list and message need it. `corgi skill` needs no daemon either.

## R6: Help text and translations

- **Decision**: restore the `--skill` help line to main's; add one group line `corgi skill COMMAND` and a localized usage text for the group; extract and translate for `locales/{ja,ko,ru,zh}.json`.
- **Rationale**: `src/cli_help.test.ts` keeps English tagged help equal to `assets/cli-help.txt`; CI fails on missing translations.

## R7: Verifying agent behavior

- **Decision**: the `recall` sandbox seeds the data; a real agent runs the runbook by hand; no automated live-model tests.
- **Open risk**: a real Claude Code must search the sandbox's conversations; the runbook uses the sandbox environment, or the tester's own history as a fallback.

## R8: Skill folder locations

- **Decision**: folders are `join(root, "skills")` for every provider whose adapter lists `skills` in `accounts.shared.dirs` (claude, codex, pi, omp); roots are `adapter(p).accounts.home()` plus `accounts.known()` account dirs of that provider, deduplicated by `realpath`.
- **Rationale**: `accounts.ts` `make()` links each shared dir of an account to the default home's (creating it there first), so the default folder normally covers all accounts; an account set up outside Corgi may have its own folder, which the dedupe keeps separate. Deriving from adapters keeps provider vocabulary in `providers/`.
- **Alternatives**: a hard-coded path list per provider (rejected: duplicates adapter knowledge, misses `CLAUDE_CONFIG_DIR`-style overrides that `accounts.home()` honors).

## R9: Opt-in and ownership

- **Decision**: the presence of `skills/<name>/SKILL.md` with matching front matter `name` is the only installation record; Corgi writes only on `corgi skill install`, never refreshes on its own, and refuses to overwrite or remove a `SKILL.md` whose `name` differs.
- **Rationale**: no new state file or saved format (FR-032); front matter `name` identifies Corgi's file without a marker comment that agents would read.
- **Alternatives**: a registry file of installs (rejected: new state to migrate); refresh at startup (rejected: not opt-in, FR-042).

## R10: Output format

- **Decision**: follow `integration.ts`: one aligned line per provider/account/folder with a mark (`✓`, `✗`, `·`), paths with `~` for `HOME`, exit 1 when any step failed, 2 on usage.
- **Rationale**: consistent with the nearest existing command, and testable as plain text.
