I would definitely create a **small retrospective workflow** for these features.

You don't need to rebuild the entire coding factory or pretend that you followed the original production process. That would be unnecessary work.

You already have two valuable things:

1. A description of what each feature should do.
2. The actual implementation.

What you're missing is a formal specification and verification that the implementation actually satisfies the intended behavior.

I'd introduce a small workflow called **Feature Documentation & Verification**.

# 1. The mini workflow

For every feature you've already implemented, follow these steps:

```text
       EXISTING FEATURE
              |
              v
       1. PROVIDE INPUT
        Description + Code
              |
              v
              v
       2. RECONSTRUCT SPEC
           ChatGPT
              |
              v
        3. REVIEW SPEC
             You
              |
              v
       4. IMPLEMENTATION AUDIT
           ChatGPT
              |
              v
        5. REVIEW RESULTS
             You
              |
              v
       6. OPTIONAL FIXES
              |
              v
       7. DOCUMENT FEATURE
              |
              v
          COMPLETED
```

Notice something important: **we don't immediately change the code.**

First, we document what already exists and establish whether it works as intended.

# 2. Create two additional ChatGPT prompts

You only need two prompts for this process.

## Prompt 1 — Specification Generator

The purpose is to reconstruct a proper feature specification from your existing description and implementation.

The important distinction is that ChatGPT must not blindly assume the existing implementation is correct.

# Task: Reconstruct Feature Specification

I have an existing feature that has already been implemented.

I will provide:

1. A description of the intended feature.
2. The current source code.
3. Relevant project context, if necessary.

Your task is to produce a formal feature specification.

## Instructions

Analyze both the description and implementation.

Use the description as the primary source of intended behavior.

Use the implementation to understand:

- Existing functionality.
- Internal behavior.
- Dependencies.
- Architectural decisions.
- Implementation constraints.

Do not assume that everything in the existing implementation is correct.

Identify discrepancies between the intended behavior and actual implementation.

## Output

Produce the following:

1. FEATURE NAME
2. PURPOSE
3. EXPECTED BEHAVIOR
4. IMPLEMENTATION OVERVIEW
5. CONSTRAINTS
6. DEPENDENCIES
7. ACCEPTANCE CRITERIA
8. OUT OF SCOPE
9. POTENTIAL ISSUES

## Rules

- Do not modify the source code.
- Do not propose unnecessary refactoring.
- Do not invent requirements.
- Clearly distinguish confirmed behavior from assumptions.
- Identify missing information instead of guessing.
- Keep the specification concise and technically accurate.

The result will be reviewed and approved before implementation auditing.

## Prompt 2 — Implementation Inspector

Once you approve the specification, give ChatGPT the specification and the relevant source code.

Its job is to determine whether the implementation satisfies the requirements.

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

# 3. Where should you save everything?

I'd slightly extend your existing factory structure.

```text
factory/
│
├── tasks/
│   ├── collision-system/
│   │   ├── description.md
│   │   ├── specification.md
│   │   ├── inspection.md
│   │   └── implementation-notes.md
│   │
│   ├── measuring-tape/
│   │   ├── description.md
│   │   ├── specification.md
│   │   ├── inspection.md
│   │   └── implementation-notes.md
│   │
│   └── ...
│
├── context/
├── logs/
├── templates/
└── scripts/
```

Here's the purpose of each document:

| Document                  | Contents                                         |
| ------------------------- | ------------------------------------------------ |
| `description.md`          | Your original feature description                |
| `specification.md`        | Formal, approved feature specification           |
| `inspection.md`           | ChatGPT's implementation audit                   |
| `implementation-notes.md` | Important implementation decisions, if necessary |

You don't need to copy the source code into these directories. Keep the actual implementation in `src/`.

# 4. One important distinction: documentation versus verification

I would treat these as two separate activities.

**Documentation:**

- What should the feature do?
- How should it behave?
- What are its constraints?
- What are its acceptance criteria?

**Verification:**

- Does the code satisfy those criteria?
- Are there bugs?
- Are important cases missing?
- Are there sufficient tests?

A feature can have excellent documentation and still have a broken implementation.

Likewise, a feature can work perfectly but have poor documentation.

You want both.

# 5. My recommendation: Don't automate this yet

At this stage, I wouldn't write another Python script.

You already have a production factory in mind. First, use these two prompts manually.

Run approximately three existing features through this mini workflow.

Pay attention to:

- How much context ChatGPT needs.
- Whether specifications are accurate.
- Whether inspection reports are useful.
- Whether the process reveals actual problems.

After that, you'll know what is worth automating.

---

## 6. How this fits into your coding factory

I'd actually introduce two different production processes:

| Process                      | Purpose                                    |
| ---------------------------- | ------------------------------------------ |
| Retrospective workflow       | Document and verify existing features      |
| Standard production workflow | Specify, implement and verify new features |

Your existing features don't need to go through implementation again unless the inspection reveals problems.

New features follow the full production line.

**My final recommendation:** Start with the two prompts above. Your immediate goal should be to turn your existing feature descriptions and implementations into documented, verified features.

This way, when you eventually have 20, 30 or 50 features in your engine, you won't just have code that happens to work. You'll have a documented engine with explicit requirements and a clear understanding of what has actually been verified.
