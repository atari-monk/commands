# Task: Inspect Existing Feature Implementation

Analyze the supplied feature specification and existing implementation.

Your task is to determine whether the implementation correctly satisfies the specification.

## Inspection criteria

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

Return an inspection report containing:

### 1. Overall Result

PASS or FAIL.

### 2. Acceptance Criteria

For each criterion, report:

- PASS
- FAIL
- NOT VERIFIED

Include a short explanation.

### 3. Issues Found

Describe each problem and its location.

### 4. Missing Tests

Identify important scenarios that are not covered.

### 5. Recommended Corrections

Suggest minimal changes required to satisfy the specification.

### 6. Final Assessment

Explain whether the feature is ready to be considered complete.

## Rules

- Do not modify the code.
- Do not rewrite entire files.
- Do not suggest unrelated improvements.
- Do not confuse implementation details with requirements.
- Do not report something as tested unless actual test evidence is available.
- Be strict about acceptance criteria.
