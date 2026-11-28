# Brainstorm: Session Triage

**Date:** 2026-11-21
**Status:** active

## Problem Framing

Over days and weeks, agent sessions pile up across Corgi workspaces (18 workspaces, 71 panes and 749 known conversations at the time of writing). Many are finished but never closed, some wait on an answer the user forgot, some hold a drafted message that was copied to the clipboard and never pasted. Today the only way to find out is to walk through every pane and remember.

The goal is a review that walks through all open top-level sessions, reminds the user what each one was about, sorts them by what they need, proposes the step that closes each thread, and carries out the steps the user confirms. Closing a done session kills its pane; the conversation stays resumable from `corgi history`.

Success: one sitting turns a cluttered set of workspaces into a short list of real open work, with dead panes gone and forgotten follow-ups surfaced.

Anti-goals:
- Acting without confirmation (closing panes, messaging agents, answering questions on the user's behalf).
- Category verdicts without a visible reason. The user's memory is the main judge; the review must jog it, not overrule it.
- Growing Corgi for this. Corgi changes stay minimal until the end goal (B) is taken on deliberately.

## Approaches Considered

### A: Agent skill over the existing CLI
A skill, run from an agent in a Corgi pane, plus a gathering script that builds one compact digest from `corgi list --json`, each session's recent turns, worktree git state and `gh` PR state. The model writes recaps, assigns categories and proposes actions; confirmed actions run through `corgi message`, `corgi pane close` and `pbcopy`.
- Pros: likely zero Corgi changes; categories and wording live in a text file and are cheap to iterate; works for every provider Corgi supports.
- Cons: depends on the `corgi list` JSON shape; reading recent turns per provider is the weak spot unless `corgi grep`'s normalized conversation copy can be reached per session.

### B: `/triage` built into Ask Corgi
A command in the Ask Corgi prompt, using its own `corgi` tool and its interactive result browser (Shift+Tab, arrows, Enter) for confirmations.
- Pros: best UI; no separate session; confirmations fit the existing interactive results.
- Cons: a Corgi feature rather than an extension; tied to Corgi releases; against the "minimal" constraint for a first version.

### Dropped: MCP server
Every agent in a Corgi pane already has the `corgi` CLI and a shell. An MCP server would wrap the same commands and add a process to keep alive.

## Decision

Start with **A**, designed so that **B** is the end goal. The digest format and the category rules are a UI-independent contract that a later Ask Corgi `/triage` reuses. The gathering step may later move into Corgi as a read-only command both share.

## Key Requirements

**Scope**
- Top-level sessions only (no subagents, no Ask Corgi helper conversations).
- Non-archived workspaces only, unless the user asks for archived ones.
- Exclude the pane the review itself runs in.

**Recap per session** (memory is the main signal)
- What the session was about, where it stopped, how long it has been quiet.
- Where the last action was a clipboard copy, the beginning of the copied text.

**Signals that sort and flag sessions**
- PR state: PR links found in the transcript, checked with `gh` (merged or closed suggests done; open suggests waiting on others).
- Unanswered agent: the last assistant message is a question, a proposal or a "shall I...?" with no reply.
- Forgotten clipboard: the last action was `pbcopy` or `slack-pbcopy`.
- Looks unfinished: open checklist items, uncommitted diff or unpushed commits in the session's worktree, an interrupted turn.

**Categories**, each with a one-line reason (proposed by Claude, user agreed): *done, close it*; *waiting on you*; *waiting on others*; *stale, decide*.

**Actions**: propose first, execute only after confirmation.
- Close: `corgi pane close`; the conversation stays in `corgi history`. Closes are confirmed as a batch, not one prompt per pane. The guard lives in the review, since `pane close` itself never asks.
- Follow-up: send the agent a next step with `corgi message` (for example "commit, push and open the PR").
- Forgotten draft: copy it back to the clipboard.

**Corgi changes**: none if the review can read a session's recent turns through `corgi grep`'s normalized conversation copy. Otherwise one small read-only command (for example `corgi history --session ID --tail N --json`). Anything more is raised with the user first.

## Open Questions
- Can the gathering script reach `corgi grep`'s normalized conversation copy for a given session, or does Corgi need a read-only tail command?
- Where does the skill live? Proposed: the corgi repo next to `assets/corgi-skill.md`, since B is the end goal.
- How long must a session be quiet to count as stale, and is "last changed" (`changed_at`) a good enough proxy for when the user last touched it?
- How is a session's start time ("how long open") determined: first transcript entry, or a new field?
- What does the digest contract look like so B can consume it unchanged?
