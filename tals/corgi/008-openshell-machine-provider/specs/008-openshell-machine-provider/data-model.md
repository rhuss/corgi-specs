# Data Model: OpenShell Sandboxes as Machines

**Date**: 2026-11-11 | **Plan**: [plan.md](plan.md) | **Research**: [research.md](research.md)

Type sketches show shape and names, not final code.

## Machine profile (saved)

`src/machines.ts`. Today `Profile` is the SSH shape with no discriminator. It becomes a union:

```ts
export type Kind = "ssh" | "openshell";
interface Paths { name: string; executable: string; socket: string; home: string }
export interface SshProfile extends Paths { kind: "ssh"; target: string; bridge?: string }
export interface OpenShellProfile extends Paths { kind: "openshell"; gateway: string; sandbox: string; bridge: string }
export type Profile = SshProfile | OpenShellProfile;
```

| Field | Kind | Rule |
| --- | --- | --- |
| `name` | both | existing `machines.name()`: 1 to 48 of `[a-zA-Z0-9._-]`, not `local`; unique across both kinds |
| `kind` | both | in memory always set; on disk only in `openshell.json` (SSH rows in `machines.json` stay as they are and read as `"ssh"`) |
| `target` | ssh | unchanged |
| `gateway` | openshell | name of a configured OpenShell gateway; same character rule as `name` |
| `sandbox` | openshell | the sandbox's name at the gateway; non-empty, no control characters or whitespace, no leading `-` |
| `executable`, `socket`, `home` | both | existing `path()`: absolute, no control characters; `socket` has no `:` |
| `bridge` | ssh optional, openshell required | absolute path |

No credentials, tokens, endpoints or certificate paths are saved. The sandbox's gateway ID is not saved: a sandbox recreated under the same name is the same machine with a new daemon (spec edge case), which the daemon `instance` check already handles.

**Uniqueness**: one profile per `name`; one OpenShell profile per `(gateway, sandbox)`.

## Catalog files

Both under `remote/` in Corgi's state directory, private (0700 directory, 0600 files), edited under the existing `machines.json.lock`. Format in [contracts/catalog.md](contracts/catalog.md).

| File | Holds | Read by previous builds |
| --- | --- | --- |
| `machines.json` | SSH profiles, format unchanged | yes, unchanged |
| `openshell.json` | OpenShell profiles | no |

`machines.read()` returns SSH profiles followed by OpenShell profiles. `machines.edit(change)` reads both, applies `change` to the combined list, and writes each file only if its part changed.

## Machine (viewer)

`src/machine.ts`. `Machine.remote: boolean` stays. A `kind: "local" | machines.Kind` is added and passed to `mirror.Transport` so the controller can gate sign-in (`machine.signin(kind)` is false only for `openshell`).

## Endpoint identity

`src/openshell_path.ts`. The identity that keys the workspace cache and order scope:

```ts
[profile.name, "openshell", profile.gateway, profile.sandbox, profile.socket, profile.home]
```

The literal `"openshell"` keeps it distinct from any SSH identity `[name, target, socket, home]`.

## Sandbox (observed, never saved)

`src/openshell.ts`:

```ts
export type Phase = "ready" | "provisioning" | "stopped" | "failed" | "deleting";
export interface Sandbox { id: string; name: string; phase: Phase }
```

Read from the gateway before every dial. The mapping from OpenShell's `SandboxPhase` is in [research.md R4](research.md#r4-corgis-interface-to-openshell).

## Gateway (read from OpenShell's configuration, never saved by Corgi)

```ts
type Auth = "mtls" | "plaintext" | "oidc" | "cloudflare_jwt";
interface GatewayConfig { name: string; endpoint: string; auth: Auth }
```

Parsed once per dial from `gateways/<name>/metadata.json`. Unknown `auth_mode` values fail with `GatewaySignIn` and a diagnostic naming the mode.

## Machine state

`Status` (`machine_connection.ts`) is unchanged:

```ts
"connecting" | "online" | "stalled" | "offline" | "paused" | "incompatible" | "attention"
```

`Issue` (`machine_path.ts`) gains six members:

```ts
"error" | "auth" | "host-key" | "fatal" | "gateway" | "provisioning" | "stopped" | "denied" | "unprepared" | "missing"
```

FR-018 conditions as `(status, issue)`:

| Condition | Status | Issue | Next attempt |
| --- | --- | --- | --- |
| connecting | connecting | | |
| online | online | | |
| reconnecting | connecting, after a working link | | |
| gateway unreachable | offline | `gateway` | backoff, countdown shown |
| sandbox still being provisioned | offline | `provisioning` | backoff, countdown shown |
| sandbox stopped | attention | `stopped` | 30 s |
| authentication needed | attention | `auth` | 30 s |
| denied by policy | attention | `denied` | 30 s |
| sandbox not prepared | attention | `unprepared` | 30 s |
| incompatible build | incompatible | | never |
| sandbox missing or failed (proposed addition) | attention | `missing` | 30 s |

Transitions follow the existing Endpoint: any failed dial classifies through `path.diagnose`, a successful hello with a compatible build goes online, **Ctrl+R** forces an immediate fresh dial from any state, **Ctrl+X** goes to paused. A daemon `instance` different from the cached one forgets cached selections and held input before going online.

## Diagnostic

Not a new type. As today it is the Endpoint's `status`, `issue` and `error` (error name plus detail). `machine_diagnostics.Notice` gains a title and a suggested next step per new issue; `corgi machine status` prints the same cause and step. Texts in [contracts/states.md](contracts/states.md).

## Errors

New names thrown by `openshell.ts` and compared with `errors.is`: `GatewayUnreachable`, `GatewaySignIn`, `GatewayDenied`, `GatewayUnknown` (no such configured gateway), `GatewayRequired` (several configured, none chosen), `SandboxProvisioning`, `SandboxStopped`, `SandboxMissing`, `SandboxNotPrepared`, `SandboxRegistered` (already a machine), `InvalidSandboxName`.

## Unchanged

Runtime and viewer protocol versions, `remote_protocol`, the `__remote-info` reply, checkpoints, handoffs, the workspace cache format, and everything saved inside the sandbox.
