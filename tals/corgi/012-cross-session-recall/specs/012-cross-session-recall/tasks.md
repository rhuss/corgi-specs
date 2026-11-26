# Tasks: Cross-Session Recall (revised by evolve)

**Input**: Design documents from `specs/012-cross-session-recall/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/skill-command.md, contracts/recall-skill.md, quickstart.md

**Tests**: The spec requires automated tests for packaging (FR-001 to FR-007), the skill command (FR-040 to FR-045) and SC-004, so test tasks are included. Agent behavior is verified by the manual runbook.

Tasks marked `[X]` were completed in the first implementation and are kept by the revised plan; unchecked tasks are the evolve delta.

## Phase 1: Setup

- [X] T001 Baseline recorded in the first implementation (`bun test src` green on the branch before the evolve)

## Phase 2: Foundational (blocks all stories)

- [X] T002 `assets/corgi-recall-skill.md` exists with front matter `name: corgi-recall` and a description naming both triggers (FR-003, FR-007) (kept)
- [X] T003 Restore the `--skill` branch in `src/cli.ts` to main's behavior: remove the `recallSkill` import and the `skills` map; `--skill` prints the Corgi skill and any extra argument throws `Error("Usage")` (compare with `git show main:src/cli.ts`)
- [X] T004 Remove the `--skill recall` / `--skill nope` / `--skill Recall` / `--skill recall extra` / `--skill ""` cases from `src/main.test.ts`; keep or add one case asserting `--skill` output equals `assets/corgi-skill.md` and `--skill recall` is now a usage error
- [X] T005 Create `src/skill_command.ts` with the bundled-skill registry: closed union `"corgi" | "recall"` mapped to the text of `assets/corgi-skill.md` and `assets/corgi-recall-skill.md` (Bun text imports), a `parse(name): Skill | null`, and a helper that reads front matter `name` and `description` from a skill text
- [X] T006 In `src/skill_command.ts`, add skill-folder discovery: for each provider in `Provider.all` whose `adapter(p).accounts.shared.dirs` includes `"skills"`, roots are `adapter(p).accounts.home()` (account `""`) and each `accounts.known()` entry of that provider (`dir`); folder = `join(root, "skills")`; deduplicate by `realpathSync` when the folder exists; a root that does not exist is `skipped`; support narrowing by provider and by account name (`default` = `""`, otherwise `accounts.named(name, provider)`, unknown account = `Error("UnknownAccount")`) as `src/integration.ts` `command()` does
- [X] T007 In `src/skill_command.ts`, add `state(skill, folder)` returning one of `absent | current | outdated | foreign | skipped` per data-model.md: `current` when `skills/<front matter name>/SKILL.md` text equals the bundled text; `outdated` when its front matter `name` equals the bundled name but text differs; `foreign` when the file exists and its front matter `name` differs or cannot be read

**Checkpoint**: `corgi --skill` matches main; the registry, folders and states are unit-testable.

## Phase 3: User Story 4 - Install the recall skill (P1)

**Goal**: opt-in `corgi skill` group to list, show, install, report and remove bundled skills.
**Independent test**: `corgi skill install recall` writes `~/.claude/skills/corgi-recall/SKILL.md` (and the Codex, Pi, omp folders when their homes exist); `corgi skill status` shows `current`; `corgi skill uninstall recall` removes only that file and its emptied folder; nothing appears before install.

- [X] T008 [US4] Write `src/skill_command.test.ts` first, using a temp `HOME` (and the providers' config env vars pointed into it) with Claude Code and Pi homes present, Codex absent, and one known Claude account whose `skills/` links to the default's: cover `list` (both names and descriptions), `show recall` (verbatim), `install recall` (written once per real folder, linked account not duplicated, Codex skipped, second run `already current`, outdated file `refreshed`, foreign `SKILL.md` refused with exit 1 and left unchanged), `status` (absent, current, outdated, conflict, with the refresh/install hint), `uninstall recall` (removes Corgi's file and empty folder, keeps an extra file and reports it, refuses foreign), narrowing by provider and `--account`, usage errors (missing or unknown NAME, unknown op, `--account ""`)
- [X] T009 [US4] Implement the ops in `src/skill_command.ts`: `list`, `show NAME`, `install NAME`, `status`, `uninstall NAME` per contracts/skill-command.md; writes use `atomicWrite` from `src/os.ts` and create `skills/<name>/` as needed; output lines follow `src/integration.ts` (`✓`/`✗`/`·`, provider label plus account label, `~` for `HOME`, aligned columns); return `false` when any line failed so the caller sets exit 1
- [X] T010 [US4] Add the usage text (English `help` and `localizedHelp()` via `i18n.t`) to `src/skill_command.ts`, matching contracts/skill-command.md
- [X] T011 [US4] Wire `skill` in `src/main.ts` next to `integration`: `corgi skill`, `corgi skill help` and help flags print the usage; parse `--account`, op, NAME and optional provider; usage errors go to stderr with exit 2; failures exit 1; also handle `corgi help skill`. No daemon connection
- [X] T012 [US4] Add the overview line `corgi skill COMMAND           list, show, install bundled agent skills` (aligned with neighbours) to `assets/cli-help.txt` and `src/cli_help.ts`, and restore the `--skill` line in both to main's text (`git show main:assets/cli-help.txt`); run `bun test src/cli_help.test.ts`
- [X] T013 [US4] Run `bun run i18n extract`; restore the `--skill` entries in `locales/{ja,ko,ru,zh}.json` to main's and translate the new `skill` strings; run `bun run i18n generate` (updates `src/i18n.generated.ts`)
- [X] T014 [US4] Add a test in `src/skill_command.test.ts` (or `src/integration.test.ts` if it already sets up a temp home) asserting that `integration.command("install", ...)` writes no `skills/` files (FR-042)
- [X] T015 [P] [US4] In `tests/cli.test.ts` `test_discovery_errors_and_terminal_io`, replace `["--skill", "recall"]` with `["skill", "list"]` and `["skill", "show", "recall"]`, and keep any assertion on `name: corgi-recall` against `skill show recall`

**Checkpoint**: the skill command works end to end; help and translations pass `bun typecheck.ts`.

## Phase 4: User Story 1 - Recall what an earlier session worked out (P1)

- [X] T016 [US1] Recall sections of `assets/corgi-recall-skill.md` (find, memory via `corgi memory get` only, choose, read cheaply, answer, conflicts, unreadable remote candidates) (kept)
- [X] T017 [US1] Safety and no-runtime section of `assets/corgi-recall-skill.md` (kept)
- [X] T018 [P] [US1] Update `src/corgi_recall_skill.test.ts`: read the docs/README expectations for `corgi skill install recall` instead of the `--skill recall` redirect; keep YAML front matter parsing, the under-120-lines check, the phrase list and the `corgi memory search` absence check

## Phase 5: User Story 2 - Hand work to the session that owns it (P2)

- [X] T019 [US2] Handover section of `assets/corgi-recall-skill.md` (owner by folder, confirmation, literal reply address, stdin heredoc `CORGI_HANDOVER_END`, delivery outcomes) (kept)

## Phase 6: User Story 3 - Ask a still-running session (P3)

- [X] T020 [US3] Live-source section of `assets/corgi-recall-skill.md` (kept)

## Phase 7: Polish & Cross-Cutting

- [X] T021 Change the pointer line in `assets/corgi-skill.md` to: To recall what another session concluded or hand it work, load the `corgi-recall` skill (`corgi skill show recall`). Keep it one line (SC-004); update `src/prompt_tools.test.ts` to expect `corgi skill show recall` and still assert exactly one `corgi-recall` line and no recall body in the prompt
- [X] T022 [P] Rewrite the "Recall across sessions" section of `docs/reference.md` around `corgi skill install recall` (opt-in, folders for Claude Code, Codex, Pi, omp), `corgi skill status`, `corgi skill uninstall recall`, and `corgi skill show recall` for agents without skill folders; drop the `mkdir ... --skill recall >` line
- [X] T023 [P] Update the README sentence to point at `corgi skill install recall` and the reference section
- [X] T024 [P] Update the intro of `tools/sandboxes/recall.ts` to install with `corgi skill install recall` instead of the redirect line
- [X] T025 `tools/sandboxes/recall.ts` world and shared `Sandbox.transcript()` in `tools/sandbox.ts` (kept)
- [X] T026 Update RUNBOOK.md steps 2 to 4 in `specs/012-cross-session-recall/RUNBOOK.md` for `corgi skill list|show|install|status` (re-run `.specify/extensions/spex/scripts/spex-runbook-check.sh` and `spex-runbook-status.sh steps` if the count changes)
- [X] T027 Run `bun format.ts`, `bun typecheck.ts` and `bun test src`; fix failures
- [X] T028 Run `bun build.ts --test` and `bun integration.ts cli --jobs 1`; delete any `.*.bun-build` file the build leaves in the worktree root
- [X] T029 Check `git diff main -- src/cli.ts` shows no change to the `--skill` branch and `git grep -n -- '--skill recall'` finds nothing outside `specs/`

## Dependencies & Execution Order

- T003 → T004. T005 → T006 → T007 → T009. T008 is written before T009 and passes after it.
- T010 → T011. T012 → T013. T014 after T009.
- T018, T021 to T024 depend only on the decision, not on T009; T026 after T011.
- Polish T027 to T029 last.

## Parallel Opportunities

- T015, T018, T022, T023, T024 touch different files and can run alongside T005 to T011.

## Implementation Strategy

MVP is Phase 2 plus US4: `corgi --skill` back to main and a working, tested `corgi skill` group. The recall skill content (US1 to US3) is already done and only needs its test and pointer adjusted. Docs, sandbox intro and runbook follow; full verification closes.
