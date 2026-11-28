# Contract: CLI

Added to `assets/help.txt` (visible commands) and wired in `src/main.ts` as a lazy import, like `account`.

## `corgi voice`

```text
corgi voice [--ssh HOST] [--model NAME] [--threshold N] [--silence SECONDS]
            [--port PORT] [--device ID] [--no-filter] [--verbose]
```

- **Requirements**: stdin and stdout must be TTYs, otherwise `TerminalRequired`.
  - Unlike `attach`, it runs inside a Corgi pane too; there is no `NestedCorgi` check.
- **Target**:
  - Without `--ssh`: the runtime at the resolved socket (`CORGI_SOCKET` or the default). It must already be running; voice mode does not start a daemon.
  - With `--ssh HOST`: the remote default runtime through `corgi __voice-bridge` ([bridge-protocol.md](bridge-protocol.md)).
- **Flags**: each overrides the matching `voice.json` field for this run ([settings.md](settings.md)). `--no-filter` sets `speech_filter: false`.
- **Startup order**: validate settings, check the model is installed, check `whisper-server`, connect the link, start the server and wait for health, start capture, enter the UI. Failures before the UI print a one-line error and exit 1:

  | Condition | Message (shape) |
  | --- | --- |
  | Model missing | `corgi: voice model base.en is not installed; run: corgi voice setup --model base.en` |
  | Server binary missing | `corgi: whisper-server not found; install: brew install whisper-cpp` (platform hint) |
  | Port in use | `corgi: port 8234 is in use; set "port" in voice.json or pass --port` |
  | Daemon lacks voice | `corgi: this Corgi daemon has no voice support; reload it with: corgi reload` |
  | Remote too old | `corgi: Corgi on HOST has no voice support; install Corgi <version> or newer there` |
  | Second voice | `corgi: another voice session is already attached to this runtime` |
  | No runtime | `corgi: no Corgi runtime is running` (local) or the bridge's `no_runtime` (remote) |

- **Inside the UI**: microphone problems do not exit. They show in the UI and mark voice unavailable.
- **Exit**: `q` or Ctrl+C stops capture, stops the server (SIGTERM, then SIGKILL after 3 s), closes the link and restores the terminal. Exit status 0.

## `corgi voice setup`

```text
corgi voice setup [--model NAME]
```

1. Print a readiness report:
   - `whisper-server`: path and `--vad` support, or missing with the install hint.
   - `ffmpeg`: path, or missing with the install hint.
   - The model and the speech filter: installed, or downloading with progress (bytes, percent) on one updating line.
2. Download only what is missing (US2.2, US2.4), verified per [research.md R5](../research.md#r5-models-and-cache).

**Exit status**:
- 0 when everything is ready.
- 1 when a dependency is missing or a download fails (US2.3).
- 2 (`Usage`) for an unknown model, listing the supported names (US2.5).

## `corgi __voice-bridge` (hidden)

Run by voice mode over SSH. It speaks [bridge-protocol.md](bridge-protocol.md) on stdio. It is not listed in help.

## `corgi action voice-mute`

Available automatically through `action.parse`. It toggles voice mute on the oldest viewer, like other `corgi action` calls. Listed under "Actions:" in `corgi --help`.
