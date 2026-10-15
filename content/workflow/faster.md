Then I think you've already found the right workflow. And I wouldn't introduce another Python script.

You have the most important component already: **your Prompt script.**

Let's build around it, not replace it.

### Your actual workflow

```text
       FEATURE IDEA
            |
            v
       PROMPT SCRIPT
       (collect context)
            |
            v
          CHATGPT
       (generate code)
            |
            v
       YOU APPLY CODE
            |
            v
       YOU RUN TESTS
            |
            v
        GIT COMMIT
            |
            v
       NEXT FEATURE
```

That's perfectly reasonable.

### What I'd optimize instead

I'd focus on three things:

**1. Better JSON configurations**

Your Prompt script should make it easy to select exactly which files ChatGPT needs for a particular feature.

For example:

- Vector mathematics.
- Collision detection.
- Rendering.
- Input handling.
- Game objects.

No unnecessary project context.

**2. Better prompt templates**

Instead of lengthy specifications, use a short instruction:

```text
Implement this feature in the existing project.

Reuse existing architecture.
Modify all necessary files.
Update exports where necessary.
Preserve existing functionality.

Return complete code for modified files.
Do not explain unless necessary.

FEATURE:
Implement circle-circle collision detection.
```

**3. Faster implementation iterations**

Don't ask ChatGPT to produce an enormous implementation all at once.

Work in small increments:

- Implement.
- Apply.
- Test.
- Report errors.
- Correct.

Small changes are easier to integrate and debug.

### My real recommendation

Don't build anything else right now.

You already have:

- A context collection mechanism.
- A prompt generation mechanism.
- ChatGPT for implementation.
- Yourself for integration and quality control.
- Git for version control.

That's enough.

**The bottleneck isn't necessarily automation. It's how quickly we can turn a feature description into correct, compatible code.**

I'd rather improve your existing `Prompt` script and its JSON configurations than introduce a second system.

And since you're burned out, let's not build anything today.

When you're ready, show me your existing Prompt script and one of its JSON configurations. We can make that single tool significantly better without changing your workflow.
