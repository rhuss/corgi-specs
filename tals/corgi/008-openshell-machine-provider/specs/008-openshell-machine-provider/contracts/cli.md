# Contract: Machine Commands

Covers FR-001 to FR-004, FR-019, FR-021, FR-022. SSH forms and their output are unchanged; only additions are listed. As today, each command prints one JSON line on stdout and failures exit nonzero with a message on stderr.

## Help

```text
Machines:
  corgi machine add NAME [SSH_TARGET] [--executable /path/to/corgi]
  corgi machine add NAME --openshell [SANDBOX] [--gateway GATEWAY] [--executable /path/to/corgi]
  corgi machine list
  corgi machine status NAME
  corgi machine reconnect NAME
  corgi machine check NAME
  corgi machine remove NAME
  corgi --machine NAME [attach | open PATH | COMMAND...]
  corgi list --all-machines

SANDBOX defaults to NAME; GATEWAY to the active OpenShell gateway.
An OpenShell sandbox must already run and carry a matching Corgi build:
Corgi attaches to it and never installs, upgrades, starts or stops it.
```

## `machine add NAME --openshell [SANDBOX] [--gateway GATEWAY] [--executable PATH]`

- `SANDBOX` defaults to `NAME`. `--executable` is the Corgi inside the sandbox, default `corgi` resolved on the sandbox's PATH.
- `--gateway` defaults to `$OPENSHELL_GATEWAY`, else OpenShell's active gateway, else the only configured gateway.
- `--openshell` with an `SSH_TARGET`-style second argument is read as `SANDBOX`. `--gateway` without `--openshell` is a usage error.

Order of checks; the first failure ends the command and nothing is saved:

| Step | Failure | Message names |
| --- | --- | --- |
| name valid and unused | `InvalidMachineName`, `MachineExists` | the name |
| gateway resolves | `GatewayRequired`, `GatewayUnknown` | the configured gateway names |
| `(gateway, sandbox)` not registered | `SandboxRegistered` | the existing machine's name |
| gateway reachable and signed in | `GatewayUnreachable`, `GatewaySignIn`, `GatewayDenied` | the gateway and the repair step |
| sandbox exists and is ready | `SandboxMissing`, `SandboxStopped`, `SandboxProvisioning` | the sandbox and its phase |
| Corgi and bridge present | `SandboxNotPrepared` | what is missing (Corgi, or its connection helper) |
| builds compatible | `IncompatibleRemoteCorgi` | both builds' runtime and viewer protocol versions |
| daemon answers `hello` | existing errors | |

Success, exit 0:

```json
{"name":"dev","kind":"openshell","gateway":"local","sandbox":"corgi-dev","executable":"/usr/local/bin/corgi","socket":"/sandbox/.local/state/corgi/corgi.sock","home":"/sandbox","bridge":"/usr/local/lib/corgi/bin/corgi-remote-bridge"}
```

The daemon is started if it is not running, as for SSH. The sandbox is never started.

## `machine list`

OpenShell rows carry `kind`, `gateway` and `sandbox` in place of `target`. SSH rows are unchanged (no `kind` added, so existing consumers see identical output).

## `machine status NAME`

Reachability without changes, never starting a daemon. For an OpenShell machine the result adds the sandbox phase and, when not reachable, the state from [states.md](states.md) with its cause and next step.

```json
{"name":"dev","kind":"openshell","reachable":false,"state":"stopped","detail":"Sandbox corgi-dev on gateway local is stopped.","next":"Start it with OpenShell, then press Ctrl+R or run: corgi machine reconnect dev"}
```

Exit status follows the SSH command: 0 when reachable, nonzero otherwise.

## `machine check NAME`

For an OpenShell machine: the checks of `add` from "gateway reachable" on, against the saved profile. Reports reachability and compatibility. Never installs or upgrades on either side.

## `machine reconnect NAME`

For an OpenShell machine: re-reads the gateway sign-in and verifies the saved machine. It opens no sign-in of its own; when sign-in is needed it prints the repair step and exits nonzero.

## `machine remove NAME`

Removes the profile from `openshell.json`. Sends nothing to the gateway or the sandbox.

## `corgi --machine NAME COMMAND…` and `corgi list --all-machines`

Same commands, output and exit codes as for an SSH machine. Paths and `--cwd` resolve inside the sandbox. A command runs once and is not retried; a lost connection reports that the outcome is unknown. These never start a daemon.
