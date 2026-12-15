# Getting Started

This foundation helps a human and one or more coding agents work from a shared workflow.

## 1. Add the Foundation to a Project

Copy this directory's contents into the root of your software project. Keep [AGENTS.md](../AGENTS.md) at the repository root so compatible agents can discover it.

Instruction files can be available in a repository without being loaded by an agent environment. An agent should explicitly inspect applicable instructions and report four separate facts:

- Which instructions are available.
- Which instructions the environment loaded.
- Which instructions the agent explicitly inspected.
- Which behavior has been demonstrated by evidence.

Do not infer loading or compliance from file discovery alone.

## 2. Define a Task

Copy [task-template.md](../templates/task-template.md) into your project or use it as a prompt. Describe:

- What should change.
- How success will be measured.
- Constraints and affected areas.
- Technical decisions requiring approval and any existing authorization.
- Questions that need an answer before implementation.

## 3. Ask the Agent to Inspect and Plan

For straightforward, isolated, low-risk changes, ask the agent to inspect the relevant code and proceed. For non-trivial tasks, require [implementation-plan-template.md](../templates/implementation-plan-template.md) before editing.

Non-trivial tasks include changes involving multiple files or components, architecture, databases, APIs, dependencies, configuration, security-sensitive behavior, unclear requirements, or significant regression risk.

The agent should inspect Git status, including staged, unstaged, and untracked changes, preserve pre-existing work, read relevant code and tests, reuse project conventions, define scope and non-goals, and identify risks before making changes.

## 4. Implement and Validate

Ask the agent to make the smallest complete change and run the project's existing checks. A command that was not run cannot be reported as passed.

If the project has no test setup, the agent should state that clearly and use available static checks or a focused manual verification where appropriate.

The agent should distinguish implementation completed, validation completed, agent review completed, and human acceptance. Passing tests do not prove correctness; validation evidence must include commands actually executed and their outcomes.

Use the [context and resource efficiency standard](../standards/context-and-resource-efficiency-standard.md) to retrieve relevant context, refresh evidence when state changes, preflight potentially state-changing commands, and choose proportional validation. Efficiency must not override correctness, safety, scope, or evidence quality.

## 5. Authorization, Approval, and Acceptance

Four concepts remain distinct:

- **Tool or platform permission** grants technical capability to execute an operation.
- **Engineering authorization** permits a particular decision or in-scope implementation change.
- **Human approval** authorizes a consequential operation before it occurs.
- **Human acceptance** approves completed work after implementation, validation, and required review.

Explicit task authorization permits ordinary, in-scope implementation changes without repetitive approval for every file edit. It does not automatically authorize dependency changes, data or database operations, infrastructure or production configuration, external publication or communication, repository-history operations, deployment, or destructive recovery. Use the [agent permission and human approval standard](../standards/agent-permission-and-human-approval-standard.md) to determine the required authorization and approval boundary.

Platform permissions, terminal access, or broad execution settings never independently grant engineering authorization or human approval. When scope, side effects, recovery, or required evidence is uncertain, stop and request clarification or approval rather than proceeding on assumptions.

## 6. Review and Approve

Use [review-report-template.md](../templates/review-report-template.md) to record findings and validation evidence. A human owner should review the result and approve it before final acceptance.

Classify risk from actual impact and uncertainty, not keywords alone. Low-risk work does not require independent review; medium-risk work is recommended for independent review; high-risk work requires a successful independent review before human acceptance.

An independent reviewer should inspect the actual source and complete change set without modifying files during the review. Findings should select exactly one classification: confirmed defect, potential risk, or optional improvement.

If an optional or recommended review is skipped, record the reason, approving person, and approval date. A skipped review is never reported as passed. If review has started, report its actual progress or outcome. High-risk work cannot be skipped or marked not required.

Implementation completed, validation completed, agent review completed, and human acceptance are separate states. Agent reports or review verdicts do not imply human acceptance.

## Copilot and Codex Compatibility

- [AGENTS.md](../AGENTS.md) is the authoritative vendor-neutral policy.
- GitHub Copilot is expected to discover [.github/copilot-instructions.md](../.github/copilot-instructions.md) for repository instructions. Discovery does not prove that the file was loaded or followed; verify behavior in the active VS Code/Copilot environment.
- Codex-compatible agents are expected to discover `AGENTS.md` from the repository root or applicable ancestor directories. Exact discovery, precedence, and nesting behavior vary by Codex version and host; verify it in the target environment.
- Instruction precedence is host-specific. Project instructions may add requirements but must not conflict with `AGENTS.md`. Ask the human owner when a conflict cannot be resolved.
- Links do not guarantee automatic loading. Load detailed standards and templates only when relevant.
- No universal compatibility claim is made. Runtime verification is required for every supported agent and environment.

## Important Limitations

Agent instructions guide behavior but cannot guarantee correctness. Testing, review, and human approval remain necessary. Agents may also require clarification when requirements are ambiguous or when repository context is incomplete.
