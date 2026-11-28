# Contract: Voice bridge (stdio over SSH)

- **Started by**:
  ```sh
  ssh -T -o ServerAliveInterval=2 -o ServerAliveCountMax=2 [-o BatchMode=yes] HOST \
    "sh -c 'exec \"\$(command -v corgi || echo \$HOME/.local/bin/corgi)\" __voice-bridge'"
  ```
  - `BatchMode=yes` is added on reconnects only.
  - `CORGI_VOICE_SSH` overrides the `ssh` executable (tests).
- **Framing**: one JSON object per line on stdin (local to bridge) and stdout (bridge to local). The bridge writes nothing else to stdout; diagnostics go to stderr, which voice mode keeps for its error messages.
- **No audio**: no message carries audio (FR-015).

## Handshake

On start, the bridge resolves the default socket, sends `hello` and checks `hello.capabilities` for the voice ops. It then writes exactly one line:

```json
{ "type": "ready", "corgi": "<version>", "bridge": 1 }
```

or

```json
{ "type": "refused", "reason": "no_runtime" | "daemon_lacks_voice" | "bridge_version", "detail": "…" }
```

and exits.

If the process exits before either line, voice mode reads the exit status and stderr:
- Status 2 with `unknown command`: the remote binary is too old (FR-017).
- Status 127, or `not found`: Corgi is not installed on the host.
- Anything else: an SSH failure, shown with ssh's stderr.

## Requests (local to bridge)

```json
{ "id": 1, "op": "voice.watch" | "voice.set" | "voice.type", "...": "fields as in daemon-protocol.md, without protocol/voice_id" }
{ "id": 0, "op": "ping" }
```

- The bridge adds `protocol` and `voice_id` itself.
- It runs each request on its own short-lived daemon connection, except `voice.watch`, which keeps one connection for the session. It enforces the same 2 s bound.

## Replies and events (bridge to local)

```json
{ "id": 1, "ok": true, "...": "reply fields" }
{ "id": 1, "ok": false, "err": "NoViewer" }
{ "type": "pong" }
{ "type": "voice.muted", "muted": true }
{ "type": "voice.viewer", "viewer": true, "focus": "dictation" }
{ "type": "closed", "reason": "runtime_gone" }
```

## Liveness

- The local side sends `ping` every 1 s.
- The bridge exits when stdin closes or when no ping arrives for 3 s. Exiting closes the watch connection, so the daemon drops the presence.
- The local side treats 3 s without `pong`, or EOF, as a lost link (FR-016).
