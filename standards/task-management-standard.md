# Task Management Standard

Use this workflow for tasks that need more than a straightforward edit.

## 1. Define the Task

- State the desired outcome and acceptance criteria.
- Record constraints, affected areas, and known risks.
- Identify unresolved questions and ask for clarification when they materially affect the solution.

## 2. Inspect and Plan

- Examine relevant code, configuration, documentation, and tests.
- Identify existing patterns and dependencies.
- Break the work into small, independently verifiable steps.
- Describe the validation approach before implementation.

## 3. Implement

- Work in small increments.
- Keep changes within the agreed scope.
- Reuse existing patterns and avoid speculative additions.
- Stop and reassess if findings contradict the plan.

## 4. Validate and Review

- Run focused checks, then broader checks where justified by risk.
- Review the complete diff rather than only the most recent edit.
- Record exact checks, outcomes, and unverified areas.
- Obtain human approval before final acceptance when required by the project.

## Task State

Use these states consistently:

- **Not started:** scope is defined but work has not begun.
- **In progress:** implementation or investigation is active.
- **Blocked:** progress requires a decision, access, or external information.
- **Ready for review:** changes and evidence are available for review.
- **Complete:** checks and required approvals are finished.
