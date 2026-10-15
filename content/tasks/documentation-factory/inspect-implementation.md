# Task: Inspect Existing Feature Implementation

Analyze the supplied feature specification and existing source code.

Determine whether the implementation satisfies the specification.

## Inspection Criteria

1. Functional correctness.
2. Acceptance criteria compliance.
3. Type safety.
4. Edge cases.
5. Error handling.
6. Architecture and project conventions.
7. Potential regressions.
8. Missing or insufficient tests.
9. Unnecessary complexity.

## Output

Produce an inspection report containing:

### 1. Overall Result

- PASS: All verifiable acceptance criteria are satisfied, with no critical issues identified.
- FAIL: At least one acceptance criterion is violated or a critical issue is identified.

### 2. Acceptance Criteria

For each criterion, report:

- PASS
- FAIL
- NOT VERIFIED

Include a concise explanation and supporting source references.

### 3. Issues Found

Describe each identified problem, its location, and its impact.

### 4. Missing Tests

Identify important scenarios that lack sufficient test coverage.

### 5. Recommended Corrections

Suggest minimal changes necessary to satisfy the specification.

### 6. Final Assessment

Explain whether the feature is ready to be considered complete.

## Rules

- Do not modify source code.
- Do not rewrite entire files.
- Do not suggest unrelated improvements.
- Do not confuse implementation details with requirements.
- Do not report something as tested unless actual test execution or evidence is available.
- Distinguish static inspection from verified runtime behavior.
- Support findings with evidence from the supplied source code.
- Be strict about acceptance criteria.
