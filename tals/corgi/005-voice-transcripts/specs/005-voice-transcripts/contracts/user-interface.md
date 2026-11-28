# Contract: User-Facing Interface

What `corgi voice` exposes for recording. Tests and docs are written against this.

## CLI

```text
corgi voice [--ssh HOST] [--model NAME] [--device ID] [--threshold N] [--silence SECONDS]
            [--port PORT] [--no-filter] [--transcripts DIR] [--verbose]
```

- `--transcripts DIR`: transcript folder for this run; relative `DIR` resolves against the current directory. A missing value is a usage error (exit 2).

## voice.json additions

```json
{
  "transcripts": "~/Notes/transcripts",
  "recording": {
    "threshold": 30,
    "silence": 1.0,
    "max_chunk": 10,
    "pause_break": 2.0
  }
}
```

| Field | Default | Range | Bad value |
|---|---|---|---|
| `transcripts` | `$XDG_DATA_HOME/corgi/transcripts` or `~/.local/share/corgi/transcripts` | absolute or `~/` path | notice `voice.json: "transcripts" must be an absolute folder or start with ~/; using the default` |
| `recording.threshold` | follows the dictation threshold | integer 0..100 | notice naming `recording.threshold`, follows dictation |
| `recording.silence` | 1.0 | 0.5..10 | notice, 1.0 |
| `recording.max_chunk` | 10 | 5..30 | notice, 10 |
| `recording.pause_break` | 2.0 | 0.5..30 | notice, 2.0 |
| `recording` (not an object) | | | notice `voice.json: "recording" must be an object; using defaults` |
| `pause_break <= silence` | | | notice `voice.json: recording "pause_break" is not longer than "silence", so every passage starts a new contribution` (values kept) |
| `silence` changed during a recording to `pause_break` or more | | | history row `✗ recording "pause_break" (P s) is not longer than "silence" (S s), so every passage starts a new contribution` |

## Keys in the voice window

| Key | State | Effect |
|---|---|---|
| `r` | no recording | open the filename prompt |
| `r` | recording | pause |
| `r` | paused | resume |
| `R` | recording or paused | stop and close the file |
| `v` | recording or paused | open/close the reading view |
| `v` | no recording | status: "The reading view needs a recording: press r" |
| `Esc` | reading view | close it |

Filename prompt: printable text edits the name (initially the suggested name, all of it replaced by the first typed character), `Backspace` deletes, `Ctrl+U` clears, `Enter` starts, `Esc` cancels. Below the field one line shows the resolved path, or `appends to the existing file`, or the refusal reason (`name is empty`, `stays inside the transcript folder: remove ..`).

Reading view: `j`/`k`, `↓`/`↑` one line; `Ctrl+D`/`Ctrl+U` half page; `Ctrl+F`/`Ctrl+B`, `PgDn`/`PgUp` page; `g` oldest; `G`/`End` newest and follow. `m`, `+`/`-`, wheel, `r`, `R`, `q` keep working.

Footer (left to right, dropped from the right when narrow): `m mute`, `q quit`, `r record|pause|resume`, `R stop` (only with a recording), `v read|back` (only with a recording), `?`, `+ -`, `f`, `d`, `j k`. In the reading view while not following: `N new below · G`.

## Mode row

`Mode:  Listening  ● REC` (REC in the `hot` token, bold) while recording; `Mode:  Listening  ⏸ paused` (`warm`) while paused; `MUTED` replaces `Listening` as today.

## History rows

| Glyph | Style | Label |
|---|---|---|
| `●` | `muted` | `text · recorded, not typed (REASON)` |
| `●` | `muted` | `text · recorded (no answer in time; may have been typed)` |
| `○` | `quiet` | `recording started: PATH` / `paused` / `resumed` / `stopped: PATH` |
| `✗` | `warm` | `recording stopped: REASON` / `N passages did not finish in time` |

## Transcript file

UTF-8 text. One passage per line, `\n` line endings. One empty line before each passage that starts a contribution, never at the start of a new file. A new file has mode 0600 and created folders 0700; an existing file keeps its permissions. Example:

```text
Okay, so let's go over the plan for today.
First the release notes.

Sounds good. I have a question about the schedule.

Sure, go ahead.
```

## Exit messages (stderr, after the window closes)

- `corgi: N passages of TRANSCRIPT-PATH did not finish in time and are not in the transcript`
