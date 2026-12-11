# Agentic Engineering Guidance

This is the authoritative vendor-neutral engineering policy for this repository. Project-specific instructions may add requirements but must not conflict with it.

## Workflow

1. Define the desired outcome, acceptance criteria, scope, out-of-scope items, constraints, and unresolved questions.
2. Inspect Git status and the relevant codebase, architecture, conventions, and tests. Identify and preserve pre-existing user changes.
3. Classify the task. For a non-trivial task, prepare an implementation plan before modifying files.
4. Implement the smallest complete change using existing patterns and abstractions.
5. Run focused checks first, then broader checks when justified by risk.
6. Review the complete diff for correctness, regressions, security, and unnecessary complexity.
7. Report implementation, validation, and remaining risks separately. Request explicit human acceptance before final acceptance.

## Engineering Rules

- Prefer minimal, focused changes over broad rewrites.
- Establish scope and non-goals before editing; do not perform unrelated refactoring or cleanup.
- Never overwrite, revert, discard, or otherwise disturb unrelated or pre-existing changes.
- Do not introduce dependencies without demonstrated need and explicit human approval.
- Stop and request guidance when unexpected changes or significant risks invalidate the plan.
- Avoid speculative abstractions.
- Preserve existing behavior unless the task explicitly changes it.
- Follow repository conventions; explain intentional deviations.
- Test every meaningful change. Never invent, imply, or report test results that did not occur.
- Record omitted validation checks and why they were omitted.
- Ask for clarification when requirements are materially ambiguous or when a decision has significant impact.
- Keep responses and artifacts concise. Include only context needed for the task.

## Completion Gates

These states are distinct:

- **Implementation completed:** the agent believes the requested changes are implemented.
- **Validation completed:** required checks were executed and their results were recorded.
- **Human acceptance:** an authorized human explicitly reviewed and accepted the deliverables.

An agent must never equate its own implementation or validation report with human acceptance. Do not claim acceptance without explicit approval.

## Safety

- Do not modify files outside the agreed scope.
- Do not conceal errors, failures, or unverified behavior.
- Do not declare a completion gate until its evidence exists.
- Human owners remain responsible for approving changes and accepting risk.

## Standards

- Load [engineering principles](standards/engineering-principles.md) for policy questions.
- Load [task management](standards/task-management-standard.md) when planning or tracking work.
- Load [quality assurance](standards/quality-assurance-standard.md) when validating or reviewing changes.
