# Quality Assurance Standard

Quality is demonstrated by evidence, not by assertion.

## Validation Expectations

- Select checks based on the change's risk and the project's existing tooling.
- Run the narrowest relevant test or check first.
- Run broader checks when the change affects shared behavior, interfaces, or integrations.
- Add or update tests when a behavior is introduced or corrected and the project has a test convention.
- Never fabricate test results, conceal failures, or describe an unexecuted check as passing.

## Review Checklist

- Does the change meet every acceptance criterion?
- Is the scope minimal and free of unrelated edits?
- Does it preserve existing behavior?
- Does it follow repository conventions?
- Are errors and edge cases handled appropriately?
- Are dependencies, security implications, and performance impacts acceptable?
- Are tests sufficient for the risk?
- Are unresolved risks and unverified items explicit?

## Completion Evidence

Report:

- Files or behavior changed.
- Checks run and their exact outcomes.
- Known limitations or follow-up work.
- Human approvals or decisions still required.

Instructions guide agents; tests, review, and human approval remain required.
