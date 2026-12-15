# Agent Permission and Human Approval Standard

This standard governs when agents may execute operations and when they require engineering authorization or human approval. It complements the [engineering principles](engineering-principles.md), [task management standard](task-management-standard.md), and [quality assurance standard](quality-assurance-standard.md). It does not replace their risk classifications, lifecycle statuses, review requirements, or human-acceptance rules.

## Purpose and Relationship

An agent's ability to execute a tool or command does not by itself authorize the agent to make a particular engineering decision or perform a consequential action. Authorization and approval must be evaluated separately from execution permission.

Use this standard before making changes or executing operations that may affect scope, data, infrastructure, external systems, repository history, or recovery state. Existing task requirements and the applicable standards remain authoritative.

## Four Distinct Concepts

- **Tool or platform permission:** the host grants the agent technical capability to execute an operation.
- **Engineering authorization:** the agent has sufficient task scope and engineering authority to make a particular decision or change.
- **Human approval:** an authorized human explicitly approves a consequential operation before it occurs.
- **Human acceptance:** an authorized human explicitly accepts completed work after implementation, validation, and any required review.

Tool or platform permission never independently grants engineering authorization, human approval, or final human acceptance.

## Authorization Scope and Evidence

Before acting, establish:

- The intended operation and affected scope.
- The expected files, data, resources, or external systems.
- Expected side effects and whether they are reversible.
- Relevant risk, security, data-integrity, and external consequences.
- Existing task authorization or the approval still required.
- The evidence supporting the decision.

Explicit task authorization permits ordinary, in-scope implementation changes when the intended files and work are sufficiently clear. It does not require repetitive approval for every ordinary file edit already authorized by the task.

Authorization must identify the intended action and scope sufficiently clearly. A general instruction, broad execution setting, or prior approval for a different operation does not authorize a new or expanded action.

## Operation-Specific Authorization Boundaries

The following operations require separate, explicit human approval unless the task or project has already provided authorization that is specific to the operation and scope:

- Dependency installation, removal, or upgrades.
- Database creation, modification, migration, deletion, or other data operations.
- Infrastructure, production configuration, security configuration, or deployment changes.
- External publication, communication, or interactions with external systems.
- Staging, committing, pushing, merging, or other repository-history operations.
- Destructive, irreversible, or broadly state-changing operations.
- Recovery actions that reset, delete, overwrite, revert, clean, reinstall, or otherwise modify state.
- Scope expansion or changes to accepted requirements, interfaces, architecture, dependencies, or business rules.

The agent may perform ordinary implementation edits within a clearly authorized task without requesting approval for each edit. A task's general implementation authorization does not automatically authorize any consequential operation listed above.

## Human Approval Gates

Require human approval before a consequential operation, not retroactively. Use risk, reversibility, impact, security, data integrity, and external consequences to determine whether approval is required.

Approval is required when:

- The operation is irreversible or difficult to reverse.
- It affects shared, production, external, sensitive, or critical systems or data.
- It changes repository history or publishes work externally.
- It expands scope or changes an approved technical decision.
- The affected state cannot be reconstructed reliably.
- The expected consequences are uncertain or potentially high impact.

Record the approved operation and scope, approver, approval evidence, and any conditions. If approval is incomplete or ambiguous, do not proceed.

## Human-Controlled Authorship and Attribution

AI agents must not independently assign themselves authorship, co-authorship, contributor credit, or equivalent attribution for work they perform.

Specifically, agents must not:

- Add themselves as Git commit co-authors using `Co-authored-by` trailers or equivalent metadata.
- Add their names, identities, bot accounts, or AI identities to author or contributor fields.
- Add themselves to pull request authorship, contributor acknowledgments, release credits, documentation credits, or project attribution.
- Modify existing authorship or attribution metadata to include themselves.
- Claim human authorship or imply that a human performed work actually performed by an agent.

Human authorization is required before adding, changing, or publishing agent attribution. Tool access, repository permissions, or task authorization do not independently grant permission to assign agent authorship.

This restriction does not prevent an agent from accurately disclosing its involvement when requested or required by applicable project policy. Disclosure of AI assistance is distinct from claiming authorship or contributor credit. Reporting which agent or tool performed work, including in internal audit records, does not by itself assign authorship or contributor credit.

Nothing in this rule prohibits ordinary human authorship or attribution. It does not authorize agents to change existing authorship or attribution metadata without applicable human authorization.

Human-controlled authorship and attribution must be preserved across commits, pull requests, releases, and other project artifacts.

## Stop Conditions

Stop and request clarification or authorization when:

- Instructions, acceptance criteria, or scope are ambiguous.
- Unexpected existing work or conflicting changes are found.
- A requested action would expand scope or change an approved decision.
- Side effects are unanticipated or cannot be assessed reliably.
- Recovery is uncertain or a prior recovery attempt failed.
- Required validation, review, evidence, access, or approval is missing.
- A high-impact uncertainty remains unresolved.
- The available permission is insufficient to establish engineering authorization.

When stopped, preserve the current evidence and state. Use the existing **Blocked** task status when required authorization, access, or information is unavailable. Do not proceed on assumptions or reinterpret permission as approval.

## Diagnostic Actions Versus Recovery Operations

Read-only diagnostics may proceed when safe, relevant, and within scope. They may include inspecting files, Git status, logs, configuration, and non-mutating test or query commands.

Diagnostic actions must not conceal or alter state. Before a diagnostic command that may write state, apply the side-effect preflight in the [context and resource efficiency standard](context-and-resource-efficiency-standard.md).

Recovery is different from diagnosis. An agent must not reset, delete, overwrite, revert, clean, reinstall, or otherwise modify state to recover from a failure without the required authorization. If recovery is uncertain, stop, preserve evidence, and request explicit approval describing the intended operation and scope.

## Vendor-Neutral Governance

This policy applies to coding agents and development environments generally. It does not depend on a particular platform, editor, agent product, or permission mode.

Autopilot, broad tool permissions, terminal access, repository access, or other execution settings do not eliminate engineering authorization or human approval requirements. Tool-specific adapters may be defined separately when needed; they are not part of this core standard.

## Existing Lifecycle Integration

This standard preserves the existing [task management standard](task-management-standard.md):

- The existing task statuses remain unchanged.
- Engineering authorization and approval are recorded within task planning and evidence, not as new lifecycle statuses.
- Missing approval or clarification may make a task **Blocked**.
- Implementation completion does not imply validation, review, or human acceptance.
- Human acceptance remains a separate final gate under the existing task-management and quality-assurance standards.
- Existing risk classifications and review requirements determine the appropriate review and acceptance path.

An agent's report, validation result, or review verdict does not replace explicit human acceptance.
