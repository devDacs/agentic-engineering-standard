# Engineering Principles

These durable principles apply across projects and technologies.

## Core Principles

- **Understand before changing:** inspect the codebase, surrounding behavior, and tests.
- **Protect existing work:** inspect Git status, identify pre-existing changes, and preserve them.
- **Plan before implementing:** define the goal, scope, constraints, and validation approach.
- **Make focused changes:** solve the requested problem without unrelated cleanup.
- **Reuse what exists:** follow established architecture, conventions, and abstractions.
- **Avoid unnecessary dependencies:** add dependencies only when their need is demonstrated and a human approves them.
- **Protect existing behavior:** identify regressions and preserve supported functionality.
- **Test meaningful changes:** use the smallest relevant checks and expand coverage when risk increases.
- **Review before completion:** inspect the diff and evaluate correctness, maintainability, security, and scope.
- **Report evidence honestly:** never invent test results or hide failures.
- **Report omitted checks:** explain why required validation could not be completed.
- **Ask when uncertain:** seek clarification for materially ambiguous requirements or consequential decisions.
- **Stop on invalidating findings:** request guidance when unexpected changes or significant risks make the plan unsafe or inappropriate.
- **Use context efficiently:** keep prompts, plans, and reports concise and relevant.

## Decision Rule

Choose the simplest solution that satisfies the requirements, fits the existing system, and can be verified. When simplicity conflicts with correctness or maintainability, explain the trade-off to the human owner.
