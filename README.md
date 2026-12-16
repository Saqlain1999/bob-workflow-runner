# Bob Workflow Runner

**Design preview: specifications and examples only. There is no executable runner, supported installation command, or tested Bob integration in this repository.**

This project explores a small controller for bounded coding tasks delegated to IBM Bob. The goal is to make a workflow's scope, stage transitions, budgets, and verification evidence inspectable. A controller could eventually decide when a task may advance; a prompt alone cannot provide that guarantee.

The central proposed rule is straightforward: a successful agent session and a passing command are separate observations. A task may reach `review_ready` only when the required checks pass against the exact recorded candidate state, the state remains current, and the process and budget records are complete. `review_ready` would mean ready for human review, not approved, merged, or deployed.

## What is available

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | Components, authority boundaries, command supervision, and workspace identity |
| [State transitions](docs/state-transitions.md) | Proposed guards and failure paths |
| [Task contract](docs/task-contract.md) | Meaning and validation requirements of a future contract |
| [Example contract](examples/task.example.json) | Deliberately incomplete template with explicit placeholders |
| [Evaluation plan](docs/evaluation-plan.md) | Observable acceptance criteria and failure fixtures |
| [Roadmap](ROADMAP.md) | Evidence required before implementation or compatibility claims |
| [Source notes](docs/sources.md) | IBM primary references checked on 2026-12-16 |
| [Build-versus-adopt decision](docs/build-vs-adopt-decision.md) | Current decision, reviewed alternatives, evidence limits, and reconsideration gate |

Start with the architecture, then trace one task through the state table. Review the example contract as a proposal; no application here consumes it.

## Before implementation: build or adopt

Existing tools already provide much of the proposed shape. Bob's [native session commands](https://bob.ibm.com/docs/shell/features/slash-commands), [rollback](https://bob.ibm.com/docs/ide/features/rollback), and [documented workflows and subagents](https://bob.ibm.com/blog/bob-v2-release-announcement/) should be the first comparison. The [Bob Shell 2.0.5 changelog](https://bob.ibm.com/docs/shell/changelog#205) documents task sharing between Bob Shell running as an ACP agent and connected editors; [2.0.6](https://bob.ibm.com/docs/shell/changelog#206) lets ACP clients select the initial session mode. The current [ACP guide](https://bob.ibm.com/docs/shell/features/acp) lists Zed, IntelliJ IDEA, Neovim, and Xcode, and documents editor/runtime ownership, workspace trust, MCP ownership, and launch-environment differences that affect a real handoff. Treat these as native adoption candidates, not as proof of a controller-owned task contract, an external shared board, or current verification evidence. [Bob Control](https://github.com/PounceAI/bob-control/blob/1b82709ae6d1d3d5e58a0c8ba257623ddc6be9c1/README.md) already has an MCP server, CLI, worker, task state, and checkpoint recovery. [Bob+ Headless Bob](https://github.com/ibm-self-serve-assets/building-blocks/blob/8170b6b420d82fed5b541f4ba4348290850d7414/ai/engineering/headless-bob/assets/headlessbob/README.md) supplies a service runtime with persistent run state, cancellation, and limits. IBM's workshop also includes a [Plan–Act–Evaluate example](https://github.com/IBM/intro-bob-workshop/blob/3aa30d7a94dad3830c1ccb768113cdb6d10c27aa/.bob/skills/agent-with-bob-shell/SKILL.md).

These references were reviewed as documentation and source on **16 December 2026**; they were not executed in this comparison. They are adoption candidates, not compatibility endorsements. Their invocation, permission, version, and workspace assumptions require review before use.

The [build-versus-adopt decision](docs/build-vs-adopt-decision.md) now defers a
separate runner implementation. Use native Bob for the first interactive Parcel
Resume journey. Evaluate Bob Control only when a shared unattended board is a
demonstrated requirement, and Headless Bob only when a service/API boundary is
required. Reopen implementation only if the exact trial leaves a specific gap
after those alternatives are compared. Prefer an upstream contribution or
narrow adapter over another generic loop.

The kit's [alternatives and coexistence guide](https://github.com/Saqlain1999/bob-workflow-kit/blob/main/docs/alternatives.md) also covers Spec Kit, repository context, onboarding, and debugging tools. This repository makes no uniqueness or performance claim for its proposed design.

## Proposed shape

The controller would validate a task contract, capture a baseline, request a bounded plan, run one authorized implementation stage, and independently supervise repository checks. A failed relevant check could permit a bounded repair attempt. A changed candidate would invalidate earlier verification.

If a separate implementation is justified, its first version should support one task and one isolated workspace at a time. Repository commands must come from a reviewed project profile. This avoids treating `npm test`, `pytest`, or another conventional command as a universal definition of correctness.

IBM documents that `bob run` pre-approves tool calls. The proposed adapter must consequently obtain applicable authorization before launching a session and qualify the restrictions it relies on. See the [primary source and capability notes](docs/sources.md); this preview does not change Bob's approval settings.

## Current limits

- No executable controller, parser, state store, supervisor, or Bob adapter is included.
- No evidence of enforcement, compatibility, reliability improvement, or benchmark performance has been collected.
- No API keys, paid model calls, credential setup, global configuration changes, hooks, or external integrations are needed to review this repository.
- The design is not a security sandbox. A future implementation must separately qualify process containment, filesystem isolation, and its supported operating systems.

## Companion projects

- [bob-workflow-kit](https://github.com/Saqlain1999/bob-workflow-kit): instruction and skill starter kit.
- [bob-workflow-evals](https://github.com/Saqlain1999/bob-workflow-evals): evaluation definitions and evidence discipline.
- [awesome-bob-workflows](https://github.com/Saqlain1999/awesome-bob-workflows): curated workflow references.

The runner is optional. These specifications do not make the companion kit enforce a fixed execution pathway.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md). Original repository documentation and examples are available under the [MIT license](LICENSE). IBM software, product names, and linked documentation retain their respective rights and terms. This is an independent community project, without a claim of IBM endorsement.
