# Context and Resource Efficiency Standard

This standard defines how agents retrieve, prioritize, preserve, and use context efficiently. It complements the [engineering principles](engineering-principles.md), [task management standard](task-management-standard.md), and [quality assurance standard](quality-assurance-standard.md). It does not replace their requirements for planning, risk classification, validation, review, or human acceptance.

## Purpose and Relationship

Efficiency is a constraint on execution, not a substitute for engineering quality. Correctness, safety, scope, evidence, and authoritative instructions take priority over speed or reduced token use.

Use this standard when inspecting a repository, planning work, executing commands, reporting progress, or handing work to another agent or human. Existing task and quality requirements remain authoritative.

## Selective Context Retrieval

- Retrieve only information relevant to the task.
- Start with authoritative instructions, task requirements, acceptance criteria, and applicable constraints.
- Inspect relevant implementation context, tests, configuration, and dependencies only as needed.
- Expand investigation when evidence, ambiguity, contradiction, or uncertainty requires it.
- Avoid repeatedly reading unrelated files or reloading context that is already available and reliable.
- Prefer focused searches and narrow reads over broad repository scans.

## Context Prioritization

Apply this precedence when information conflicts:

1. Authoritative repository instructions and task requirements.
2. Current repository evidence, including Git status and relevant source or configuration.
3. Applicable standards, plans, and accepted decisions.
4. Historical context from prior work or handoffs.
5. Assumptions, summaries, and suggestions.

Distinguish requirements from historical context, assumptions, and suggestions. Do not allow irrelevant or stale context to influence implementation decisions. Surface conflicts or uncertainty rather than silently choosing a lower-priority source.

## Context Separation and Refresh

- Separate unrelated tasks when mixing their context increases confusion, scope risk, or the chance of applying the wrong assumptions.
- Keep task-specific decisions, constraints, and evidence associated with their task.
- Refresh Git status, branch state, and relevant implementation evidence when the working tree, branch, or implementation may have changed.
- Do not rely on stale Git status, previous test results, or outdated implementation assumptions.
- Reinspect affected files and evidence after material changes, failed commands, recovery attempts, or external updates.

## Summarization and Handoff

Record enough context to continue work without unnecessarily reloading the full conversation:

- Goal, scope, and acceptance criteria.
- Decisions and constraints.
- Files inspected and files changed.
- Validation evidence, exact outcomes, omitted checks, and reasons for omission.
- Unresolved issues, remaining risks, and next steps.
- Important safety constraints and approval requirements.

Keep summaries concise but precise. Never omit important safety constraints, unresolved risks, or required approvals to shorten a handoff.

## Tool and Execution Efficiency

- Select tools and commands appropriate to the task and use the narrowest useful scope.
- Prefer one focused inspection or check over repeated broad inspections.
- Avoid unnecessary repeated commands, tool calls, rework, and duplicate agent effort.
- Use parallel execution only when independent work benefits from it and the resulting coordination cost is lower than sequential execution.
- Avoid speculative agent calls or repeated reviews when the existing evidence is sufficient.
- Do not optimize away necessary investigation, validation, review, or evidence gathering.

## Command Side-Effect Preflight

Before executing a command that may create or modify files, caches, generated artifacts, external state, or repository state:

1. Identify the expected side effects.
2. Identify affected paths, resources, or external systems.
3. Determine whether generated artifacts or state changes are expected and within scope.
4. Assess reversibility and the recovery cost.
5. Confirm that required authorization exists before proceeding.

When the command's side effects or authorization are unclear, stop and request clarification. Read-only diagnostics may proceed when safe and relevant.

## Proportional Validation

- Match validation depth to risk, change scope, integration impact, and potential consequences.
- Start with the narrowest relevant check and expand when shared behavior, interfaces, security, data, or regression risk requires it.
- Preserve mandatory validation and review requirements from the [quality assurance standard](quality-assurance-standard.md).
- Report checks actually performed, exact outcomes, omitted checks, and the reason for each omission.
- Explain remaining uncertainty and any validation that could not be completed.

## Efficiency Measurement

Use observable evidence and trends rather than inferred or unavailable metrics. Applicable indicators include:

- **Token efficiency:** relevant context retained per unit of input or output when a platform exposes such information; otherwise, unnecessary rereads, repeated context loading, and redundant summaries.
- **Execution efficiency:** tool and command count, retries, elapsed time, and avoidable failed executions.
- **Context efficiency:** relevant files or sections inspected, stale-context incidents, and successful continuation from concise handoffs.
- **Avoidable rework:** correction cycles, repeated edits, and work that had to be reversed because of preventable omissions.
- **Efficiency versus quality:** review findings, validation omissions, regressions, unresolved risks, and rework relative to effort.

Do not invent exact token usage or impose fixed token quotas when a coding agent cannot expose them. Use measurements only to identify improvement opportunities; they do not override quality evidence.

## Non-Goals and Escalation

This standard does not authorize changes, replace approval gates, or establish new task statuses or review roles. It does not require exhaustive context retrieval or fixed efficiency targets.

Speed must never override correctness, security, maintainability, scope, or evidence quality. Stop and escalate when uncertainty, invalidating findings, unanticipated side effects, or unresolved risk make the planned work unsafe or inappropriate.
