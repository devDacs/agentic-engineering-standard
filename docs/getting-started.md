# Getting Started

This foundation helps a human and one or more coding agents work from a shared workflow.

## 1. Add the Foundation to a Project

Copy this directory's contents into the root of your software project. Keep [AGENTS.md](../AGENTS.md) at the repository root so compatible agents can discover it.

## 2. Define a Task

Copy [task-template.md](../templates/task-template.md) into your project or use it as a prompt. Describe:

- What should change.
- How success will be measured.
- Constraints and affected areas.
- Questions that need an answer before implementation.

## 3. Ask the Agent to Inspect and Plan

For straightforward, isolated, low-risk changes, ask the agent to inspect the relevant code and proceed. For non-trivial tasks, require [implementation-plan-template.md](../templates/implementation-plan-template.md) before editing.

Non-trivial tasks include changes involving multiple files or components, architecture, databases, APIs, dependencies, configuration, security-sensitive behavior, unclear requirements, or significant regression risk.

The agent should inspect Git status, preserve pre-existing changes, read relevant code and tests, reuse project conventions, define scope and non-goals, and identify risks before making changes.

## 4. Implement and Validate

Ask the agent to make the smallest complete change and run the project's existing checks. A command that was not run cannot be reported as passed.

If the project has no test setup, the agent should state that clearly and use available static checks or a focused manual verification where appropriate.

## 5. Review and Approve

Use [review-report-template.md](../templates/review-report-template.md) to record findings and validation evidence. A human owner should review the result and approve it before final acceptance.

Implementation completed, validation completed, and human acceptance are separate states. Agent reports do not imply human acceptance.

## Copilot and Codex Compatibility

- [AGENTS.md](../AGENTS.md) is the authoritative vendor-neutral policy.
- GitHub Copilot is expected to discover [.github/copilot-instructions.md](../.github/copilot-instructions.md) for repository instructions. Discovery does not prove that the file was loaded or followed; verify behavior in the active VS Code/Copilot environment.
- Codex-compatible agents are expected to discover `AGENTS.md` from the repository root or applicable ancestor directories. Exact discovery, precedence, and nesting behavior vary by Codex version and host; verify it in the target environment.
- Instruction precedence is host-specific. Project instructions may add requirements but must not conflict with `AGENTS.md`. Ask the human owner when a conflict cannot be resolved.
- Links do not guarantee automatic loading. Load detailed standards and templates only when relevant.
- No universal compatibility claim is made. Runtime verification is required for every supported agent and environment.

## Important Limitations

Agent instructions guide behavior but cannot guarantee correctness. Testing, review, and human approval remain necessary. Agents may also require clarification when requirements are ambiguous or when repository context is incomplete.
