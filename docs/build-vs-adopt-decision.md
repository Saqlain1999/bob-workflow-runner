# Build-versus-adopt decision

Decision date: **16 December 2026**

Status: **defer a separate runner implementation**. Use native Bob for the
first interactive project-delivery journey. Evaluate an existing orchestration
runtime only when a concrete unattended queue, shared-board, or service
requirement remains after that journey.

This is a source and design decision. No Bob client, model, external runtime,
third-party package, credential, or paid service was run.

## User outcome and bounded scenario

The immediate product goal is one representative journey that can inspect a
project, plan, implement, independently review, document, recover after an
interruption, and prepare a release handoff without losing unrelated work or
carrying stale verification forward.

A new controller would help only if the simplest supported combination cannot:

1. preserve the task and current workspace across an interruption;
2. identify that an earlier check became stale after relevant input changed;
3. preserve an unrelated user edit;
4. obtain fresh, independently inspected checks for the exact candidate; and
5. leave a bounded handoff whose decision does not authorize merge or release.

The public Parcel Resume fixture supplies that acceptance case. Its constructed
checkpoint is not runtime evidence.

## Reviewed alternatives

| Candidate | Exact reviewed source | User benefit | Permissions and failure modes | Decision |
| --- | --- | --- | --- | --- |
| Native Bob Shell / ACP | IBM documentation rechecked 16 December 2026 | Interactive continuity, task resume, editor-owned approvals and diffs, workspace trust, modes, tool-group restrictions, and MCP/subagent controls without another runtime | Non-interactive `bob run` pre-approves every tool. ACP `--trust` and `--auto-approve` can remove both workspace and per-tool gates. Global hooks run with user permissions; Bob and the editor can start duplicate MCP servers; Bob's child-process environment may differ from the editor terminal. A workspace argument is not an operating-system sandbox. | **Adopt for the first interactive trial**, with explicit trust, manual approvals, no hooks or MCP auto-approval, and an exact supported client version. This does not provide a controller-owned contract or prove stale-evidence handling. |
| Bob Control | `1b82709ae6d1d3d5e58a0c8ba257623ddc6be9c1`, 9 November 2026, Apache-2.0 | Existing MCP server, CLI, SQLite board, dependencies, attempts, checkpoints, worker, ACP dispatch, command checks, and shared Bob/Claude board | Its headline path is unattended and auto-approved within its configured guardrails. Every process must resolve the same board or waits can stall. A command check or model judge is not automatically independent current verification. Checkpoint restore has explicit recovery/refusal behavior, but this review did not execute it or establish Bob compatibility for our fixture. | **Defer execution and adoption** until a shared unattended board is a demonstrated requirement. Prefer a narrow upstream contribution or adapter over another queue worker. |
| Bob+ Headless Bob | `8170b6b420d82fed5b541f4ba4348290850d7414`, 10 November 2026, Apache-2.0 | Existing REST, ACP and MCP service; persistent runs; queues; cancellation; stored events; workspaces and bounded output | Reviewed source pins Bob Shell 2.0.4 and targets trusted operators. It explicitly does not isolate mutually untrusted users. Agent Client Protocol exposes no cost/turn limits there, and its maintainer verification is not our execution evidence. | **Defer execution and adoption** unless a service/API boundary is required. Requalify the exact Bob version, package bytes, process cleanup, storage isolation and authorization first. |
| IBM workshop Plan–Act–Evaluate skill | `3aa30d7a94dad3830c1ccb768113cdb6d10c27aa`, 9 November 2026, Apache-2.0 | Small educational subprocess loop and prompt/stream examples | The reviewed skill says `-w` means Bob can only read/write inside that directory and treats mode selection as a safety boundary. Current IBM documentation instead exposes separate outside-workspace permission controls and tool groups; `bob run` still pre-approves tools. The evaluator is model-authored and does not independently attest the exact candidate. | **Reject as an enforcement/runtime foundation**. Adapt only its educational phase separation after correcting those assumptions. |

No third-party source was copied into this repository.

## Why not build now

Native Bob already supplies the interactive session and approval surface needed
for the first public journey. Bob Control already occupies the shared-board and
unattended-worker space. Headless Bob already occupies the service-runtime
space. Building a generic loop here would duplicate one or more of them before
the Parcel Resume trial has demonstrated a remaining user problem.

The design preview still identifies a potentially distinct boundary:
authoritative, candidate-bound verification that cannot become current because
an agent or model says so. Source review alone does not establish that this gap
requires a new runtime. It may be addressed by the evaluation helper, a project
handoff, an upstream change, or a narrow adapter.

## Observable reconsideration gate

Reopen executable development only after an authorized trial records all of:

- exact supported Bob client, interface, host, workspace and fixture revision;
- explicit trust with manual tool approval, no approval-resolving hooks, and no
  MCP or command auto-approval;
- interruption and resume from the fixture handoff;
- detection that the historical passing result is stale;
- preservation of the unrelated teammate edit;
- fresh relevant checks bound to the exact resulting candidate;
- human acceptance of the final handoff; and
- one specific unmet behavior after comparison with the exact current Bob
  Control or Headless Bob revision relevant to that behavior.

If the journey succeeds without a missing runtime behavior, retain this
repository as a design and evaluation reference. If a gap remains, prefer
**contribute upstream** or **build a narrow adapter**. A separate component needs
its own bounded acceptance fixture and must not inherit a model verdict as proof
of current verification.

## Evidence limits

This decision does not establish native Bob workflow-following, ACP
compatibility, Bob Control or Headless Bob runtime behavior, process containment,
cost enforcement, performance, reliability, or production readiness. It
authorizes no installation, credential use, unattended execution, release, or
publication.
