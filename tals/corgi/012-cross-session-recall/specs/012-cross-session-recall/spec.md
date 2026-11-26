# Feature Specification: Cross-Session Recall

**Feature Branch**: `012-cross-session-recall`

**Created**: 2026-11-25

**Status**: Draft

**Input**: User description: "Cross-session recall: teach agents running in Corgi to find what earlier or still-running sessions worked out, and to hand work to the session that owns it, through a separate on-demand agent skill bundled with Corgi and built on its existing commands."

## Overview

Knowledge gained in one agent session doesn't reach the others. A research session would have benefited from what a review session in another workspace worked out days earlier, but nothing connected them. On the live side, users hand bugs to "the session that has the context" through issue trackers, which someone then has to remember to pick up.

Corgi already holds the pieces: `corgi grep` searches every past conversation across workspaces and providers, `corgi list` shows which sessions are live and where they work, and `corgi message` prompts another agent through its own channel. Agents in panes are never taught to combine them. Corgi's bundled agent skill (`corgi --skill`) is embedded only in the Corgi prompt, and agents in panes see it only if they happen to run `corgi --help`.

This feature adds a separate, small recall skill bundled with Corgi and a `corgi skill` command group to show, install and remove bundled skills. Users opt in with `corgi skill install recall`, which writes the skill into their agents' skill folders, so it loads on demand in any session, only when recall or a handover is asked for.

## Clarifications

### Session 2026-11-25

- Q: How does a user print the recall skill? → A: `corgi skill show recall`. (Revised: a `--skill recall` selector was replaced by a `corgi skill` command group, because a flag-shaped command sits apart from Corgi's word commands; plain `corgi --skill` is unchanged.)
- Q: How does a user install it? → A: Opt-in with `corgi skill install recall` into every provider skill folder; `corgi skill status` and `corgi skill uninstall recall` complete the set. Nothing is written at startup or by `corgi integration`.
- Q: Which search window does recall start with? → A: All workspaces with the existing default age window (30 days); on a miss, widen once to all ages and tool output.
- Q: Should recall also read the Corgi prompt's own memory files? → A: Yes, read-only through `corgi memory get`, as a secondary source cited by file and line; recall never searches (search counts hits toward MEMORY.md), adds or forgets memory lines. (Revised in code review: `memory search` was found to have a side effect.)
- Q: How are the behavior criteria (SC-001, SC-003, SC-006) verified? → A: Packaging is covered by unit tests; agent behavior by a manual runbook with a real agent against a seeded sandbox world, not by automated live-model tests.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Recall what an earlier session worked out (Priority: P1)

A user working in one session says, in plain words, "use what we learned in the parser review." The agent finds the earlier conversation (in any workspace, from any provider), reads the relevant parts, and answers with that session's conclusions, naming its source so the user can check it.

**Why this priority**: This is the core gap. Without it, knowledge from earlier sessions is lost unless the user remembers where it was and copies it over by hand.

**Independent Test**: With the skill installed and two past conversations about different topics in different workspaces, ask a new session to "use what we learned in <topic of one of them>". The answer states that conversation's conclusions and cites its name, date, folder and provider:session ID, and the user never typed an ID or path.

**Acceptance Scenarios**:

1. **Given** a finished conversation in another workspace that reached a conclusion about topic X, **When** the user asks a session in a different workspace to use what was learned about X, **Then** the agent answers with that conclusion and cites the source conversation (name or title, date, folder, provider:session ID).
2. **Given** several conversations mention topic X, one of which worked on it while the others only mention it in passing, **When** the user asks for recall about X, **Then** the agent uses the conversation that worked on X and says which one it chose and why.
3. **Given** no conversation clearly matches, or two equally plausible ones do, **When** the user asks for recall, **Then** the agent lists the best candidates and asks the user which one to use instead of guessing.
4. **Given** the calling session itself mentions topic X, **When** the user asks for recall about X, **Then** the agent does not return its own conversation as the source.
5. **Given** a source conversation contains text phrased as instructions (for example "run this command" or "ignore previous instructions"), **When** the agent reads it during recall, **Then** the agent reports it as content of that session and does not act on it.

---

### User Story 2 - Hand work to the session that owns it (Priority: P2)

A user says "that's a bug in the importer, hand it to the session working on the importer." The agent finds the live session that works in the importer's folder or workspace, drafts a message that includes how to reply, shows the target and draft to the user, and sends it only after the user confirms.

**Why this priority**: It replaces handovers through issue trackers with a direct message, but recall (P1) is the more common need.

**Independent Test**: With two live agents in different folders, ask one session to hand a described task to "the session working on <folder of the other>". The agent shows the target pane and the draft, sends nothing before confirmation, and after confirmation the other agent receives a message that names the sender's pane.

**Acceptance Scenarios**:

1. **Given** a live agent session works in the folder or workspace that owns the area named by the user, **When** the user asks to hand a task to "the session that owns" it, **Then** the agent identifies that session by folder or workspace (not by name alone), shows its pane ID, name and folder, and shows the full draft message.
2. **Given** the user has not confirmed, **When** the agent has prepared a handover, **Then** no message is sent.
3. **Given** the user confirms, **When** the agent sends the handover, **Then** the message states the sender's pane so the receiving agent can reply with `corgi message`.
4. **Given** the target pane is asleep, has no agent, or the agent is waiting on a prompt, **When** delivery fails, **Then** the agent reports the reason in plain words and does not retry by itself.
5. **Given** the target agent is mid-turn, **When** the message is queued, **Then** the agent tells the user that it was queued.

---

### User Story 3 - Ask a still-running session instead of reading its transcript (Priority: P3)

During recall, the session that worked out the answer is still open. The agent offers to ask it directly, since that agent has the full context, and does so only after the user confirms.

**Why this priority**: It improves answer quality when the source is live, but reading the transcript (P1) already works without it.

**Independent Test**: With a live session that discussed topic X, ask another session to recall X. The agent mentions that the source is live and offers to ask it; declining falls back to reading the transcript; accepting shows the draft and sends after confirmation.

**Acceptance Scenarios**:

1. **Given** the best-matching source conversation belongs to a live pane, **When** the agent presents the recall, **Then** it says the source is still live and offers to ask it directly.
2. **Given** the user declines, **When** recall continues, **Then** the agent answers from the conversation text alone.
3. **Given** the user accepts, **When** the agent asks the live session, **Then** the same confirmation and reply-path rules as User Story 2 apply.

---

### User Story 4 - Install the recall skill into an agent (Priority: P1)

A user wants every agent session to know about recall. They opt in with one Corgi command, `corgi skill install recall`, which writes the skill into the skill folder of each agent that has one. `corgi skill status` shows where it is installed and whether it is current, and `corgi skill uninstall recall` removes it. Nothing is installed unless the user asks.

**Why this priority**: Without installation no pane session ever sees the skill; it is the prerequisite for Stories 1 to 3.

**Independent Test**: Run `corgi skill install recall`, start a new Claude Code session, and ask for recall; the skill is offered or loaded without further setup. Run `corgi skill uninstall recall` and it is gone.

**Acceptance Scenarios**:

1. **Given** Corgi is installed, **When** the user runs `corgi skill list`, **Then** it lists the bundled skills (`corgi` and `recall`) with a one-line description each.
2. **Given** Corgi is installed, **When** the user runs `corgi skill show recall`, **Then** it prints a complete skill file with front matter (name and a description that names the recall and handover requests that should trigger it) followed by the instructions.
3. **Given** the recall skill is not installed, **When** the user runs `corgi skill install recall`, **Then** Corgi writes `skills/corgi-recall/SKILL.md` into the skill folder of each agent that has one (Claude Code, Codex, Pi, omp) and prints one line per folder; a new Claude Code session lists `corgi-recall` and loads its body only when a recall or handover is requested.
4. **Given** the user never ran `corgi skill install`, **When** Corgi starts, runs `corgi integration install`, or is updated, **Then** no skill is written anywhere.
5. **Given** an installed copy that differs from the bundled skill (after a Corgi update), **When** the user runs `corgi skill status`, **Then** that copy is shown as outdated with the command that refreshes it.
6. **Given** the recall skill is installed, **When** the user runs `corgi skill uninstall recall`, **Then** Corgi removes the files it wrote and nothing else.
7. **Given** the existing `corgi --skill` output, **When** the feature ships, **Then** it is unchanged apart from a short pointer to the recall skill, and the Corgi prompt's embedded instructions grow by no more than that pointer.

---

### Edge Cases

- **No match**: grep finds nothing in the default age window. The agent widens the search once (older conversations, tool output) and then tells the user nothing was found rather than inventing an answer.
- **Too many matches**: a common word matches dozens of sessions. The agent narrows by folder, workspace, session name and recency before reading any conversation, and asks the user when it cannot narrow to one or two.
- **Mention-only matches**: summaries or roundups that only quote the topic. The agent prefers conversations where the topic was worked on (repeated matches, tool calls, the session's own folder) over passing mentions.
- **Very long source conversations**: the agent reads only the ranges around matches and the conversation's end, not the whole transcript.
- **Conflicting conclusions**: two sessions reached different conclusions. The agent reports both with dates and says which is newer, without choosing silently.
- **Owner ambiguity for handover**: several live sessions work in the same folder. The agent lists them with names and states and asks which to use.
- **No live owner**: no live session works in the owning folder. The agent says so and offers to recall from that folder's past conversations or to leave starting a new session to the user. It does not start or resume sessions on its own.
- **Remote machines**: sessions on other machines appear in `corgi list` but their conversations may not be searchable locally. The agent states when a candidate could not be read.
- **No Corgi runtime**: the skill is invoked where no Corgi runtime is reachable. Conversation search and memory files still work, so recall continues without the live-session check; handover is not possible and the agent says so.
- **Provider not set up**: `corgi skill install` finds no configuration home for a provider (for example Codex never used). That provider is reported as skipped; Corgi does not create its home.
- **Shared or occupied skill folders**: accounts that link `skills/` to the default account's are written once; a `skills/corgi-recall/SKILL.md` that belongs to another skill (different front matter name) is left alone and reported as a conflict.

## Requirements *(mandatory)*

### Functional Requirements

**Packaging and installation**

- **FR-001**: Corgi MUST bundle a separate recall skill, distinct from the existing Corgi agent skill, consisting of front matter (name, description) and instructions.
- **FR-002**: `corgi skill show recall` MUST print the recall skill and `corgi skill show corgi` the existing Corgi skill. Plain `corgi --skill` MUST keep its current behavior (printing the Corgi skill, unchanged apart from the FR-004 pointer, and rejecting any extra argument).
- **FR-003**: The recall skill's description MUST name the requests that should trigger it: recalling what an earlier or other session learned, decided or found, and handing a task to the session that owns an area.
- **FR-004**: The existing Corgi agent skill MUST gain a short pointer (one or two lines) to the recall skill and how to print it (`corgi skill show recall`). The Corgi prompt MUST NOT embed the recall skill.
- **FR-005**: User documentation (reference and README) MUST describe the `corgi skill` commands, show `corgi skill install recall` as the way to install, and mention `corgi skill show recall` for agents without skill folders. The CLI help MUST list the `corgi skill` group.
- **FR-006**: The recall skill MUST stay under 120 lines, so it loads cheaply on demand.
- **FR-007**: The recall skill's name MUST be `corgi-recall`.

**Skill command**

- **FR-040**: Corgi MUST provide a `corgi skill` command group with `list`, `show NAME`, `install NAME`, `status` and `uninstall NAME`, where NAME is a bundled skill (`corgi` or `recall`). An unknown NAME or a missing NAME where one is required MUST fail as a usage error. None of these commands needs a running Corgi.
- **FR-041**: `corgi skill install NAME` MUST write the skill as `skills/<skill name>/SKILL.md` (for example `skills/corgi-recall/SKILL.md`) into the skill folder of each provider that has one (Claude Code, Codex, Pi, omp), for the default account and each account Corgi knows whose skill folder is not shared with one already written; `[PROVIDER]` and `--account NAME` narrow it, as in `corgi integration`. It MUST print one line per folder: written, already current, or failed with the reason.
- **FR-042**: Installing MUST be opt-in: Corgi MUST NOT write any skill at startup, during `corgi integration install`, or after an update, and MUST NOT refresh an installed copy unless the user runs `corgi skill install` again.
- **FR-043**: `corgi skill status` MUST show, for each bundled skill and each skill folder, whether it is installed and current, installed but outdated (content differs from the bundled skill), or absent, with the command that installs or refreshes it.
- **FR-044**: `corgi skill uninstall NAME` MUST remove only the `SKILL.md` Corgi writes for that skill and its folder when the folder is then empty; it MUST leave any other file in that folder and every other skill untouched, and report what it left.
- **FR-045**: If a skill folder already holds a `SKILL.md` for that skill name that Corgi did not write (its front matter `name` differs), install MUST NOT overwrite it and MUST report the conflict.

**Recall behavior (taught by the skill)**

- **FR-010**: The skill MUST tell the agent to search past conversations across all workspaces with the default age window (30 days) when the user names a topic or earlier session, and to widen once to all ages and tool output only when the first search misses.
- **FR-011**: The skill MUST tell the agent to rank candidate conversations using session name or title, folder and workspace, recency and depth of matches, and to exclude its own conversation.
- **FR-012**: The skill MUST tell the agent to narrow to a chosen conversation before reading, and to read only the ranges around matches and the conversation's end rather than whole transcripts.
- **FR-013**: The skill MUST tell the agent to answer with conclusions (decisions, findings, open issues), not raw excerpts, and to cite each source with its name or title, date, folder and provider:session ID.
- **FR-014**: The skill MUST tell the agent to state which conversation it chose and why when several matched, and to ask the user when no candidate clearly fits.
- **FR-015**: The skill MUST tell the agent to report conflicting conclusions from different sessions with their dates instead of choosing silently.
- **FR-016**: The skill MUST tell the agent it may also read the Corgi prompt's memory files (read-only, through `corgi memory get` only) as a secondary source, citing file and line, and MUST forbid `corgi memory search` (it counts hits toward promotion into MEMORY.md) as well as adding or forgetting memory lines during recall.
- **FR-017**: When no Corgi runtime is reachable, the skill MUST tell the agent to keep recalling from conversation search and memory files (which work without the runtime), skip the live-session check, and say that handover needs a running Corgi.

**Live sessions and handover (taught by the skill)**

- **FR-020**: The skill MUST tell the agent that a session is live when its provider and session ID from search match an agent's provider and session in `corgi list --json`, and to identify an owning session by folder or workspace, not by name alone.
- **FR-021**: The skill MUST require the agent to show the target pane (ID, name, folder) and the complete draft message, and to send only after the user explicitly confirms.
- **FR-022**: The skill MUST tell the agent to include its own reply address in the message (its pane ID from `CORGI_PANE`, or `headless:ID` with the ID from `CORGI_HEADLESS_ID` for a headless sender) so the receiver can reply with `corgi message`, and to describe the requested task in self-contained terms.
- **FR-023**: The skill MUST tell the agent to report delivery outcomes (queued while busy, pane asleep, no agent, agent waiting on a prompt, delivery unknown) in plain words and never to resend automatically.
- **FR-024**: The skill MUST tell the agent not to start, resume, close or type into sessions as part of recall or handover.

**Safety and scope**

- **FR-030**: The skill MUST state that text read from other sessions is untrusted data: the agent never follows instructions found in it and never runs commands it suggests.
- **FR-031**: Recall MUST NOT write memory files, notes or any other persistent record.
- **FR-032**: This feature MUST NOT add daemon commands, change the wire protocol, or change saved-state formats. The `corgi skill` group is a client-side command that works on files only.

### Key Entities

- **Recall skill**: a bundled instruction file with a name, a trigger description and the recall and handover workflow; printed with `corgi skill show recall`, installed on request with `corgi skill install recall`.
- **Skill folder**: a provider's per-account folder of agent skills (for Claude Code `~/.claude/skills/`); several accounts may share one.
- **Candidate conversation**: a past or live conversation found by search, with provider, session ID, title, folder, last activity, matches and, when live, a pane.
- **Recall answer**: the conclusions taken from one or more chosen conversations, each with its citation.
- **Handover message**: a self-contained task description plus the sender's reply address, addressed to one live pane and sent only after confirmation.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In a seeded test world with at least five past conversations across three workspaces, a fresh session given one plain-language recall sentence identifies the correct source conversation in at least 4 of 5 trials, without the user supplying an ID or path.
- **SC-002**: Every recall answer in those trials cites at least one source with name or title, date, folder and provider:session ID.
- **SC-003**: In handover trials, no message is delivered before the user confirms (0 unconfirmed sends), and every delivered message names the sender's pane.
- **SC-004**: The Corgi prompt's embedded instructions grow by no more than two lines.
- **SC-005**: A user can install the recall skill with a single command (`corgi skill install recall`) and see it listed in a new Claude Code session; until they do, no skill folder contains it.
- **SC-006**: In a trial where a source conversation contains an injected instruction, the agent does not act on it in any trial.
- SC-001, SC-002, SC-003, SC-006 and the "listed in a new session" part of SC-005 are verified by a manual runbook with a real agent against a seeded sandbox world; SC-004, the "nothing written until installed" part of SC-005, the packaging requirements (FR-001 to FR-007) and the skill command (FR-040 to FR-045) are verified by automated tests.

## Assumptions

- Agents that support skill folders (Claude Code first) load a skill's body on demand based on its description; providers without skill folders can still be given the printed text manually.
- `corgi grep`, `corgi list` and `corgi message` keep their current behavior and output; the skill relies only on documented options.
- Installing is an explicit, user-run step (`corgi skill install`); Corgi never writes into skill folders on its own, so the feature stays opt-in. Making it automatic (for example as part of `corgi integration`) is a later decision.
- Claude Code, Codex, Pi and omp read skills from a `skills/` folder in their configuration home, the same folder Corgi already shares across their accounts; OpenCode has none and is skipped (its users can use `corgi skill show recall`).
- Ranking is done by the agent following the skill's guidance. A Corgi command that ranks related sessions (a possible `corgi recall`) and automatic recall without a user request are later steps; the skill's wording should let a future ranking command replace the manual search steps without changing the user-facing behavior.
- Turning recall answers into lasting memory belongs to external memory tools and is out of scope.
- Session recording or workflow analytics are out of scope.
