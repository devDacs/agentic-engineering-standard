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

## Risk Classification

Classify risk from actual impact and uncertainty, not keywords alone. Consider scope, reversibility, affected users, security, data integrity, and regression potential.

- **Low:** isolated, reversible work with limited user, security, data, and regression impact. Example: a harmless development-only configuration change.
- **Medium:** multiple components or moderate integration or behavioral impact. Example: a noncritical service change with meaningful regression risk.
- **High:** interfaces or APIs, architecture, database or critical data migration, security-sensitive behavior, production security configuration, critical dependency upgrades, production configuration, critical business rules, or significant regression risk.

When impact or uncertainty is unclear, classify the task at least as Medium and escalate it if it may be High.

## 1. Define the Task

- State the desired outcome and acceptance criteria.
- Record current behavior, constraints, affected areas, scope, and out-of-scope items.
- Identify dependencies, prerequisites, and known risks.
- Record the risk classification and independent-review disposition.
- Identify technical decisions affecting interfaces, architecture, dependencies, or business rules. Obtain explicit human approval unless the decision is already authorized.
- Identify unresolved questions and ask for clarification when they materially affect the solution.

## 2. Inspect and Plan

- Inspect Git status before editing and record staged, unstaged, and untracked changes.
- Identify and preserve pre-existing user changes; do not assume that a clean-looking working tree contains no relevant work.
- Examine relevant code, configuration, documentation, and tests.
- Identify existing patterns and dependencies.
- Preserve unrelated changes and establish explicit boundaries for the task.
- Break the work into small, independently verifiable steps.
- Describe the validation approach before implementation.

## 3. Implement

- Work in small increments.
- One primary coding agent owns implementation; independent review is a separate activity.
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
- Compare final Git status with the initial status.
- Report unexpected changes explicitly and stop if they invalidate the plan or scope.

## Task Status

Use these eight statuses consistently:

- **Not started:** scope is defined, but work has not begun.
- **In progress:** implementation or investigation is active.
- **Implementation completed:** the agent believes the requested changes are implemented; this does not imply validation or acceptance.
- **Validation completed:** required checks were executed and their results were recorded; this does not imply human acceptance.
- **Changes requested:** agent review feedback or human acceptance rejected because corrections are needed requires changes before the task can progress.
- **Blocked:** progress requires a decision, access, or external information.
- **Awaiting human acceptance:** implementation and validation are complete, the risk-based review disposition permits acceptance, and explicit human approval is requested.
- **Human accepted:** an authorized human has explicitly reviewed and accepted the deliverables.

Task status tracks the overall lifecycle. Agent review status remains separate with these values: **Not started**, **In progress**, **Passed**, **Changes requested**, **Blocked**, **Not required**, or **Skipped**. Human acceptance status remains separate with these values: **Not requested**, **Awaiting approval**, **Accepted**, or **Rejected**.

Agent review status has these meanings:

- **Not started:** review is expected but has not begun.
- **In progress:** review has started and is ongoing.
- **Passed:** review completed successfully.
- **Changes requested:** review found corrections that must be resolved and revalidated.
- **Blocked:** review cannot proceed because a decision, access, or external information is required.
- **Not required:** low-risk work has no independent review and no review was undertaken.
- **Skipped:** an optional or recommended review was intentionally omitted with documented human approval.

If a review has started, report its actual progress or outcome; do not use **Not required** or **Skipped** retroactively. A skipped review requires a reason, approving person, and approval date. A skipped review is never reported as **Passed**.

Independent review policy:

- **Low-risk:** review is not required. Use **Not required** when no review is undertaken.
- **Medium-risk:** review is recommended. Use **Passed** when performed, or **Skipped** with approved evidence when omitted.
- **High-risk:** review is mandatory and must reach **Passed**. **Not required** and **Skipped** are invalid.

Implementation may move to validation, then to the risk-based review disposition. If review requests changes, set the task status to **Changes requested** and revalidate after correction. If review is blocked, set the task status to **Blocked**. After validation and an allowed review disposition, the task may move to **Awaiting human acceptance**.

Human acceptance rejected because corrections are needed sets the task status to **Changes requested**. Human acceptance rejected without requested corrections sets the task status to **Blocked** pending explicit human decision or clarification; it is not automatically **Changes requested**. **Human accepted** is valid only after the human acceptance status is **Accepted**, required evidence is recorded, and the risk-based review condition is satisfied.
