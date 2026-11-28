# Feature Specification: OpenShell Sandboxes as Machines

**Feature Branch**: `008-openshell-machine-provider`

**Created**: 2026-11-11

**Status**: Draft

**Input**: User description: "Support OpenShell sandboxes as Corgi machines, attach-only, on par with SSH machines."

## Overview

Corgi can already drive another computer's daemon over SSH: each machine keeps its own daemon, workspaces and agents, and one local viewer shows all machines together. This feature adds a second kind of machine, an OpenShell sandbox, with the same behavior.

The sandbox already exists and is already prepared, as an SSH host already exists before it is added. Corgi attaches to it, shows its workspaces and agents, and reconnects after interruptions. Corgi does not create, start, stop or delete sandboxes, and does not put repositories into them.

**Design rule**: an OpenShell machine behaves as an SSH machine does, in every respect, unless this specification names a deviation. Deviations exist only where a sandbox is fundamentally different from an SSH host. They are listed in [Deviations from SSH machines](#deviations-from-ssh-machines). A difference discovered later is added to that list and handled the same way, instead of bending the shared machine design around OpenShell or forcing the SSH shape onto the sandbox.

**Terms**: "workspace" always means a Corgi workspace (a folder with tabs and agents inside one machine). It never means an OpenShell workspace. "Prepared sandbox" means a sandbox whose image carries a Corgi build, Corgi's connection helper and the agent programs the user wants to run.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Work in a sandbox from the local viewer (Priority: P1)

A developer has a running, prepared OpenShell sandbox. They register it with Corgi once by naming the sandbox. From then on, the sandbox appears in the sidebar as a machine beside this computer and any SSH machines. They open its workspaces, start several agents in it, and work in its panes as they would on any other machine.

**Why this priority**: this is the feature. Everything else refines how it behaves when something goes wrong.

**Independent Test**: with one running prepared sandbox, register it, open the viewer, create a workspace in the sandbox, start two agents in it and exchange input and output with both.

**Acceptance Scenarios**:

1. **Given** a running prepared sandbox with a matching Corgi build, **When** the user registers it as a machine, **Then** Corgi verifies it can reach the sandbox's daemon and that the builds are compatible before saving the machine.
2. **Given** a registered sandbox machine, **When** the user opens the viewer, **Then** the sidebar lists the sandbox's workspaces under their own machine header, alongside local and SSH machines, with the same header, filter, fold and ordering behavior.
3. **Given** a sandbox machine is online, **When** the user starts agents in one or more of its workspaces, **Then** any number of agents run in that one sandbox at once and each shows status, activity and terminal output as on other machines.
4. **Given** the user opens the agent picker on a sandbox workspace, **When** the list appears, **Then** it offers exactly the agents installed in that sandbox, as reported by the sandbox's daemon, and none that exist only on this computer.
5. **Given** a sandbox machine is registered, **When** the user runs a command-line operation against it by machine name, or lists all machines, **Then** it behaves as it does for an SSH machine, with paths resolved inside the sandbox.

---

### User Story 2 - Keep working through interruptions (Priority: P2)

The connection to a sandbox stalls or drops: the network changes, the laptop sleeps, the gateway restarts. The developer keeps working locally and on other machines. When the sandbox is reachable again, the viewer resumes where it was, and nothing typed in the meantime is lost or sent twice.

**Why this priority**: a remote machine that loses work or freezes the viewer on a bad link is not usable day to day. SSH machines already set this bar.

**Independent Test**: with a sandbox machine attached, interrupt the connection while typing into a sandbox pane and while working locally, then restore it.

**Acceptance Scenarios**:

1. **Given** the connection to a sandbox stalls, **When** the user works in a local or SSH workspace, **Then** that work is unaffected and stays responsive.
2. **Given** the connection to a sandbox is lost, **When** it becomes reachable again, **Then** the viewer reconnects on its own with a visible countdown between attempts, and the same viewer session resumes.
3. **Given** the user typed into a sandbox pane during an outage, **When** the connection returns, **Then** that input reaches the pane exactly once, in order.
4. **Given** a sandbox machine cannot be reached, **When** the user asks to retry now or to pause retries, **Then** Corgi does so immediately, as for an SSH machine.
5. **Given** the viewer is closed or detached, **When** the user reattaches later, **Then** the agents in the sandbox are still running and their state is shown.

---

### User Story 3 - See why a sandbox cannot be used (Priority: P3)

A sandbox machine is not usable: the sandbox is stopped, the gateway cannot be reached, the user's gateway sign-in expired, a policy forbids the connection, the sandbox is not prepared, or its Corgi build does not match. The developer sees which of these it is and what to do about it, without leaving the viewer and without Corgi changing the sandbox.

**Why this priority**: a sandbox has more ways to be unavailable than an SSH host. Reporting them all as "offline" would send the user to the wrong fix.

**Independent Test**: put a registered sandbox into each unavailable condition in turn and read the machine's status and diagnostic.

**Acceptance Scenarios**:

1. **Given** a registered sandbox is stopped, **When** the viewer shows its machine, **Then** it says the sandbox is stopped and how to start it, and Corgi does not start it.
2. **Given** the gateway is unreachable, **When** the viewer shows the machine, **Then** it says so and retries on its own.
3. **Given** the user's gateway sign-in is missing or expired, **When** the viewer shows the machine, **Then** it marks the machine as needing authentication, names the step to repair it, and rechecks periodically so an open viewer recovers after the repair.
4. **Given** a policy denies the connection, **When** the viewer shows the machine, **Then** it reports a policy denial distinctly from gateway, authentication and network failures.
5. **Given** the sandbox's Corgi build is incompatible with the local one, **When** the user registers or attaches, **Then** Corgi reports an incompatible build, names both builds, and neither installs nor upgrades anything on either side.
6. **Given** a sandbox without Corgi or its connection helper, **When** the user tries to register it, **Then** registration fails with a message that the sandbox is not prepared, and nothing is saved.

---

### User Story 4 - Paste an image into a sandbox agent (Priority: P4)

The developer pastes an image from this computer's clipboard into an agent running in a sandbox. The image is uploaded into the sandbox and the agent receives a path that exists there.

**Why this priority**: it is a parity item with real daily use, but the machine is fully usable without it.

**Independent Test**: paste an image into an agent pane in a sandbox workspace and confirm the agent receives a readable path inside the sandbox.

**Acceptance Scenarios**:

1. **Given** an agent in a sandbox pane, **When** the user pastes an image, **Then** the image is uploaded into that sandbox with progress shown at the caret, and the pasted path is valid inside the sandbox.
2. **Given** an upload is in progress, **When** the connection is lost or the user switches machines, **Then** the upload is cancelled and never replayed.

---

### Edge Cases

- The sandbox is running but its Corgi daemon is not: Corgi starts the daemon as it does on an SSH machine, unless the daemon was shut down on purpose.
- The sandbox was deleted and recreated outside Corgi under the same name: Corgi attaches to it as a new daemon, as it does when an SSH machine's daemon was replaced. Cached workspace and pane selections from the previous daemon are dropped, and input held for the previous daemon is never sent to the new one.
- The sandbox is stopped while agents are running: the machine moves to the stopped state; when the sandbox runs again, Corgi reconnects and shows whatever the daemon restored.
- An older Corgi build reads a machine catalog that contains an OpenShell machine: it skips that entry and never tries to contact it as an SSH host.
- The same sandbox is registered twice under different names: the second registration is refused with the existing name.
- A request's outcome is unknown because the connection was lost and could not be resumed: Corgi says so, as for SSH machines, and does not repeat the request on its own.
- Several OpenShell gateways are configured: a machine belongs to exactly one gateway, and an outage of one gateway does not affect machines on another.
- The user removes a sandbox machine from Corgi: the sandbox and its agents keep running.

## Requirements *(mandatory)*

### Functional Requirements

**Registration and catalog**

- **FR-001**: Users MUST be able to register a running OpenShell sandbox as a machine by naming the sandbox and, where more than one exists, its gateway. A sandbox that is already registered MUST be refused, naming the existing machine.
- **FR-002**: Registration MUST confirm that the sandbox is reachable, that it is prepared, and that its Corgi build is compatible, before saving the machine. A build is compatible when the sandbox's daemon speaks exactly the runtime and viewer protocol versions of the local build, the same rule SSH machines use.
- **FR-003**: Users MUST be able to list, check the status of, reconnect and remove sandbox machines with the same commands and the same meaning as for SSH machines, except where a deviation below says otherwise.
- **FR-004**: Removing a sandbox machine MUST only forget the saved machine. It MUST NOT stop, alter or delete the sandbox or the agents in it.
- **FR-005**: The saved machine catalog MUST record the kind of each machine so that a Corgi build that does not know OpenShell machines skips them and never treats one as an SSH target.
- **FR-006**: Existing saved SSH machines MUST keep working without any action by the user.

**Working in a sandbox**

- **FR-007**: One sandbox MUST map to exactly one machine with one Corgi daemon, holding any number of workspaces and any number of agents.
- **FR-008**: Sandbox machines MUST appear in the sidebar, the machine filter, the agent list and command-line listings together with local and SSH machines, with the same presentation and controls.
- **FR-009**: The agent picker, agent management and saved launch options for a sandbox workspace MUST reflect what the sandbox's daemon reports. Agents, accounts and settings of this computer MUST NOT be offered for a sandbox.
- **FR-010**: Terminal input and output, workspace and pane operations, activity indicators, resource readings and worktree features MUST work in a sandbox as they do on an SSH machine.
- **FR-011**: Images pasted into a sandbox pane MUST be uploaded into that sandbox through the sandbox machine's own connection, with the same size limit, validation and progress display as for SSH machines.

**Connection and recovery**

- **FR-012**: Corgi MUST reach the sandbox's daemon only through OpenShell's authenticated channel. It MUST NOT expose the daemon on a network listener, and it MUST NOT route the connection through a generated SSH configuration.
- **FR-013**: A sandbox machine that is slow, stalled or unreachable MUST NOT block local work or work on other machines.
- **FR-014**: After a lost connection Corgi MUST reconnect on its own, showing the time until the next attempt, and resume the same viewer session when the daemon still holds it. Cached selections and held input MUST NOT be applied to a daemon other than the one they were made for.
- **FR-015**: Input typed while a sandbox machine is unreachable MUST be held and delivered exactly once after reconnection. A request whose outcome cannot be determined MUST be reported as such and not repeated automatically.
- **FR-016**: Users MUST be able to retry a sandbox machine immediately and to pause its retries, with the same controls as for SSH machines.
- **FR-017**: Detaching or closing the viewer MUST leave the sandbox's agents running.

**States and diagnostics**

- **FR-018**: A sandbox machine MUST show each of these conditions as a distinct state: connecting, online, reconnecting, sandbox stopped, sandbox still being provisioned, gateway unreachable, authentication needed, denied by policy, sandbox not prepared, and incompatible build.
- **FR-019**: Each state that needs the user MUST come with a diagnostic the user can open in the viewer and read from the command line, naming the cause and a suggested next step.
- **FR-020**: States the user must repair outside Corgi (authentication, policy, stopped sandbox) MUST be rechecked at least every 30 seconds, as authentication failures are for SSH machines, so that an open viewer recovers without a restart.
- **FR-021**: Corgi MUST NOT start a stopped sandbox, and MUST NOT create, stop or delete a sandbox, in this version.

**Boundaries with OpenShell**

- **FR-022**: Corgi MUST NOT install, upgrade or downgrade Corgi inside a sandbox, and MUST NOT change the local installation to match a sandbox.
- **FR-023**: Corgi's guided account sign-in and account creation MUST NOT be offered for sandbox machines. Credentials for agents in a sandbox come from OpenShell.
- **FR-024**: Corgi MUST NOT change OpenShell policy, provider or inference settings.
- **FR-025**: The trust rules for SSH machines MUST remain exactly as they are. Nothing in this feature relaxes host verification for any SSH machine.

### Deviations from SSH machines

Each row is a place where a sandbox is fundamentally different from an SSH host, and the only places where a sandbox machine may behave differently.

| Area | SSH machine | OpenShell machine | Why |
| --- | --- | --- | --- |
| Installation | Adding or checking a machine installs Corgi when missing and upgrades the older side to match | Never installs or upgrades; a mismatch is the incompatible-build state (FR-002, FR-022) | A sandbox image is fixed and pinned; changing it in place defeats the sandbox |
| Trust | Host keys and user authentication through the user's SSH setup | The user's OpenShell gateway sign-in (FR-012, FR-025) | OpenShell, not SSH, is the access boundary for a sandbox |
| Agent credentials | Corgi's guided sign-in runs on the remote host | Hidden; OpenShell supplies credentials (FR-023) | Credentials are injected and governed by OpenShell |
| Availability | Reachable or not, plus authentication and host-key problems | Also stopped, provisioning, denied by policy, not prepared (FR-018) | A sandbox has a lifecycle and a policy layer an SSH host lacks |
| Recovery | Corgi-owned SSH connections, with a fresh connection dialed beside a stalled one | Equivalent outcomes over OpenShell's channel (FR-013 to FR-016); the mechanics are free to differ | The SSH connection mechanics do not exist on this channel |
| Machine check | Reconciles builds and may upgrade | Reports reachability and compatibility only | Follows from the installation row |

### Key Entities

- **Machine**: a computer or sandbox whose Corgi daemon the viewer can drive. Has a name chosen by the user, a kind (this computer, SSH, OpenShell sandbox) and a connection state.
- **OpenShell machine profile**: the saved description of one sandbox machine: its name, its gateway, the sandbox it refers to and where Corgi lives inside it. Contains no credentials.
- **Sandbox**: an isolated environment managed by OpenShell. Exists and is managed outside Corgi. One sandbox backs at most one machine.
- **Gateway**: the OpenShell service through which sandboxes are reached and which authenticates the user.
- **Machine state**: the current condition of a machine as shown to the user, including the sandbox-specific states of FR-018.
- **Workspace**: a Corgi workspace inside one machine. Belongs to exactly one machine.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user with a running prepared sandbox goes from registering it to typing into an agent inside it in under two minutes, without editing any configuration file by hand.
- **SC-002**: A user can run at least five agents at once across at least two workspaces in a single sandbox, each individually observable and controllable from the viewer.
- **SC-003**: During a sandbox outage of any length, local actions keep responding within one second.
- **SC-004**: After an interruption of up to ten minutes, the viewer resumes the sandbox session without user action, and input typed during the interruption arrives once and in order in every tested case.
- **SC-005**: For each unavailable condition in FR-018, a user identifies the cause and the next step from the viewer alone in under thirty seconds.
- **SC-006**: Every behavior documented for SSH machines either works identically for sandbox machines or appears in the deviations table. No undocumented difference remains at release.
- **SC-007**: An existing installation with saved SSH machines shows no change in their behavior after the upgrade, and a previous Corgi build reading the new catalog starts normally and contacts no sandbox.
- **SC-008**: Across all supported operations, Corgi makes zero changes to a sandbox's installed software, lifecycle, policy or credentials.

## Assumptions

- The sandbox is created, prepared, started and supplied with credentials outside Corgi. Building or publishing a prepared sandbox image is not part of this feature; the documentation states what a prepared sandbox must contain.
- A daemon that is not running inside a running sandbox is started by Corgi on attach, as on an SSH machine. This is my call for parity; starting a daemon is not sandbox lifecycle.
- A stopped sandbox is only reported, never started by Corgi. This is my call to keep the version attach-only; the brainstorm left "start on explicit user action" open, and it moves to the later phase.
- Account sign-in is hidden for sandbox machines, as proposed in the brainstorm and subject to maintainer review. Read-only account and usage information the daemon already reports may still be shown.
- Whether an installed agent has usable credentials is not reported by Corgi in this version. An agent without credentials fails in its own terminal, as it would on an SSH machine without a login.
- The connection uses OpenShell's official programming interface in-process, not the OpenShell command-line tool. This is a constraint the user chose.
- OpenShell's programming interface is currently distributed through GitHub Packages, not the public npm registry. Whether that is acceptable as a Corgi dependency is an open question for the maintainer and a risk to this feature's schedule.
- The command spelling for registering a sandbox machine is settled during planning. The outcome in FR-001 is what matters.
- Corgi state inside the sandbox lives wherever the prepared image places it. Whether it survives a sandbox stop and start depends on the image and is documented, not enforced.
- Upstream acceptance of an OpenShell machine kind is not yet confirmed. The maintainer question in the brainstorm is raised before implementation effort is spent.

## Out of Scope

Deferred to a second phase recorded in the brainstorm:

- Creating, starting, stopping or deleting sandboxes from Corgi.
- Short-lived per-task sandboxes launched from a local workspace.
- Cloning repositories into a sandbox or creating a workspace from a repository.
- Reading agent or build information from a sandbox image.
- Mapping Corgi's account management to OpenShell providers.
- Discovering and importing sandboxes from a gateway in bulk.
