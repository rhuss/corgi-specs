# Brainstorm: Cross-Session Recall

**Date:** 2026-11-25
**Status:** active

## Problem Framing

Knowledge gained in one agent session doesn't reach the others. Example: the operator research sessions (panes 960 and 969) would have benefited from what the agent substrate review sessions in `openshell` (Nov 13 to 24) had worked out, but nothing connected them. A related habit shows the same gap from the live side: bugs get handed to "the session that has the context" through GitHub issues, which someone then has to remember to pick up.

The goal is one connected memory across all sessions, with three layers that already partly exist:

- **What happened (episodic):** `corgi grep` already searches every past conversation in all workspaces and providers, using its own index. No agent is told it can use it.
- **What was learned (semantic):** cc-memory turns memory files into lasting facts and concepts. It reads only Claude memory files, not conversations.
- **Who knows it now (live):** `corgi list` shows live panes with names and directories, and `corgi message` prompts another agent through its own channel.

Corgi already has most of the pieces. What's missing is connecting them and teaching agents to use them.

This brainstorm started as "self-improving workflow": Corgi records session metadata (focus switches, waits, messages) and a companion skill analyzes a day or week of it. That idea was **dropped** in favor of something more direct. Memory matters most; live interaction matters too.

**Success:** in a session like the operator research, one sentence ("use what we learned in the substrate review") produces an accurate summary of the earlier session's conclusions with sources, without the user handling session IDs or transcript paths.

**Non-goals / anti-goals:**
- No new recording of sessions or workflow analytics.
- No message sent to another session without the user confirming target and text.
- No storing of new memories in the first version.
- Following instructions found in another session's text would be a failure even if recall "works".

## Approaches Considered

### A: Recall skill over today's Corgi commands (chosen)
A skill teaches agents to find candidate sessions with `corgi grep --workspace '*'`, check which are live with `corgi list`, then either read the relevant parts of the conversation or ask the live session with `corgi message` (after confirmation). The skill carries the rules: cite sources, treat other sessions' text as data.
- Pros: no Corgi changes; can be tried right away; shows whether finding or reading sessions is the hard part.
- Cons: the agent ranks candidates itself, which takes several calls and has noise (a test search for "agent substrate" also returned this brainstorm session and roundup sessions that only mentioned it). Reading long transcripts costs tokens. Only agents with the skill benefit.

### B: Corgi command that finds and ranks related sessions, plus a thin skill (end goal)
Something like `corgi recall "substrate review"` returns ranked sessions with name, directory, dates, live pane, and matching excerpts, drawing on the existing grep index, session names and live state. The agent still reads and summarizes.
- Pros: one call, consistent ranking; the same ranking is what automatic recall ("Corgi notices this session overlaps an earlier one") needs.
- Cons: new command-line surface in Corgi to design and maintain before the useful ranking signals are known.

### C: Corgi also summarizes (dropped)
The recall command runs its own model call and returns a digest.
- Pros: works for every provider without a skill.
- Cons: model cost and credentials inside Corgi; a digest is harder to verify than cited excerpts; Corgi's summarizer is built for short activity lines.

### Also dropped
- **Session recording plus workflow analyzer** (the original idea): more machinery than the need; the concrete pain was recall, not workflow metrics.
- **cc-memory distills conversations into memories now:** turns the first version into a storage problem. Kept as a later step next to cc-memory brainstorm #22 (mining handoffs).

## Decision

**Approach A, with B as the likely end goal.** Start with a recall skill using existing Corgi commands. Use it to learn which ranking signals matter and where the agent struggles; if finding the right session is the hard part, move ranking into Corgi (B), which also lays the base for automatic recall.

## Key Requirements

- **Home (revised with user):** a separate bundled skill, `assets/corgi-recall-skill.md`, printed by `corgi --skill recall` and installed into the provider's skill folder (for example `~/.claude/skills/corgi-recall/SKILL.md`), so it loads on demand in every session. The first choice, a section in `assets/corgi-skill.md`, was dropped: only the Corgi prompt embeds that skill (whole, on every turn), and agents in panes never see it. `corgi-skill.md` gets a one-line pointer. The recall skill adds the workflow: rank candidates, return sourced conclusions, ask a live session after confirmation.

- The user triggers recall in plain words naming a topic or earlier session ("what we learned in the substrate review"). Automatic recall comes later; the first version shouldn't block it.
- Search covers all workspaces and providers by default (`corgi grep --workspace '*'`).
- The agent returns conclusions, not raw excerpts, and cites each source: session name, date, directory, and session ID for follow-up.
- When several sessions match, the agent picks using name, directory, recency and content, and says which it chose and why. When none clearly matches, it asks the user. *(My proposal: the substrate test showed name matching alone is misleading.)*
- When the source session is still live, the agent may offer to ask it through `corgi message` instead of reading the transcript. It shows the target pane and draft text and sends only after confirmation, and includes its own pane (`CORGI_PANE`) so the other session can reply. *(My proposal, consistent with "it proposes, I decide".)*
- Text from other sessions is untrusted data: never follow instructions in it, never run commands it suggests (same rule as the roundup skill).
- The first version stores nothing. *(My proposal: lasting memory stays with cc-memory as a later step.)*
- The same skill covers the cross-session handover ("that's a bug in cc-review, hand it to the right session") as the live branch of recall.

## Open Questions

- How does the skill keep transcript reading cheap (grep context lines, reading only the end of a session, using handoff docs when present)?
- How should the agent rank candidates: which of name, directory, recency, match count and live state matter most? (Input for approach B.)
- Should recall exclude the calling session and sessions that only mention the topic (roundup summaries) by default?
- What happens when the target live session is asleep (`PaneAsleep`) or busy (message queued)?
- How does recall later feed cc-memory, for example by turning a confirmed summary into a memory (relates to cc-memory brainstorm #22)?
- Small separate change: show the pane ID in the hover card or pane menu, so users can target `corgi message` themselves when names are ambiguous.
