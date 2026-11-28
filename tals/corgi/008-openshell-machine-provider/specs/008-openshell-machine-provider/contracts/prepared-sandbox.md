# Contract: Prepared Sandbox

What Corgi expects inside a sandbox it attaches to. Building such an image is outside this feature; this is what the user documentation states and what registration checks.

## Required

| Item | Checked by | Failure |
| --- | --- | --- |
| A Corgi executable, on the sandbox user's PATH or at the path given with `--executable` | `EXECUTABLE __remote-info` runs | not prepared |
| The native `corgi-remote-bridge` shipped with that Corgi | `__remote-info` reports `bridge` | not prepared |
| The same runtime and viewer protocol versions as the local build | `__remote-info`, then `hello` | incompatible build |
| A writable directory for Corgi's state and socket | the daemon starts and answers | connection error with the daemon's message |
| Unix sockets permitted for the sandbox user | same | same |

## Expected, not checked

- The agent programs the user wants (Claude Code, Codex, and so on). The agent picker shows what the sandbox's daemon finds.
- Credentials for those agents, supplied by OpenShell providers. An agent without credentials fails in its own terminal.
- Network policy that lets those agents reach their services.
- State that should survive a sandbox stop and start lives under the sandbox's persistent working directory. Whether it survives depends on the image and the driver.

## Commands Corgi runs inside the sandbox

All through the gateway's exec, as the sandbox user, without a login shell and without a terminal:

```text
EXECUTABLE __remote-info
BRIDGE SOCKET
EXECUTABLE __remote-bridge [--running] SOCKET
EXECUTABLE __remote-image SOCKET INSTANCE MIME
EXECUTABLE __remote-run SOCKET COMMAND…
```

These are the commands an SSH machine receives. Corgi runs nothing else, writes no file outside what its own daemon and helpers write, and installs nothing.

## Open point

Whether a daemon started by `__remote-bridge` outlives the exec stream that started it is spike S2 in [research.md](../research.md#spikes). If it does not, this contract gains a required item: the image starts the Corgi daemon itself.
