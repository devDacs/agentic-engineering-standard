# Task Management Standard

Use this workflow for tasks that need more than a straightforward edit.

## Non-Trivial Tasks

A task is non-trivial when it involves any of the following:

- Multiple files or components.
- Architectural or design decisions.
- Database or API changes.
- Dependencies or configuration changes.
- Security-sensitive behavior.
- Unclear requirements or significant regression risks.

Non-trivial tasks require an implementation plan before modifications. Simple, isolated, low-risk changes may proceed without a separate plan.

## 1. Define the Task

- State the desired outcome and acceptance criteria.
- Record current behavior, constraints, affected areas, scope, and out-of-scope items.
- Identify dependencies, prerequisites, and known risks.
- Identify unresolved questions and ask for clarification when they materially affect the solution.

## 2. Inspect and Plan

- Inspect Git status before editing and identify pre-existing user changes.
- Examine relevant code, configuration, documentation, and tests.
- Identify existing patterns and dependencies.
- Preserve unrelated changes and establish explicit boundaries for the task.
- Break the work into small, independently verifiable steps.
- Describe the validation approach before implementation.

## 3. Implement

- Work in small increments.
- Keep changes within the agreed scope.
- Reuse existing patterns and avoid speculative additions.
- Do not introduce dependencies without demonstrated need and explicit human approval.
- Avoid unrelated refactoring and cleanup.
- Stop and reassess if findings contradict the plan.
- Stop and request guidance when unexpected changes or significant risks invalidate the plan.

## 4. Validate and Review

- Run focused checks, then broader checks where justified by risk.
- Review the complete diff rather than only the most recent edit.
- Record exact checks, outcomes, omitted checks, and the reason for each omission.
- Confirm that no unrelated changes were introduced.

## Task Status

Use these eight statuses consistently:

- **Not started:** scope is defined, but work has not begun.
- **In progress:** implementation or investigation is active.
- **Implementation completed:** the agent believes the requested changes are implemented; this does not imply validation or acceptance.
- **Validation completed:** required checks were executed and their results were recorded; this does not imply human acceptance.
- **Changes requested:** agent review feedback or rejected human acceptance requires changes before the task can progress.
- **Blocked:** progress requires a decision, access, or external information.
- **Awaiting human acceptance:** implementation and validation are complete, agent review has passed, and explicit human approval is requested.
- **Human accepted:** an authorized human has explicitly reviewed and accepted the deliverables.

Task status tracks the overall lifecycle. Agent review status remains separate with these values: **Not started**, **In progress**, **Passed**, **Changes requested**, or **Blocked**. Human acceptance status remains separate with these values: **Not requested**, **Awaiting approval**, **Accepted**, or **Rejected**.

Implementation may move to validation, then agent review. If agent review requests changes, set the task status to **Changes requested**. After changes are implemented and validation is current, review may pass and the task may move to **Awaiting human acceptance**. Rejected acceptance also sets the task status to **Changes requested**. **Human accepted** is valid only after the human acceptance status is **Accepted** and its required evidence is recorded.
