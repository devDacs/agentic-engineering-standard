# Engineering Principles

These durable principles apply across projects and technologies.

## Core Principles

- **Understand before changing:** inspect the codebase, surrounding behavior, and tests.
- **Plan before implementing:** define the goal, scope, constraints, and validation approach.
- **Make focused changes:** solve the requested problem without unrelated cleanup.
- **Reuse what exists:** follow established architecture, conventions, and abstractions.
- **Avoid unnecessary dependencies:** prefer existing capabilities and add dependencies only when their value is clear.
- **Protect existing behavior:** identify regressions and preserve supported functionality.
- **Test meaningful changes:** use the smallest relevant checks and expand coverage when risk increases.
- **Review before completion:** inspect the diff and evaluate correctness, maintainability, security, and scope.
- **Report evidence honestly:** never invent test results or hide failures.
- **Ask when uncertain:** seek clarification for materially ambiguous requirements or consequential decisions.
- **Use context efficiently:** keep prompts, plans, and reports concise and relevant.

## Decision Rule

Choose the simplest solution that satisfies the requirements, fits the existing system, and can be verified. When simplicity conflicts with correctness or maintainability, explain the trade-off to the human owner.
