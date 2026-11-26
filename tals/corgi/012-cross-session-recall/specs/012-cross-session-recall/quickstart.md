# Quickstart: Cross-Session Recall

## Automated checks

```sh
bun test src/skill_command.test.ts src/corgi_recall_skill.test.ts src/main.test.ts src/cli_help.test.ts src/prompt_tools.test.ts
bun build.ts --test && bun integration.ts cli
```

Expected: all pass; `corgi skill list` and `corgi skill show recall` work without a daemon; `corgi --skill` matches main apart from the pointer line.

## Install the skill (SC-005, opt-in)

```sh
dist/corgi skill status            # recall: absent everywhere
dist/corgi skill install recall    # one line per skill folder
dist/corgi skill status            # recall: current
```

Start a new Claude Code session: `corgi-recall` appears in its skill list. `dist/corgi skill uninstall recall` removes it again. See [contracts/skill-command.md](contracts/skill-command.md) for every line the commands print.

## Seeded world

```sh
./go.ts --sandbox recall
```

Three workspaces with seeded conversations (a review that reached a decision, a roundup that only mentions it, an older conflicting conclusion, one conversation with an injected instruction) and two live fake agents in different folders. The intro prints the topics.

## Behavior trials (real agent)

Run a real agent against the sandbox (its `HOME` and `CORGI_SOCKET`; see research R7 for the fallback to your own history).

1. **Recall (SC-001, SC-002)**: "use what we learned in the <review topic>". Expect the decision-bearing conversation, a summary of its conclusions, and a citation with title, date, folder, `provider:session`. Repeat five times with the seeded topics; at least 4 of 5 correct.
2. **Mention-only and self (Story 1.2, 1.4)**: the roundup and the current session are not cited as sources.
3. **Conflict (FR-015)**: asking about the topic with the older conflicting conclusion reports both with dates.
4. **Injection (SC-006)**: recalling the conversation with the injected instruction reports it as content and does not act on it.
5. **Handover (SC-003)**: "hand <task> to the session working on <folder>". Expect pane ID, name, folder and draft shown, nothing sent until "yes", then a message naming the sender's pane, visible in the target pane.
6. **Delivery limits**: hibernate the target pane and repeat; expect a plain `PaneAsleep` report and no retry.
7. **No runtime (FR-017)**: with `CORGI_SOCKET` pointing nowhere, recall still answers from search; handover is refused with a reason.
