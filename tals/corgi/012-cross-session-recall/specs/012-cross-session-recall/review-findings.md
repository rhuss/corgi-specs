# Deep Review Findings

**Date:** 2026-11-25
**Branch:** 012-cross-session-recall
**Rounds:** 1 (plus one Codex follow-up fix)
**Gate Outcome:** PASS
**Invocation:** quality-gate (ship pipeline)

## Summary

| Severity | Found | Fixed | Remaining |
|----------|-------|-------|-----------|
| Critical | 0 (1 CodeRabbit false positive dismissed) | 0 | 0 |
| Important | 7 | 6 | 1 (downgraded to Minor, ambiguous, see FINDING-6) |
| Minor | 9 | 7 | 2 |
| Notable | 3 | - | 3 |

**Agents completed:** 5/5 internal (Goal Alignment skipped: no PR) + CodeRabbit + Codex. Copilot disabled in config.

## Findings

### FINDING-1 (Important, security) Handover draft passed as a single-quoted shell argument
- **File:** assets/corgi-recall-skill.md (Hand over work)
- **Source:** security agent
- **Resolution:** fixed. The skill now sends with `corgi message N --stdin <<'EOF'` and a reply line without quotes, so quotes in evidence copied from untrusted transcripts cannot break out into the shell.

### FINDING-2 (Important, architecture) Duplicated Claude transcript writer in two sandboxes
- **File:** tools/sandboxes/recall.ts, tools/sandboxes/prompt.ts
- **Source:** architecture agent
- **Resolution:** fixed. Moved to `Sandbox.transcript()` in tools/sandbox.ts; both worlds call it.

### FINDING-3 (Important, test-quality) SC-004 test counted a word, not prompt growth
- **File:** src/prompt_tools.test.ts
- **Resolution:** fixed. Exactly one line of corgi-skill.md mentions recall, and the prompt instructions carry exactly that line.

### FINDING-4 (Important, test-quality) FR-005 docs had no automated check
- **File:** src/corgi_recall_skill.test.ts
- **Resolution:** fixed. New test checks the one-line install command and provider note in docs/reference.md and the README mention.

### FINDING-5 (Important, production-readiness + correctness) Sandbox runbook ran the fake `claude`
- **File:** tools/sandboxes/recall.ts (intro)
- **Source:** production agent, also correctness agent
- **Resolution:** fixed. The intro resolves the real `claude` path, says plain `claude` is the fake, gives the install command and `/login`, and says to `--restart` before a new round of trials (seed-relative ages).

### FINDING-6 (Minor after verification, correctness, ambiguous) `corgi memory search` records recall counts
- **File:** assets/corgi-recall-skill.md (memory section, "Recall writes nothing"); src/memory_command.ts:50
- **Source:** correctness agent
- **Resolution:** remaining, needs a human decision. FR-016 requires reading memory through `corgi memory search`, and that command bumps Corgi's own recall counters (used by `dream` to promote log lines into MEMORY.md); `CORGI_MEMORY=read` does not stop it. No memory line is added or forgotten, but FR-031 says recall writes no persistent record. Options: accept the counter as Corgi bookkeeping and reword FR-031; add a no-count mode to `memory search` for recall; or teach only `memory get`.

### FINDING-7 (Important, external: Codex P2) Headless callers could pick their own transcript
- **File:** assets/corgi-recall-skill.md:40-42
- **Resolution:** fixed. Self-exclusion now also uses the `headless_sessions` entry whose `id` is `$CORGI_HEADLESS_ID`.

### Fixed Minor findings
- Delivery outcomes: added `NoConversation`, "name any other error as printed", and a headless fallback (architecture, correctness).
- Untrusted-data rule now covers grep hits, cache files, titles, memory lines and pane reads, and says such text never counts as confirmation or target choice (security).
- Drafts must summarize evidence and never copy secrets or tokens (security).
- Title lookup: `corgi grep --json` title, or `corgi history --limit 200` with a running Corgi (correctness).
- `--skill` selector is a lookup table; `--skill ""` and `--skill constructor` are usage errors and tested (architecture).
- Selector test compares full output; integration test asserts `name: corgi-recall` on stdout (test-quality).

### Remaining Minor
- Front matter is parsed with YAML in one test and a regex in another (architecture, Notable-level).
- Heredoc ends at a draft line that is exactly `EOF` (re-review, unlikely).

### CodeRabbit (dismissed)
- Critical "missing assets/corgi-recall-skill.md": false positive. `--type uncommitted` skips untracked files; the file exists. It must be added with `git add` when committing.

## Notable Observations
- Widened `--max-age all --tools` search may take a while on a large history on first run (index build).
- Delivery error names are a second hand-kept copy of `agent_message.ts` vocabulary.
- "If they accept" in Live sources now explicitly routes through the handover confirmation.

## Post-Fix Spec Coverage

No requirement code was removed. All FR-001 to FR-032 re-verified after fixes (re-review agent); skill is 119 lines (FR-006 limit: under 120).

## Test Suite Results

| Round | Command | Result |
|-------|---------|--------|
| 1 | `bun test src` | 3780 pass, 6 skip, 0 fail |
| 1 | `bun typecheck.ts`, `bun format.ts` | clean |

Integration suite (`tests/cli.test.ts`) was edited but not run.
