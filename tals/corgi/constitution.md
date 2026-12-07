# Corgi Upstream Contribution Constitution

This constitution governs features specified and built in this fork for contribution to
upstream `tals/corgi`. Its goal is PRs that tals can merge without rewriting.

## Core Principles

### I. Upstream Main Is the Baseline

- Every bug fix MUST be reproduced on plain upstream `main` or a released build before work
  starts. A bug that only occurs in a patched or custom build (debaser, corgi-custom,
  custom-build forks) MUST NOT become an upstream PR.
- Every spec MUST state where the problem was reproduced.

Rationale: several closed PRs fixed problems that only Roland's patched builds had.

### II. Fix the Cause, Add Nothing Unagreed

- Before fixing a symptom, the spec MUST ask whether the feature or constraint that triggers it
  should exist at all. Removing or fixing the cause is the preferred option; flags, state or
  override switches that work around a design MUST NOT be added.
- A new command, subcommand, config option, UI knob, core concept or bundled asset MUST NOT be
  proposed without an upstream issue in which tals agreed to it.
- The spec MUST name who needs the change and when, and show that no existing feature already
  covers it.

Rationale: tals replaced workaround PRs by removing their cause (#22, #51, #159) and answered a
new command group (#232, +1205 lines) with a 15-line help change (#243).

### III. Small, Agreed Scope

- A change expected to exceed about 300 changed lines, or to add a new module directory, MUST
  start with a short upstream issue (problem, audience, smallest interface Corgi would need).
- Features that are opinionated workflows (skills, tricks, integrations) MUST live outside the
  repository, in corgi-extensions, until tals asks for them upstream.
- Each PR MUST contain one logical change; independent fixes MUST be split.
- A local problem MUST be fixed locally; shared modules SHOULD NOT be refactored for a single
  caller.

Rationale: large PRs without agreed scope (#36, #117) never received a code review.

### IV. AGENTS.md Governs the Code and History

- The repository's `AGENTS.md` (TypeScript style, saved formats, commit and PR messages) is
  binding; this constitution does not restate it and MUST NOT contradict it.
- Every commit subject MUST use the `area: imperative summary` form. Prefixes such as
  `feat(...)`, `fix:` or `refactor` MUST NOT be used.
- Review fixes (bot suggestions, rebases, test repairs) MUST be folded into the commit they fix
  (fixup and autosquash) before pushing. Commits like "apply bot review suggestions" or
  "pass test on upstream SHA" MUST NOT reach the PR branch.

Rationale: tals rewrites commit messages that ignore `AGENTS.md`.

### V. Messages a Maintainer Can Merge

- The PR description MUST be the squash commit intended for `main`: one to three short
  paragraphs (trigger and symptom, then the new behavior) and a single `Tested:` line, with no
  headings. A fix SHOULD stay under about 600 characters.
- Descriptions MUST NOT contain test counts, failures that also fail on `main`, reproducer
  scripts, third-party bug diagnosis, "known limits", notes on unchanged versions, background on
  Roland's own tools, or sentences addressed to the maintainer ("your call", "happy to close").
- Test results MUST describe the final revision only.
- PR comment replies MUST be short and answer only the question asked. Self-review tables and
  automated triage markers (such as `<!-- cc-review-triage -->`) MUST NOT be posted on tals's
  repository.
- An upstream issue MUST open with a short body a human can read in a minute: the problem, who
  hits it, and the smallest change that would solve it. It MUST be understandable without
  opening anything collapsed.
- Context for whoever implements the issue (reproduction steps, logs, code pointers, causes
  already ruled out) MAY follow in one collapsed `<details>` block with a plain summary such as
  "Reproduction and code pointers". The block MUST contain facts only and MUST NOT address
  agents or give them instructions.
- PR descriptions MUST NOT contain `<details>` blocks, because the description becomes the
  squash commit; context that does not fit belongs in a linked issue. Hidden HTML comments MUST
  NOT be used in issues, PRs or comments on tals's repository.

Rationale: tals rewrote the message in 8 of 10 merged PRs; PRs already in this shape (#186,
#187) were merged verbatim. A collapsed block keeps issues short for tals while an agent that
picks one up still gets the reproduction; it cannot go into a PR, whose description lands in
the history of `main`.

## Spec Kit Workflow Constraints

- Specs, plans, tasks, runbooks and review notes live in `rhuss/corgi-specs`, never in the
  upstream PR, and PR descriptions MUST NOT depend on them to be understood.
- `spec.md` MUST record the upstream reproduction (Principle I), the existing-feature check and
  the issue that agreed to any new concept (Principle II).
- `plan.md` MUST estimate the change size against the 300-line threshold (Principle III) and
  name the upstream issue when the threshold is exceeded.
- Spec Kit enforces Principles I to III where it reads this file: `specify`, `clarify`, `plan`
  (its Constitution Check), `tasks`, `analyze`, `checklist`, `implement`, `converge` and the
  spex `review-spec` gate. The spex `review-plan`, `review-code`, `submit` and `finish` steps
  do not read it.
- Principles IV and V apply when commits, PRs, issues and comments are written, which happens
  outside the stages above. They are enforced by the `tals-corgi-pr-rules` feedback memory of the
  Corgi project, which MUST be kept consistent with this constitution.
- Automated tools (cc-review triage, spex ship) MUST NOT push their own bot-fix commits or post
  their markers on `tals/corgi`; their output is folded and rewritten per Principles IV and V
  first.

## Development Workflow and Quality Gates

- Build, test, typecheck and format with the commands in `AGENTS.md`; the full unit suite
  (`bun test src ./tools/*.test.ts`) and `bun typecheck.ts` MUST pass on the final revision.
- Changes to saved formats MUST follow the `AGENTS.md` state revision protocol.
- A visible UI change MUST include a capture from `tools/ghostty_screenshot.ts`.
- Every PR, commit message and comment MUST be shown to Roland in full and posted only after
  his explicit approval.

## Governance

- `AGENTS.md` in `tals/corgi` takes precedence over this constitution; on conflict, this
  constitution MUST be amended.
- Amendments follow new maintainer feedback: when tals edits, rejects or comments on a PR in a
  way that shows a new pattern, the pattern is added here with its evidence (PR numbers).
- Versioning: MAJOR for removed or redefined principles, MINOR for new principles or materially
  expanded guidance, PATCH for clarifications.
- Compliance is checked by the stages named in Spec Kit Workflow Constraints and, for
  Principles IV and V, before every commit, PR and comment.
- The versioned copy lives in `rhuss/corgi-specs` at `tals/corgi/constitution.md`; every
  amendment MUST be copied there and to every checkout's `.specify/memory/constitution.md`.

**Version**: 1.1.0 | **Ratified**: 2026-11-28 | **Last Amended**: 2026-12-07
