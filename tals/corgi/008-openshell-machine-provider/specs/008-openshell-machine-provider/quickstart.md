# Quickstart: Validating OpenShell Machines

How to prove the feature works. Details of commands, states and files are in [contracts/](contracts/) and [data-model.md](data-model.md).

## Prerequisites

- Build: `bun build.ts`, and `bun build.ts --test` for the integration suites.
- For the fake-gateway scenarios: nothing else.
- For the live scenarios: the OpenShell CLI signed in to a gateway, and a running sandbox that meets [contracts/prepared-sandbox.md](contracts/prepared-sandbox.md) with the same Corgi build as `dist/corgi`. Installing dependencies needs a GitHub token with `read:packages` while the SDK is on GitHub Packages.

## Automated

```sh
bun test src                                  # unit, including openshell*, machines, machine_*
bun typecheck.ts
bun integration.ts openshell --jobs 1         # fake gateway, real viewers and daemons
bun integration.ts remote --jobs 1            # SSH machines must be unaffected
CORGI_OPENSHELL_SANDBOX=corgi-dev bun integration.ts openshell-live --jobs 1   # optional, live
```

Expected: all pass; `remote` shows no change against `main`.

## By hand, fake gateway

```sh
./go.ts --sandbox openshell
```

Opens a seeded world with one local machine and one fake sandbox machine, with controls for phase, sign-in, denial and link faults.

## By hand, live sandbox

### 1. Register and work (US1, SC-001, SC-002)

```sh
corgi machine add dev --openshell corgi-dev
corgi machine list
corgi
```

Expected: `add` prints the saved profile within seconds and installs nothing. The sidebar shows `dev` with its own machine header beside local and SSH machines. Create two workspaces in `dev`, start five agents across them, and type into each. The agent picker lists only what is installed in the sandbox, and offers no sign-in or account creation.

```sh
corgi --machine dev list
corgi --machine dev tab new --workspace 1 --cwd /sandbox
corgi list --all-machines
```

Expected: same output shape as for an SSH machine; paths resolve in the sandbox.

Registering the same sandbox again under another name is refused and names `dev`.

### 2. Interruptions (US2, SC-003, SC-004)

With a `dev` pane focused, cut the link (in the fake world: the outage control; live: disable the network or stop the gateway), type a marked line, switch to a local workspace and work there, then restore the link.

Expected: local actions answer within a second throughout. The `dev` header counts down between attempts. After the link returns, the same viewer session resumes and the marked line appears once, in order. **Ctrl+R** retries at once; **Ctrl+X** pauses. Detach, reattach: the agents in the sandbox are still running.

### 3. Each unavailable state (US3, SC-005)

Put the sandbox into each condition and read the header, the notice (**!**) and `corgi machine status dev`:

| Condition | How (live) | Expected state |
| --- | --- | --- |
| stopped | stop the sandbox with OpenShell | `! stopped`; Corgi does not start it; recovers within 30 s of a start |
| gateway down | stop the gateway | countdown, gateway unreachable; recovers on its own |
| signed out | remove or expire the gateway sign-in | `! auth`; recovers within 30 s of signing in |
| denied | use an identity without access to the sandbox | `! denied` |
| not prepared | register a sandbox without Corgi | `add` fails, nothing saved |
| incompatible | register a sandbox with another Corgi build | `add` fails naming both builds; nothing installed on either side |

### 4. Image paste (US4)

Copy an image, paste into an agent pane in `dev`.

Expected: a progress bar at the caret, then a path that exists inside the sandbox. Cutting the link or switching machines during the upload cancels it, and it is not replayed.

### 5. Boundaries (SC-007, SC-008)

```sh
cat ~/.local/state/corgi/remote/machines.json     # byte-identical to before the feature
cat ~/.local/state/corgi/remote/openshell.json    # the dev profile, no credentials
corgi machine remove dev                          # sandbox and its agents keep running
```

Run a previous Corgi build against the same state directory: it starts normally, shows the SSH machines, and makes no connection to a gateway. With OpenShell's audit or gateway log, confirm Corgi issued only sandbox status reads and exec streams.

## Spikes to run first

S1 to S4 in [research.md](research.md#spikes) need a live gateway and decide whether the transport works under Bun at all. Run them before any other task.
