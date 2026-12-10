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

For straightforward changes, ask the agent to inspect the relevant code and proceed. For larger changes, ask it to use [implementation-plan-template.md](../templates/implementation-plan-template.md) before editing.

The agent should read existing code and tests, reuse project conventions, and identify risks before making changes.

## 4. Implement and Validate

Ask the agent to make the smallest complete change and run the project's existing checks. A command that was not run cannot be reported as passed.

If the project has no test setup, the agent should state that clearly and use available static checks or a focused manual verification where appropriate.

## 5. Review and Approve

Use [review-report-template.md](../templates/review-report-template.md) to record findings and validation evidence. A human owner should review the result and approve it before final acceptance.

## Copilot and Codex Compatibility

- [AGENTS.md](../AGENTS.md) is the shared, vendor-neutral source of guidance.
- [copilot-instructions.md](../.github/copilot-instructions.md) provides the small Copilot-specific entry point.
- Compatible agents can read the same standards and templates without relying on Copilot-specific files.
- Agent-specific configuration may differ by product. Keep behavior in the shared files and add only the minimum vendor-specific adapter when needed.

## Important Limitations

Agent instructions guide behavior but cannot guarantee correctness. Testing, review, and human approval remain necessary. Agents may also require clarification when requirements are ambiguous or when repository context is incomplete.
