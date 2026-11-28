# Quickstart: Validating Voice Transcript Recording

## Prerequisites

- This branch built (`bun build.ts --no-native` is enough for voice mode), whisper.cpp and ffmpeg installed, `corgi voice setup` done.
- A Corgi runtime running locally (for the typing parts), and a terminal for `corgi voice`.

## Automated checks

```sh
bun test src/voice        # unit tests: transcript file, turns, tuning, settings, session, ui
bun typecheck.ts          # types and formatting
```

Key unit scenarios (see `data-model.md` for the rules):
- Transcript file: new file has no leading blank line; appended file gets exactly one blank line, adds a missing final newline, and reuses an existing trailing blank line; file mode 0600.
- Turns: gap above `pause_break` starts a contribution; capped segments continue it; leading `-`, `–`, `—` + space starts one and is stripped; first passage after resume starts one.
- Session: muted + recording writes but does not type; muted + paused drops audio; viewer loss mid-passage marks `recorded (no viewer attached)`; a full typing backlog still writes.
- Tuning: recording values apply on start and dictation values return on stop; threshold follows dictation until adjusted during a recording.
- Settings: each new field falls back with its own notice; `pause_break <= silence` warns.

## Manual walkthrough

1. `XDG_DATA_HOME=$(mktemp -d) corgi voice` → press `r` → the prompt suggests `transcript-<timestamp>.txt` → Enter. `REC` shows in the Mode row.
2. Say two sentences with a short pause, wait 3 s, say a third. The file under `$XDG_DATA_HOME/corgi/transcripts/` holds three lines, with a blank line before the third.
3. Press `m` (muted), speak: the file grows, the focused Corgi pane receives nothing, the history shows `●` rows "recorded, not typed (muted)".
4. Press `r` (paused), speak: history shows the passage; the file does not grow. Press `r` again to resume.
5. Press `v`: blocks with start times and alternating gutter colors. Scroll up with `k`, speak: the footer counts new blocks; `G` follows again. `Esc` closes.
6. Press `R`: the indicator goes away and the history names the file. Press `r` and enter the same name: the prompt says it appends.
7. `corgi voice --transcripts ./t` → record → the file lands in `./t/`.
8. With `--ssh HOST`: record, then check that nothing was created under the host's data folder.
