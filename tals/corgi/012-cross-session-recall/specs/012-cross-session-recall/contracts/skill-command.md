# Contract: `corgi skill`

```text
Usage: corgi skill COMMAND [NAME] [claude|codex|pi|omp] [--account NAME]

  list               bundled skills and what each is for
  show NAME          print a bundled skill
  install NAME       write it into each agent's skill folder
  status             where each skill is installed, current or outdated
  uninstall NAME     remove what install wrote

NAME is corgi or recall. Nothing is installed until you run install.
```

| Invocation | Output | Exit |
| --- | --- | --- |
| `corgi skill` / `corgi skill help` / `--help` | the usage above | 0 |
| `corgi skill list` | `corgi   ...description` / `recall  ...description` | 0 |
| `corgi skill show recall` | `assets/corgi-recall-skill.md` verbatim | 0 |
| `corgi skill show corgi` | `assets/corgi-skill.md` verbatim (same as `corgi --skill`) | 0 |
| `corgi skill install recall` | one line per skill folder: `✓ Claude Code  recall  written to ~/.claude/skills/corgi-recall/SKILL.md`, `· ... already current`, `✓ ... refreshed`, `✗ ... conflict: SKILL.md names another skill`, `· Codex  recall  skipped, no ~/.codex` | 0, or 1 if any line failed |
| `corgi skill status` | per skill × folder: `✓ current`, `✗ outdated: corgi skill install recall refreshes it`, `· absent: corgi skill install recall adds it`, `✗ conflict` | 0 |
| `corgi skill uninstall recall` | per folder: `✓ removed ...`, `· not in ...`, `✗ conflict: ... left`, plus `left <files>` when the folder kept other files | 0, or 1 if any line failed |
| `corgi skill show nope`, `corgi skill install`, `corgi skill frobnicate`, `--account ""`, unknown provider | usage on stderr | 2 |

`[PROVIDER]` and `--account NAME` (`default` for the default account) narrow `install`, `status` and `uninstall`. No subcommand needs a running Corgi. Nothing else in Corgi (startup, `corgi integration`, updates) writes skills.

`corgi --skill` is unchanged from main: prints the Corgi skill (now with the one-line recall pointer); any extra argument is a usage error.

Help overview gains one line (English, `assets/cli-help.txt` and `src/cli_help.ts`):

```text
  corgi skill COMMAND           list, show, install bundled agent skills
```
