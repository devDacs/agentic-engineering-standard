# Quality Assurance Standard

Quality is demonstrated by evidence, not by assertion.

## Validation Expectations

- Select checks based on the change's risk and the project's existing tooling.
- Run the narrowest relevant test or check first.
- Run broader checks when the change affects shared behavior, interfaces, or integrations.
- Add or update tests when a behavior is introduced or corrected and the project has a test convention.
- Never fabricate test results, conceal failures, or describe an unexecuted check as passing.
- Report commands actually executed, their exact outcomes, and commands not executed.
- Record omitted checks and explain why each one was omitted.
- Report exact commands and outcomes rather than general claims such as "tests pass."
- Passing tests do not prove correctness; inspect the actual source and behavior for the task's risk.

## Review Checklist

- Does the change meet every acceptance criterion?
- Is the scope minimal and free of unrelated edits?
- Does it preserve existing behavior?
- Does it follow repository conventions?
- Are errors and edge cases handled appropriately?
- Are dependencies, security implications, and performance impacts acceptable?
- Are tests sufficient for the risk?
- Are unresolved risks and unverified items explicit?
- Were unrelated or pre-existing changes preserved?
- Are dependency changes justified and explicitly approved?

## Independent Review

An independent reviewer must:

- Be separate from the primary implementation agent.
- Inspect the actual source code and complete change set, not only implementation-agent claims.
- Check correctness, boundaries, error handling, tests, scope, regressions, and security implications appropriate to the task.
- Classify findings as confirmed defects, potential risks, or optional improvements.
- Provide evidence and file references for every finding.
- Avoid modifying files during a review-only task.
- State the review status and remaining limitations explicitly.

Apply the risk-based review policy:

- **Low-risk:** independent review is not required. If no review is undertaken, record agent review status **Not required**.
- **Medium-risk:** independent review is recommended. It may be performed or skipped with a reason, approving person, and approval date; a skipped review must use agent review status **Skipped** and must not be reported as passed.
- **High-risk:** independent review is mandatory. The review must reach **Passed** before human acceptance; **Not required** and **Skipped** are invalid.

If review work has started, record its actual progress or outcome. Do not retroactively label a started review as **Not required** or **Skipped**.

## Defect Correction and Regression Prevention

For each confirmed defect:

1. Record the finding, evidence, affected location, and expected behavior.
2. Prepare a correction plan and obtain approval when the correction changes an unapproved contract, design decision, dependency, or business rule.
3. Apply the correction within the approved scope.
4. Add or update a regression test when practical.
5. Re-run focused validation and broader checks justified by risk.
6. Request independent review again when the defect or correction has significant risk.

If an agent-review finding requires correction, set agent review status to **Changes requested** and task status to **Changes requested**. If human acceptance is rejected because corrections are needed, use the same task transition. If human acceptance is rejected without requested corrections, keep the task **Blocked** until the human provides a decision or clarification.

## Completion Evidence

Report:

- Files or behavior changed.
- Checks run, exact commands, and outcomes.
- Checks omitted and the reason for each omission.
- Agent review status and evidence.
- Risk classification and review disposition.
- For a skipped review: reason, approving person, and approval date.
- Known limitations or follow-up work.
- Human approvals or decisions still required.

Implementation and validation are agent-reported states. Human acceptance requires explicit approval from an authorized human.
