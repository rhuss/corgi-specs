# Code Review: Cross-Session Recall

**Spec:** specs/012-cross-session-recall/spec.md
**Date:** 2026-11-25
**Reviewer:** Claude (speckit.spex-gates.review-code)

## Compliance Summary

**Overall Score: 100%** (stage 1, before deep review)

- Functional Requirements: 22/22 (FR-001 to FR-007, FR-010 to FR-017, FR-020 to FR-024, FR-030 to FR-032)
- Edge Cases: 9/9 (no match, too many matches, mention-only, long conversations, conflicts, owner ambiguity, no live owner, remote machines, no runtime)
- Success criteria with automated checks: SC-004 and packaging (FR-001 to FR-007) covered by tests
- Spec-declared constants: none (no `## Constants` section)

Key locations: assets/corgi-recall-skill.md (the skill, 119 lines), src/cli.ts (`--skill [recall]` lookup), assets/corgi-skill.md:178 (one-line pointer), docs/reference.md "Recall across sessions", README.md, assets/cli-help.txt and locales, tools/sandboxes/recall.ts (runbook world). No daemon, protocol or saved-state changes (FR-032).

Extra features not in spec: none beyond the manual-runbook sandbox the clarifications call for.

## Deep Review Report

**Gate:** PASS (after fix round 1)

| Agent | Found | Fixed | Remaining | Status |
|-------|-------|-------|-----------|--------|
| Correctness | 4 | 3 | 1 (ambiguous, Minor) | completed |
| Architecture & Idioms | 4 | 2 | 1 Minor + 1 Notable | completed |
| Security | 4 | 3 | 1 Notable (addressed) | completed |
| Production Readiness | 3 | 2 | 1 Notable | completed |
| Test Quality | 4 | 4 | 0 | completed |
| Goal Alignment | 0 | 0 | 0 | skipped (no PR) |
| CodeRabbit (external) | 1 | 0 | 0 (false positive) | completed |
| Copilot (external) | 0 | 0 | 0 | skipped (disabled in config) |
| Codex (external) | 1 | 1 | 0 | completed |
| Test Suite | 0 | 0 | 0 | passed (`bun test src`: 3780 pass, 0 fail) |

MVP: Correctness (4 findings, tied; first alphabetically)

Key fixes:
1. Handover sends via `corgi message N --stdin` heredoc so untrusted evidence cannot break shell quoting (security).
2. Self-exclusion covers headless callers via `$CORGI_HEADLESS_ID` (Codex).
3. Sandbox intro points at the real `claude`, the install command, `/login` and `--restart` (production, correctness).
4. Shared `Sandbox.transcript()` replaces two copies (architecture).
5. Stronger tests for SC-004, FR-005, FR-002 exact output and the compiled binary (test quality).
6. Wider untrusted-data rule, no secrets in drafts, complete delivery outcomes, accurate title lookup.

Remaining (needs human decision): `corgi memory search`, which FR-016 mandates, bumps Corgi's recall counters, which conflicts with a strict reading of FR-031. See review-findings.md FINDING-6.

Details: review-findings.md
