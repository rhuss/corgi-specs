# Research: OpenShell Sandboxes as Machines

**Date**: 2026-11-11 | **Spec**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md)

Sources: the Corgi worktree at `170454d3`, the OpenShell checkout at v0.1.2 (`6648bd0c2`), and the v0.1.8 `openshell.proto` and TypeScript SDK read from GitHub. Nothing was run against a live gateway. Decisions that depend on live behavior are marked **needs spike** and listed in [Spikes](#spikes).

## R1. Where a second machine kind plugs in

**Decision**: implement an OpenShell `machine_path.Factory` (`src/openshell_path.ts`) beside `sshPath`. The `Endpoint` in `machine_connection.ts` (link, numbered requests, held input, stall detection, racing, backoff) is reused unchanged apart from R7.

**Rationale**: `machine_path.ts` already says "what differs from one way of reaching a daemon to another stays here". `Path` has exactly the members a transport must supply: `open(kind)`, `stallMs`, `races`, `upload`, `diagnose`, `progress`, `close`. Everything that gives SSH machines exactly-once input and session resume sits above it and does not know SSH.

**Alternatives considered**: a new provider-neutral transport layer under `Path` (rejected: bends the shared design around OpenShell, against the spec's design rule); a generated SSH alias (rejected in the brainstorm: disabled host-key checks, and `machine add` would try to install).

**SSH call sites outside `Path`** that need a dispatch on machine kind: `machines.discover`, `machines.execute`, `machines.image`, `machines.listing`, `machine_cli.check`, `machine_cli` `reconnect`, `machine_setup.reconcile` (SSH only, never called for OpenShell), `main.ts` `--machine` routing, `machine_viewer.ts` (maps every profile to `sshEndpoint`).

## R2. The byte stream to the daemon

**Decision**: one `ExecSandboxInteractive` stream per connection, running the existing bridge inside the sandbox with `tty: false`, `noLoginShell: true` and no execution timeout:

```text
[profile.bridge, profile.socket]                              # daemon expected running
[profile.executable, "__remote-bridge", profile.socket]        # start = true
[profile.executable, "__remote-bridge", "--running", socket]   # fallback, start = false
```

`daemon_transport.Remote` keeps its job (a private local Unix socket per tunnel, `Preamble` stripping up to `corgi-bridge-v1`, bounded stderr for diagnostics) and takes a channel opener instead of building `ssh` arguments itself. The SSH opener wraps `spawn("ssh", …)`; the OpenShell opener wraps `execInteractive`. Stdin is written in frames of at most 64 KiB (the gateway rejects messages over 1 MiB). The bridge's exit code arrives in band as `ExecSandboxExit`: 3 means nothing is listening, 126/127 mean the sandbox is not prepared.

**Rationale**: this is the transport the brainstorm chose, it keeps the daemon on its private Unix socket (FR-012), and it reuses the bridge, preamble and `rpc.Connection` code without change. Closing the request stream sends EOF to the bridge while output stays open, which matches how the bridge is used over SSH.

**Alternatives considered**:
- `ForwardTcp` to a loopback TCP listener of the daemon. Rejected: needs a TCP listener in the sandbox (the daemon only has a Unix socket; `ForwardTcp` has no Unix target), a per-token limit of 3 connections, and a `CreateSshSession` token that gateway interceptors can deny separately.
- `ForwardTcp` with the `ssh` target plus an SSH client in process. Rejected: this is the generated-SSH route in another form.
- No socket-forwarding fallback for profiles without `bridge`: an OpenShell profile always has a bridge; a sandbox without one is "not prepared".

## R3. The SDK dependency

**Decision**: depend on `@nvidia/openshell-sdk`, pinned to an exact version, imported by exactly one module (`src/openshell.ts`) through a dynamic `import()` so that local-only and SSH-only use never loads it. The rest of Corgi sees Corgi's own narrow interface (R4), not SDK types.

**Rationale**: the user chose the official interface in process. Confining it to one file bounds the cost of the weekly pre-1.0 API changes and lets tests substitute a fake.

**Facts that make this a risk**:
- Published on GitHub Packages only. Installing needs `@nvidia:registry=https://npm.pkg.github.com` and a token with `read:packages`, for every contributor and for CI. Corgi has no `.npmrc` today and two runtime dependencies.
- ESM, Apache-2.0, `engines.node >= 20.3`. Dependencies: `@bufbuild/protobuf`, `@connectrpc/connect`, `@connectrpc/connect-node` (all on public npm, no native modules). Transport is gRPC over `node:http2`.
- Bun support is unconfirmed. There is a report of `NGHTTP2_FRAME_SIZE_ERROR` from connect-node bidirectional streams under Bun. Corgi builds with `bun build --compile` on Bun 1.4.4. **Needs spike S1.**
- The README asks for SDK and gateway from the same release.

**Alternatives considered**:
- Vendor the Apache-2.0 `openshell.proto` and generate stubs, using `@connectrpc/*` from public npm directly. Removes the GitHub Packages problem and keeps everything in process, but it is no longer "the official SDK" and Corgi owns the generated code. This is the fallback if the maintainer rejects a GitHub Packages dependency. It does not help with S1, since the transport is the same.
- Wait for the public npm release the SDK README announces.
- Shell out to the `openshell` CLI. Rejected by the user.

**Open question for the maintainer** (carried from the spec): is a GitHub Packages dependency acceptable?

## R4. Corgi's interface to OpenShell

**Decision**: `src/openshell.ts` exposes:

```ts
export type Phase = "ready" | "provisioning" | "stopped" | "failed" | "deleting";
export interface Sandbox { id: string; name: string; phase: Phase }
export interface Channel {
  write(bytes: Uint8Array): void; end(): void; close(): void;
  readonly stdout: AsyncIterable<Uint8Array>; readonly stderr: AsyncIterable<Uint8Array>;
  readonly exit: Promise<number>;
}
export interface Gateway {
  sandbox(name: string): Promise<Sandbox>;
  exec(name: string, command: string[], signal?: AbortSignal): Promise<Channel>;
  close(): void;
}
export function gateway(name: string, fresh: boolean): Promise<Gateway>;
export function gateways(): string[];     // configured names
export function active(): string | null;  // $OPENSHELL_GATEWAY, else active_gateway
```

SDK phases map once, here: `READY` to `ready`; `PROVISIONING`, `STARTING`, `UNKNOWN`, `UNSPECIFIED` to `provisioning`; `STOPPING`, `STOPPED`, `SUSPENDING`, `SUSPENDED`, `COMPLETED` to `stopped`; `ERROR` to `failed`; `DELETING` to `deleting`. gRPC failures are rethrown as named errors (R6).

**Rationale**: follows AGENTS.md ("wire values are normalized once", "a closed set of names is a string union"), and gives unit and integration tests one seam to fake.

## R5. Gateway configuration and sign-in

**Decision**: Corgi reads the OpenShell CLI's configuration, read only, each time it dials:

- Gateway name: the profile's `gateway`. At registration it defaults to `$OPENSHELL_GATEWAY`, else `active_gateway`, and must be given when neither resolves and more than one gateway is configured.
- `$XDG_CONFIG_HOME/openshell/gateways/<name>/metadata.json` for `gateway_endpoint` and `auth_mode` (`mtls`, `plaintext`, `oidc`, `cloudflare_jwt`), with `/etc/openshell` as fallback.
- `mtls/{ca.crt,tls.crt,tls.key}` for mTLS, `oidc_token.json` (`access_token`, `expires_at`) for OIDC, `edge_token` for Cloudflare.

Corgi never refreshes or writes tokens. A missing or expired credential, or `UNAUTHENTICATED` from the gateway, is the authentication-needed state; the diagnostic tells the user to sign in to the gateway with the OpenShell CLI. Because credentials are re-read on every attempt, the 30-second recheck (FR-020) recovers an open viewer after the user signs in.

**Rationale**: the TypeScript SDK reads no CLI configuration (the Python and Go ones do), so Corgi has to. Refreshing with the stored refresh token would race with the CLI and can invalidate its token where the issuer rotates refresh tokens. Read-only keeps OpenShell the owner of sign-in (deviations table, Trust row).

**Consequence to document**: on OIDC gateways the access token expires on the issuer's schedule and only the CLI renews it, so new connections can hit the authentication-needed state more often than the user expects. Established streams are unaffected as far as the code shows (the token is checked when a stream opens). Local Docker, Podman and VM gateways default to mTLS and do not have this problem.

**Alternatives considered**: implementing refresh in a custom `OidcTokenProvider` (deferred; revisit if expiry proves annoying in practice); a Corgi-owned sign-in (rejected: duplicates the CLI and FR-023's intent).

**To confirm during implementation**: the exact CLI command to print in the diagnostic, and the `cloudflare_jwt` file format.

## R6. Machine states

**Decision**: keep `machine_connection.Status` as it is and extend `machine_path.Issue`:

```ts
export type Issue = "error" | "auth" | "host-key" | "fatal"
  | "gateway" | "provisioning" | "stopped" | "denied" | "unprepared" | "missing";
```

`openshell.ts` throws named errors; `openshell_path.diagnose` maps them by name:

| Observed | Error name | Issue | Status | Retry |
| --- | --- | --- | --- | --- |
| gRPC `UNAVAILABLE`, connection refused, TLS failure before any reply | `GatewayUnreachable` | `gateway` | offline | backoff 0, 1, 2, 4, 8, 15 s |
| phase `provisioning`; `FAILED_PRECONDITION` "sandbox is not ready"; `UNAVAILABLE` "supervisor relay failed"; `DEADLINE_EXCEEDED` relay timeout | `SandboxProvisioning` | `provisioning` | offline | backoff |
| phase `stopped` | `SandboxStopped` | `stopped` | attention | every 30 s |
| credentials missing or expired; `UNAUTHENTICATED` | `GatewaySignIn` | `auth` | attention | every 30 s |
| `PERMISSION_DENIED` | `GatewayDenied` | `denied` | attention | every 30 s |
| bridge or `corgi` exits 126/127, or `__remote-info` has no `bridge` | `SandboxNotPrepared` | `unprepared` | attention | every 30 s |
| `NOT_FOUND`; phase `failed` or `deleting` | `SandboxMissing` | `missing` | attention | every 30 s |
| hello or info with other protocol versions | `IncompatibleRemoteCorgi` (existing) | `fatal` | incompatible | never |
| bridge exits 3 with `--running`, stream reset, anything else | (existing names) | `error` | offline | backoff |

`dial` calls `Gateway.sandbox()` before `exec`, so a stopped or provisioning sandbox is identified by its phase and not guessed from an exec failure.

**Rationale**: `Status` already separates "retries on its own" (offline) from "needs the user" (attention) and "never" (incompatible); the sandbox-specific causes are reasons, which is what `Issue` is. This adds no parallel state machine and gives every FR-018 condition a distinct value to derive a label and diagnostic from. connecting, online and reconnecting are the existing statuses.

**Found beyond the spec**:
- `missing` (sandbox deleted, failed, or being deleted) is an eleventh condition FR-018 does not list. Reporting it as "stopped" would send the user to the wrong fix. Proposed addition to FR-018.
- "Denied by policy" is, in OpenShell terms, a gateway authorization denial (scope or workspace role). Sandbox policy has no rule for exec. The label stays user-facing; the diagnostic says the gateway refused access and names the gateway's message.
- v0.1.8 adds suspend and resume. Suspended is shown as stopped.

## R7. Changes inside the shared connection code

**Decision**: three small changes in `machine_connection.ts`, each kind-neutral:

1. Which issues retry with backoff: today `issue === "error"`. Becomes a `machine_path.retries(issue)` helper returning true for `error`, `gateway`, `provisioning`.
2. Labels: `connectionStatus()` and `description()` derive the header text from the issue through one table (`! auth`, `! stopped`, `! denied`, `! not prepared`, `! missing`, `! error`; `gateway` and `provisioning` show the countdown with their reason).
3. Wording that names SSH ("trying a fresh SSH connection", "opening SSH connection") comes from `path.progress()` so each path words its own.

**Rationale**: minimal, and it keeps SSH behavior byte for byte (`ssh.failure` still returns only `auth`, `host-key`, `error`).

## R8. Recovery mechanics on this channel

**Decision**: the equivalents of the SSH mechanics are:

| SSH machine | OpenShell machine |
| --- | --- |
| Shared ControlMaster per lane | One `Gateway` (one HTTP/2 session) per gateway name, shared by its machines' control and data streams |
| `fresh` path (`-S none`) | A new `Gateway` with its own HTTP/2 session, not placed in the shared cache |
| Race a fresh path beside a silent one (`races: true`) | Same: `races: true`; the raced path uses a fresh `Gateway` |
| Separate uncompressed data master | A second exec stream on the same session; `rpc.Connection` compression as for SSH |
| ssh stderr for diagnostics | Named gRPC error plus bridge stderr, capped at 4096 bytes |
| `stallMs` learned from round trips | Same (`stats.stallMs`) |

A shared `Gateway` whose session fails is dropped from the cache so the next dial builds a new one. The SDK sends no HTTP/2 keepalive pings; the viewer stream's 1000 ms heartbeat keeps the control stream busy and the Endpoint's stall detection covers a silent one.

**Rationale**: FR-013 to FR-016 need equivalent outcomes, not identical mechanics. All of the outcome logic is in `Endpoint`; the path only has to offer a "share nothing" dial, which a new client gives.

**Needs spike S3**: whether a fresh HTTP/2 session really is independent of a stalled one under Bun, and how long a dead session takes to fail.

## R9. Daemon start and survival

**Decision**: as on SSH. A viewer dial passes `start = !shut_down`; the bridge command `corgi __remote-bridge SOCKET` runs `ensureServer` when nothing is listening. `machine status`, remote commands and listings pass `start = false`.

**Risk**: OpenShell's supervisor kills the exec's process group when its channel closes ("Channel ownership defines the exec lifetime"). Corgi spawns its daemon with `detached: true` and `unref()` (`src/main.ts:113`), which puts it in its own session and process group, so it should survive. Whether it does, on each sandbox driver, and whether inherited stdio keeps the exec open, is unverified. **Needs spike S2.** If the daemon is killed, attach-only still works when the prepared image starts the daemon itself, and the documentation would then require that; this would change the first edge case in the spec.

## R10. The saved catalog

**Decision**: OpenShell profiles live in a second file, `remote/openshell.json`, next to `remote/machines.json`, with the same shape (`{"version":1,"machines":[…]}`) and each row carrying `"kind":"openshell"`. `machines.json` is not changed at all. In memory, `machines.read()` returns one list of a discriminated union (`kind: "ssh" | "openshell"`), SSH rows first, and `machines.edit()` takes the existing `machines.json.lock` and writes whichever file changed.

**Rationale**: `machines.read()` in released builds throws `InvalidMachineCatalog` for the whole file on any row without a string `target`, and on any `version` other than 1. An OpenShell row in `machines.json`, or a version bump, would therefore take the user's SSH machines away on a previous build, which breaks SC-007. Released builds also rebuild rows from known fields, so a `kind` field added to an SSH-shaped row would be erased by the next edit and the row then dialed as an SSH target, which is exactly what FR-005 forbids. A file old builds never open satisfies FR-005, FR-006 and SC-007 with no migration.

**Alternatives considered**: bump `machines.json` to version 2 (old builds lose all machines); add `kind` plus a dummy `target` (old builds would try to SSH to it).

**Rules**: names are unique across both files. If a previous build later adds an SSH machine with a name already used in `openshell.json`, the SSH profile wins and the OpenShell row is reported once as shadowed. A row in `openshell.json` whose `kind` is not `"openshell"` is skipped, so a later machine kind can share the file.

**Saved formats**: the catalog is not covered by the schema snapshots in `src/fixtures/` today; coverage is `machines.test.ts`, which is extended. No checkpoint, handoff or wire format changes, and no protocol version changes.

## R11. Registration and the machine commands

**Decision**: one new flag on the existing command.

```sh
corgi machine add NAME --openshell [SANDBOX] [--gateway GATEWAY] [--executable PATH]
```

`SANDBOX` defaults to `NAME`. Steps: validate; refuse a name in use; refuse a `(gateway, sandbox)` pair already registered, naming the existing machine; resolve the gateway (R5); `Gateway.sandbox()` and classify the phase; exec `EXECUTABLE __remote-info` (default `corgi`, resolved on the sandbox's PATH) and parse with the existing `machines.info`, which enforces the protocol rule; require `bridge`; open a tunnel and `hello`; save. Nothing is installed at any point; `machine_setup.reconcile` is not called.

| Command | OpenShell behavior |
| --- | --- |
| `list` | adds `kind`, `gateway`, `sandbox` to each OpenShell row |
| `status NAME` | as SSH: reachability, never starts a daemon; adds the sandbox phase |
| `check NAME` | reachability and compatibility only; never reconciles (deviation: Machine check) |
| `reconnect NAME` | verifies the saved machine; opens no sign-in, and prints the repair step when sign-in is needed (deviation: Trust) |
| `remove NAME` | forgets the profile only |
| `--machine NAME …`, `list --all-machines` | exec `EXECUTABLE __remote-run SOCKET …` through the gateway instead of `ssh` |

Details in [contracts/cli.md](contracts/cli.md).

**Rationale**: the spec leaves the spelling to planning and the brainstorm's example used `--openshell`. A flag keeps one `add` command and one catalog of names.

## R12. Image upload

**Decision**: `Path.upload` for an OpenShell path opens an exec stream on a fresh `Gateway` running `EXECUTABLE __remote-image SOCKET INSTANCE MIME`, writes the image to stdin in 64 KiB frames, and parses stdout with the existing `image_upload.Receipts`. Same 32 MiB limit, validation, 30-second inactivity timeout and `AbortSignal` cancellation.

**Rationale**: the remote helper and its receipt protocol are transport-neutral already; only the process that carries stdin and stdout differs. OpenShell has no file-upload RPC, so exec is the machine's own channel (FR-011).

## R13. Account sign-in and agent management

**Decision**: `machine.Machine` and `mirror.Transport` carry the machine kind; the controller hides "add account" and "sign in" where the kind is `openshell` and keeps the read-only account, model and usage rows the daemon reports. The gate is one predicate, `machine.signin(kind)`.

**Rationale**: there is no per-machine gating today (sign-in always runs on the shown machine's daemon), so FR-023 needs one. A predicate on kind is the smallest gate and reads the kind, not a label.

## R14. Testing

**Decision**:
- **Unit**: `openshell.test.ts` (phase and error mapping, gateway configuration parsing, stdin chunking), `openshell_path.test.ts` (diagnose table, fresh versus shared gateway), `machines.test.ts` (two files, uniqueness, shadowing, unknown kind skipped, `machines.json` untouched by OpenShell edits), `machine_connection.test.ts` (scheduling for the new issues), `machine_cli.test.ts`, `machine_diagnostics.test.ts`. Fakes implement `openshell.Gateway`.
- **Integration**: `tests/openshell.test.ts` against `dist/corgi-test`, where a test-build-only switch (`CORGI_OPENSHELL_LAB`, following `CORGI_REMOTE_LAB`) replaces the SDK with a fake gateway whose "sandbox" is a second local daemon with its own state directory and whose exec spawns local processes. A control file sets phase, sign-in, denial and reachability, and a fault hook stalls or cuts streams. It reuses the cases of `tests/remote.test.ts` that are about outcomes (held input, exactly once, pause and retry, daemon replacement, local responsiveness).
- **Live**: `bun integration.ts openshell-live`, skipped unless `CORGI_OPENSHELL_SANDBOX` names a running prepared sandbox. Not part of CI.
- **By hand**: `./go.ts --sandbox openshell` seeds a world with the fake gateway.

**Rationale**: mirrors how SSH machines are tested (real `sshd` plus `TcpFault`), within what CI can run. A real gateway needs a container runtime and a GitHub Packages token, so it stays opt-in.

## R15. Inside a prepared sandbox

**Facts**: processes run as user `sandbox` (or the image user; root is rejected). `HOME` is the working directory, `/sandbox` by default. The working directory and `/tmp` are writable; `/usr`, `/bin`, `/etc` are read-only; other paths are inaccessible. `AF_UNIX` sockets are allowed. Stop and delete kill all processes.

**Decision**: Corgi takes `socket`, `home`, `executable` and `bridge` from `__remote-info`, as for SSH, and assumes nothing about paths. The documentation's "prepared sandbox" section states: Corgi and `corgi-remote-bridge` at a read-only path on PATH, the same build as the local one, the agent programs, and a writable state directory (under the working directory if state should survive a stop and start).

## Spikes

These gate implementation and are the first tasks. Each needs a reachable gateway, a prepared sandbox and a GitHub Packages token, none of which were available during planning.

| ID | Question | If it fails |
| --- | --- | --- |
| S1 | Does `@nvidia/openshell-sdk` (connect-node over `node:http2`) run bidirectional exec streams under Bun 1.4.4, and inside a `bun build --compile` binary, for megabytes of traffic in both directions? | Report upstream to Bun or connect; evaluate a Bun-native HTTP/2 transport for connect behind `openshell.ts`; the feature is blocked until one works |
| S2 | Does a daemon started by `corgi __remote-bridge` survive the end of its exec stream, on the Docker and Podman drivers? | Require the image to start the daemon; change the spec's first edge case and R9 |
| S3 | Is a second client's HTTP/2 session independent of a stalled one, and how quickly does a cut session report failure? | Tune `stallMs` and race timing for this path; add client-side keepalive if connect-node allows it |
| S4 | What do `UNAUTHENTICATED`, `PERMISSION_DENIED`, a stopped sandbox and a restarted gateway look like to the SDK in practice (`connectCode`, messages)? | Adjust the table in R6 |

## Open questions carried forward

- Maintainer: is an OpenShell machine kind wanted, and is the GitHub Packages dependency acceptable (R3)?
- Spec: add `missing` to FR-018 (R6)?
- Spec: reword "denied by policy" as "access denied by the gateway" (R6)?
