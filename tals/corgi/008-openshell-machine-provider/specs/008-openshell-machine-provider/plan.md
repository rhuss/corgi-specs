# Implementation Plan: OpenShell Sandboxes as Machines

**Branch**: `008-openshell-machine-provider` | **Date**: 2026-11-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/008-openshell-machine-provider/spec.md`

## Summary

Add a second kind of remote machine, an OpenShell sandbox, that behaves as an SSH machine does except for the deviations the spec lists. Corgi attaches to a running, prepared sandbox and never installs into it or changes its lifecycle.

The existing seam is `machine_path.Path`: the `Endpoint` above it owns session resume, numbered requests, held input, stall detection and backoff, and knows nothing about SSH. An OpenShell path opens one gateway exec stream per connection and runs the existing `corgi-remote-bridge` inside the sandbox, so the daemon stays on its private Unix socket and the wire protocols do not change. The OpenShell SDK is confined to one module. OpenShell profiles are saved in a second catalog file so that previous builds, which reject any row they do not understand, keep their SSH machines and never see a sandbox.

Four questions about live behavior (the SDK under Bun, daemon survival after an exec ends, independence of a second HTTP/2 session, real error codes) could not be answered without a gateway. They are spikes that gate the rest; see [research.md](research.md#spikes).

## Technical Context

**Language/Version**: TypeScript on Bun 1.4.4; the native layer (Zig 0.17.0, `corgi-remote-bridge` in C) is unchanged

**Primary Dependencies**: new: `@nvidia/openshell-sdk` pinned exactly (0.1.8 at planning time; brings `@connectrpc/connect`, `@connectrpc/connect-node`, `@bufbuild/protobuf`), from GitHub Packages. Existing: `@earendil-works/pi-tui`, `marked`

**Storage**: JSON files in Corgi's state directory: `remote/machines.json` (unchanged) and new `remote/openshell.json`. OpenShell's own configuration under `$XDG_CONFIG_HOME/openshell/` is read, never written

**Testing**: `bun test src` (unit, tests beside the code), `bun integration.ts` suites against `dist/corgi-test` (new `openshell` suite on a fake gateway, optional `openshell-live`), `bun typecheck.ts`

**Target Platform**: macOS and Linux for the viewer and CLI; Linux inside the sandbox

**Project Type**: terminal application: daemon, viewer and CLI in one binary

**Performance Goals**: local actions answer within 1 s during any sandbox outage (SC-003); registration to first keystroke under 2 minutes (SC-001); typing latency comparable to an SSH machine on the same link

**Constraints**: gateway messages at most 1 MiB (stdin framed at 64 KiB); no network listener for the daemon; no generated SSH configuration; no OpenShell CLI subprocess; no write to OpenShell configuration, policy, providers or sandbox lifecycle; SSH behavior and `machines.json` byte-identical; SDK not loaded unless an OpenShell machine exists

**Scale/Scope**: a handful of sandbox machines per user across one or more gateways; at least 5 agents in 2 workspaces per sandbox (SC-002); roughly 2 new source modules, 10 touched, 1 new integration suite, 1 new document

**Unresolved until the spikes run**: SDK bidirectional streaming under Bun and in the compiled binary (S1); daemon survival after the starting exec ends (S2); independence of a second HTTP/2 session (S3); observed error codes (S4). Each has a stated fallback in research.md. S1 has none that keeps the feature in scope: if the gRPC transport cannot work under Bun, the feature is blocked.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is the unfilled template, so there are no ratified principles to check. The gates below are the project's written rules in `AGENTS.md` and the spec's own design rule.

| Gate | Source | Before research | After design |
| --- | --- | --- | --- |
| Follow the SSH machine design; deviate only where the spec's table says | spec, Design rule | pass | pass: one new `Path`; `Endpoint` changes are three kind-neutral edits (R7) |
| One file per concern, tests beside the code | AGENTS.md, TypeScript style | pass | pass: `openshell.ts`, `openshell_path.ts`, each with a test |
| Closed sets are string unions, parsed once at the boundary; no `unknown` members | AGENTS.md | pass | pass: `Kind`, `Phase`, `Issue`; SDK enums and gRPC codes mapped only in `openshell.ts` |
| Never read display text back as state; compare errors by name | AGENTS.md | pass | pass: labels derive from `(status, issue)`; named errors |
| Wire values normalized once | AGENTS.md | pass | pass: gateway metadata, sandbox status and catalog rows each have one parser |
| Saved formats need a snapshot or a migration | AGENTS.md, HACKING.md | pass | pass: `machines.json` untouched; new file needs no migration; no checkpoint, handoff or protocol change |
| Only `serve` and `__handoff` log; periodic jobs warn once | AGENTS.md | pass | pass: the 30 s recheck surfaces through endpoint state, not logs |
| UI colors from `palette.ts` | AGENTS.md | pass | pass: new header labels reuse the existing attention and retry tokens |
| Keep the native boundary small | AGENTS.md | pass | pass: no native change |

No violations. Two items are recorded under Complexity Tracking because they add weight a reviewer should see, not because a gate fails.

## Project Structure

### Documentation (this feature)

```text
specs/008-openshell-machine-provider/
├── plan.md              # this file
├── research.md          # decisions R1 to R15, spikes S1 to S4
├── data-model.md        # profile union, catalog files, states
├── quickstart.md        # validation scenarios
├── contracts/
│   ├── cli.md               # machine commands
│   ├── catalog.md           # saved files and compatibility
│   ├── states.md            # states, labels, diagnostics
│   └── prepared-sandbox.md  # what the sandbox must contain
├── checklists/requirements.md
└── tasks.md             # created by /speckit-tasks
```

### Source Code (repository root)

```text
src/
├── openshell.ts              # NEW  only importer of the SDK: gateway config, shared and fresh
│                             #      gateways, sandbox phase, exec channel, named errors
├── openshell.test.ts         # NEW
├── openshell_path.ts         # NEW  machine_path.Factory and endpoint for a sandbox
├── openshell_path.test.ts    # NEW
├── openshell_lab.ts          # NEW  fake gateway for the test build (as remote_lab.ts)
├── machines.ts               # Profile union; second catalog file; discover, execute,
│                             #   image and listing dispatch on kind
├── machine_path.ts           # Issue gains six members; retries(issue)
├── machine_connection.ts     # scheduling and labels by issue; wording from path.progress()
├── machine_diagnostics.ts    # notice title and next step per issue
├── machine_cli.ts            # add --openshell; status, check, reconnect, list by kind; help
├── machine_viewer.ts         # endpoint by profile kind; shadowed-profile notice
├── machine.ts                # Machine.kind; signin(kind)
├── daemon_transport.ts       # Remote takes a channel opener; SSH opener keeps today's code
├── ssh_path.ts               # passes the SSH opener (no behavior change)
├── mirror.ts, controller.ts  # carry kind; hide account sign-in and creation for sandboxes
├── main.ts                   # --machine routing by kind
└── (tests beside each touched file)

tests/
├── openshell.test.ts         # NEW  integration on the fake gateway
└── openshell_live.test.ts    # NEW  opt-in, real gateway

tools/sandboxes/openshell.ts  # NEW  ./go.ts --sandbox openshell
docs/openshell.md             # NEW  user documentation, prepared sandbox, deviations
docs/remote.md, README.md     # pointers
locales/*.json                # new user-facing strings
package.json, bun.lock, .npmrc, bunfig.toml   # the dependency and its scoped registry
```

**Structure Decision**: the existing single-project layout. New code follows the SSH pair (`ssh.ts` and `ssh_path.ts`) with an OpenShell pair (`openshell.ts` and `openshell_path.ts`). Nothing is added under `native/`.

## Design in brief

Each line points at the decision that carries the detail.

1. **Transport**: exec stream running the bridge, through `daemon_transport.Remote` with a channel opener ([R2](research.md#r2-the-byte-stream-to-the-daemon)).
2. **SDK boundary**: `openshell.ts` exposes `Gateway`, `Sandbox`, `Channel`; everything else is SDK-free ([R3](research.md#r3-the-sdk-dependency), [R4](research.md#r4-corgis-interface-to-openshell)).
3. **Sign-in**: read OpenShell's configuration on every dial, never refresh or write ([R5](research.md#r5-gateway-configuration-and-sign-in)).
4. **States**: `Status` unchanged, `Issue` extended, detection by sandbox phase before exec ([R6](research.md#r6-machine-states), [contracts/states.md](contracts/states.md)).
5. **Recovery**: shared gateway session, fresh session for races and retries ([R8](research.md#r8-recovery-mechanics-on-this-channel)).
6. **Catalog**: second file, in-memory union ([R10](research.md#r10-the-saved-catalog), [contracts/catalog.md](contracts/catalog.md)).
7. **Commands**: `machine add NAME --openshell [SANDBOX] [--gateway G]`; no reconcile anywhere ([R11](research.md#r11-registration-and-the-machine-commands), [contracts/cli.md](contracts/cli.md)).
8. **Upload, sign-in gate, tests**: [R12](research.md#r12-image-upload), [R13](research.md#r13-account-sign-in-and-agent-management), [R14](research.md#r14-testing).

## Suggested order

For `/speckit-tasks`; each step leaves SSH machines passing `bun integration.ts remote`.

0. Spikes S1 to S4 against a live gateway. Stop and report if S1 fails.
1. Catalog: profile union, second file, `machines.test.ts`. No behavior yet.
2. `daemon_transport.Remote` over a channel opener, SSH unchanged.
3. `openshell.ts` with its fake, then `openshell_path.ts`: a sandbox machine attaches (US1).
4. `machine add --openshell`, `list`, `status`, `check`, `reconnect`, `remove`, `--machine` routing (US1).
5. Issues, scheduling, labels and notices (US3), then the recovery cases on the fake gateway (US2).
6. Image upload (US4); sign-in gate.
7. Integration suite, `./go.ts --sandbox openshell`, documentation, locales.

## Findings to take back to the spec

- A sandbox that was deleted, failed or is being deleted fits none of FR-018's ten states. The plan adds an eleventh, `missing`.
- "Denied by policy" is a gateway authorization denial; sandbox policy has no rule for exec. Suggest "access denied by the gateway".
- OpenShell 0.1.8 has suspend and resume; suspended is treated as stopped.
- OIDC gateways: Corgi does not renew tokens, so sign-in can lapse while the OpenShell CLI is unused. A documented limitation of this version.
- The first edge case (Corgi starts a missing daemon) depends on spike S2.

## Complexity Tracking

No gate is violated. Recorded for review:

| Addition | Why Needed | Simpler Alternative Rejected Because |
| --- | --- | --- |
| A runtime dependency from GitHub Packages, with a scoped registry and token for every contributor and CI | The user chose OpenShell's official interface in process | The CLI as a subprocess was ruled out by the user; vendoring the proto and generating stubs is kept as the fallback if the maintainer rejects the registry ([R3](research.md#r3-the-sdk-dependency)) |
| A second catalog file instead of a `kind` field in `machines.json` | Previous builds throw on any unknown row or version and would lose their SSH machines, or would dial a sandbox as an SSH host (FR-005, SC-007) | A version bump breaks previous builds; a `kind` field on an SSH-shaped row is erased by a previous build's next edit ([R10](research.md#r10-the-saved-catalog)) |
