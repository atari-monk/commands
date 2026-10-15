# The Human-Powered Coding Factory
### A one-day setup for building game features with ChatGPT, Python, Git and your terminal

**Objective:** Turn feature ideas into working, tested, committed code through a repeatable production line.

**Principle:** You are the operator. ChatGPT is the engineer. Python scripts are the machinery. Git is the safety system.

No agents. No APIs. No subscriptions. No complicated infrastructure.

Just ChatGPT + you + scripts.

## 1. The production line

Every feature goes through the same pipeline:

```text
       FEATURE IDEA
            |
            v
     1. SPECIFICATION
       ChatGPT writes
            |
            v
       2. INSPECTION
      You approve plan
            |
            v
       3. IMPLEMENTATION
      ChatGPT writes code
            |
            v
       4. APPLICATION
      Python applies changes
            |
            v
       5. QUALITY CONTROL
      Scripts + tests + build
            |
            v
       6. INSPECTION
      ChatGPT reviews results
            |
            v
       7. CORRECTION
      Fix errors and repeat
            |
            v
       8. COMMIT
        Git saves work
            |
            v
       NEXT FEATURE
```

**One feature = one production cycle.**

Never mix multiple unrelated features into one cycle.

## 2. Build the factory (maximum one day)

### Phase A — Safety system (30 minutes)

- [ ] Install Git.
- [ ] Initialize Git in your game project.
- [ ] Create a clean baseline commit.
- [ ] Never let ChatGPT work on your only copy.
- [ ] One Git branch per feature.

Commands:

```bash
git init
git add .
git commit -m "Initial project baseline"
```

### Phase B — Factory structure (30 minutes)

Create this structure:

```text
game-project/
│
├── src/
│
├── factory/
│   ├── tasks/
│   ├── context/
│   ├── logs/
│   ├── templates/
│   └── scripts/
│
└── package.json
```

Purpose:

| Directory | Purpose |
|---|---|
| tasks | Feature specifications |
| context | Project documentation |
| logs | Build and test results |
| templates | Reusable ChatGPT prompts |
| scripts | Python automation |

### Phase C — Build three Python scripts (2 hours)

Don't build a complicated application. Three scripts are enough.

**1. `start.py` — Start production**

Responsibilities:
- Check Git working tree.
- Create a feature branch.
- Create a feature task directory.
- Record the starting Git commit.

Usage:

```bash
python factory/scripts/start.py collision-system
```

**2. `context.py` — Prepare project context**

Responsibilities:
- Generate project directory tree.
- Collect `package.json`.
- Collect TypeScript configuration.
- Collect selected source files.
- Exclude `node_modules`, `dist`, `.git` and generated files.
- Save everything into a context file.

Usage:

```bash
python factory/scripts/context.py
```

You upload the resulting context to ChatGPT.

**3. `check.py` — Quality control**

Responsibilities:
- Run TypeScript build.
- Run lint.
- Run tests.
- Capture terminal output.
- Save results into `factory/logs/`.

Usage:

```bash
python factory/scripts/check.py
```

Use the actual commands defined by your project. Don't assume every project has all three.

### Phase D — Prepare ChatGPT templates (1 hour)

Create four reusable prompts.

**Template 1 — Architect**

```text
Analyze the requested feature.

Inspect the supplied project context.

Return:
1. Feature specification.
2. Implementation plan.
3. Files that need modification.
4. Potential risks.
5. Acceptance criteria.

Do not write code yet.

Keep the implementation minimal.
Respect existing architecture.
```

**Template 2 — Developer**

```text
Implement the approved specification.

Rules:
- Modify only necessary files.
- Follow existing conventions.
- Avoid unnecessary abstractions.
- Do not break existing functionality.
- Keep the implementation minimal.

Return complete file contents or unified Git diffs.
Clearly identify every modified file.
Do not invent missing project information.
```

**Template 3 — Inspector**

```text
Review the implementation.

Inspect:
- Correctness.
- Architecture.
- Type safety.
- Edge cases.
- Unnecessary complexity.
- Potential regressions.

Compare implementation against acceptance criteria.

Return:
PASS or FAIL.

For FAIL, provide specific corrections.
Do not rewrite unrelated code.
```

**Template 4 — Repair**

```text
Analyze the supplied build/test errors.

Identify root causes.

Provide minimal corrections.

Do not rewrite working code.
Do not introduce unrelated changes.

Return unified Git diffs.
```

---

## 3. The actual production workflow

This is the most important part. Follow these steps for EVERY feature.

| Step | Operator | Action |
|---|---|---|
| 1 | You | Describe the feature |
| 2 | Script | Create branch and task directory |
| 3 | Script | Generate project context |
| 4 | ChatGPT | Produce specification |
| 5 | You | Approve specification |
| 6 | ChatGPT | Produce implementation |
| 7 | You | Inspect proposed changes |
| 8 | Script/Git | Validate and apply patches |
| 9 | Script | Run build, lint and tests |
| 10 | ChatGPT | Inspect errors and implementation |
| 11 | ChatGPT | Produce corrections |
| 12 | You | Apply corrections |
| 13 | Script | Run quality control again |
| 14 | You | Approve feature |
| 15 | Git | Commit changes |

**Important:** Use `git apply --check` before applying ChatGPT-generated patches. Never blindly execute generated shell commands.

---

## 4. The feature specification standard

Every feature must have five things:

1. **Purpose:** What are we building?
2. **Behavior:** How should it work?
3. **Constraints:** What must not change?
4. **Acceptance criteria:** How do we know it works?
5. **Out of scope:** What are we NOT building?

Example:

```text
FEATURE: Circle collision detection

PURPOSE:
Detect collisions between two circles.

BEHAVIOR:
Return true when circles overlap.

CONSTRAINTS:
- TypeScript.
- Use existing Vector2D.
- No external dependencies.

ACCEPTANCE:
- Detect overlapping circles.
- Detect touching circles.
- Reject separated circles.
- Handle different radii.

OUT OF SCOPE:
- Rectangle collisions.
- Physics response.
```

This prevents ChatGPT from turning a small feature into an architectural renovation.

---

## 5. Production rules

These are non-negotiable.

- One feature per branch.
- One feature per specification.
- Never implement before approving the specification.
- Never apply code without reviewing it.
- Never skip automated checks.
- Never fix unrelated problems during production.
- Never overwrite working code without a Git checkpoint.
- Keep features small.
- Commit immediately after acceptance.
- Update project documentation when architecture changes.

**If a feature becomes too large, split it into smaller features.**

---

## 6. Your one-day implementation schedule

| Time | Task |
|---|---|
| 09:00–09:30 | Git safety setup |
| 09:30–10:00 | Create factory structure |
| 10:00–12:00 | Write three Python scripts |
| 12:00–13:00 | Prepare ChatGPT templates |
| 13:00–14:00 | Test context generation |
| 14:00–15:00 | Test patch application |
| 15:00–16:00 | Test automated quality control |
| 16:00–17:00 | Run one real feature through the factory |

**Deadline: One working day. Stop adding features to the factory after that.**

---

## 7. Definition of DONE

Your factory is operational when you can:

- [ ] Start a feature with one terminal command.
- [ ] Generate project context with one command.
- [ ] Send context to ChatGPT.
- [ ] Receive a specification.
- [ ] Approve implementation.
- [ ] Receive code patches.
- [ ] Apply patches safely.
- [ ] Run all automated checks with one command.
- [ ] Send failures back to ChatGPT.
- [ ] Commit the finished feature.

If all ten work, you have your machine.

---

## 8. The most important optimization

Don't try to make ChatGPT remember your entire project.

Instead, maintain three permanent documents:

| Document | Contents |
|---|---|
| `ARCHITECTURE.md` | How the engine works |
| `CONVENTIONS.md` | Coding rules and design decisions |
| `ROADMAP.md` | Planned features and priorities |

Include these in every relevant context package.

Update them when decisions change.

This is your factory's institutional knowledge.

---

**My final recommendation:** Build the simplest possible version first. Three Python scripts, four prompts, Git, and ChatGPT. Don't build an agent framework, don't introduce databases, don't introduce APIs, and don't spend a week automating something you can already do manually.

Your first objective is to get one feature through the entire production line successfully.

Then repeat.

That's your coding factory.