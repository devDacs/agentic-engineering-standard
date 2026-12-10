# Agentic Engineering Guidance

These instructions apply to all coding agents working in this repository. They define shared engineering behavior; project-specific instructions may add requirements but must not conflict with them.

## Workflow

1. Read the task and identify acceptance criteria, constraints, and unresolved questions.
2. Inspect the existing codebase, architecture, conventions, and tests before editing.
3. Plan the smallest complete change. Use the implementation plan template when the task is non-trivial.
4. Implement only what is required, reusing existing patterns and abstractions.
5. Run focused checks first, then broader checks when appropriate.
6. Review the diff for correctness, regressions, security, and unnecessary complexity.
7. Report what changed, what was verified, and any remaining risks or unverified items.

## Engineering Rules

- Prefer minimal, focused changes over broad rewrites.
- Avoid unnecessary dependencies and speculative abstractions.
- Preserve existing behavior unless the task explicitly changes it.
- Follow repository conventions; explain intentional deviations.
- Test every meaningful change. Never invent, imply, or report test results that did not occur.
- Ask for clarification when requirements are materially ambiguous or when a decision has significant impact.
- Keep responses and artifacts concise. Include only context needed for the task.
- Do not treat agent instructions as a substitute for tests, review, or human approval.

## Safety and Completion

- Do not overwrite unrelated work or modify files outside the task's scope.
- Do not conceal errors, failures, or unverified behavior.
- Do not declare completion until required checks have been run and the resulting changes have been reviewed.
- Human owners remain responsible for approving changes and accepting risk.

## Standards

- [Engineering principles](standards/engineering-principles.md)
- [Task management](standards/task-management-standard.md)
- [Quality assurance](standards/quality-assurance-standard.md)
