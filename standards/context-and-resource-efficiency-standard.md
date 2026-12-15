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

Resolve conflicts among normative sources using the applicable host and repository instruction precedence; this standard does not define a universal precedence among them. Keep normative authority distinct from factual evidence:

- **Normative authority:** applicable governing instructions, authorized task requirements, applicable engineering standards, and explicit approved human decisions.
- **Factual evidence:** current repository state, including Git status and diffs; source code and configuration; test results; runtime observations; and command outputs. This evidence shows what exists or occurred; it does not grant authorization, change requirements, or by itself prove compliance.
- **Historical context:** prior work and handoffs, which may be stale or incomplete.
- **Assumptions and suggestions:** unverified interpretations or proposed approaches.

If evidence appears to conflict with a requirement, report the discrepancy and seek resolution rather than treating evidence as permission. Instruction availability, loading, inspection, and demonstrated behavior are distinct; follow the repository’s applicable instructions for reporting those states.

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

**Informative examples only:** depending on the tool, options, configuration, and environment, a version-control diagnostic may refresh metadata; an incremental type check may write build metadata; a build or clean script may replace or delete generated output; a test or coverage runner may write caches or reports; a seed script may alter persistent data; and a publish or deploy action may affect external systems. These examples are non-exhaustive and do not establish the effects of any particular command. Before execution, inspect the actual command, scripts, configuration, affected resources, and environment. Command-specific evidence takes precedence over these examples.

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
