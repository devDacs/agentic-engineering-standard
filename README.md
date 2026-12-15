# Agentic Engineering Standard

A reusable, vendor-independent foundation for planning, implementing, testing, and reviewing software changes with coding agents.

## What This Repository Provides

- Shared agent guidance in [AGENTS.md](AGENTS.md).
- Engineering principles and workflow standards in [standards/](standards/).
  - [Context and resource efficiency](standards/context-and-resource-efficiency-standard.md).
  - [Agent permission and human approval](standards/agent-permission-and-human-approval-standard.md).
- Reusable task, plan, and review templates in [templates/](templates/).
- Placeholder directories for future specialized skills and agents.
- A beginner-friendly setup guide in [docs/getting-started.md](docs/getting-started.md).

## Design Goals

- Work across compatible coding agents without embedding vendor-specific behavior.
- Keep instructions concise and easy to audit.
- Separate durable engineering principles from task-specific workflows.
- Encourage evidence-based testing and human approval.
- Avoid assumptions about programming languages or frameworks.

## Start Here

1. Read [AGENTS.md](AGENTS.md).
2. Read [Getting Started](docs/getting-started.md).
3. Copy the [task template](templates/task-template.md) for a new task.
4. Use the [implementation plan template](templates/implementation-plan-template.md) when the work is non-trivial.
5. Apply the [context and resource efficiency standard](standards/context-and-resource-efficiency-standard.md) when retrieving context and planning execution.
6. Apply the [agent permission and human approval standard](standards/agent-permission-and-human-approval-standard.md) before consequential operations.
7. Complete the [review report template](templates/review-report-template.md) before handing off.

Agent instructions guide work; they do not replace tests, code review, or human approval.
