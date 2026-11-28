# Contract: Sandbox Machine States and Diagnostics

Covers FR-018 to FR-021 and SC-005. The types are in [data-model.md](../data-model.md#machine-state); how each state is detected is in [research.md R6](../research.md#r6-machine-states).

The viewer's notice and `corgi machine status` show the same title, cause and next step. Wording is indicative; final strings go through `locales/`. `NAME` is the machine, `SANDBOX` and `GATEWAY` come from its profile.

| State | Header | Notice title | Cause shown | Next step shown | Rechecked |
| --- | --- | --- | --- | --- | --- |
| connecting | Connecting… Ns | | | | |
| online | reception bars | | | | |
| reconnecting | Reconnecting… Ns | | | | |
| gateway unreachable | retry in N | Gateway unreachable | Gateway GATEWAY did not answer, with the transport error | Check the gateway and network. Corgi keeps retrying. | backoff to 15 s |
| provisioning | retry in N | Sandbox starting | Sandbox SANDBOX is not ready yet, with its phase | Wait. Corgi connects when it is ready. | backoff to 15 s |
| stopped | ! stopped | Sandbox stopped | Sandbox SANDBOX on GATEWAY is stopped or suspended | Start it with OpenShell. Corgi does not start sandboxes. | 30 s |
| authentication needed | ! auth | Authentication required | No valid sign-in for gateway GATEWAY, with the gateway's message | Sign in to the gateway with the OpenShell CLI, then `corgi machine reconnect NAME` | 30 s |
| denied | ! denied | Access denied | Gateway GATEWAY refused access to SANDBOX, with the gateway's message | Ask for access to the sandbox, or check the gateway's policy | 30 s |
| not prepared | ! not prepared | Sandbox not prepared | Corgi, or its connection helper, was not found in SANDBOX | Use a sandbox image that contains Corgi; see the documentation | 30 s |
| incompatible build | incompatible | Incompatible build | Both builds' runtime and viewer protocol versions | Use a sandbox image with a matching Corgi build. Corgi does not upgrade either side. | never, until Ctrl+R |
| missing (proposed) | ! missing | Sandbox not found | SANDBOX does not exist on GATEWAY, failed, or is being deleted | Recreate it, or `corgi machine remove NAME` | 30 s |

## Rules

- Every state from "gateway unreachable" down has a notice the user opens as for SSH machines: click the header status, or press **!** in the machine dropdown or the sync notice.
- **Ctrl+R** retries at once from any of these states; **Ctrl+X** pauses. Unchanged from SSH.
- Workspace keyboard navigation skips machines in an attention state and paused machines, and includes those retrying on their own, as today.
- No state causes Corgi to call a lifecycle, policy or provider operation on the gateway. The only gateway calls are reading one sandbox's status and opening exec streams.
- Host-key states and texts for SSH machines are untouched.
- Labels are derived from the `(status, issue)` pair. No code reads a label back.
