# LLM Prompt Philosophy

I think you've identified a genuinely interesting problem with prompt engineering.

There are two competing principles:

1. **Flexibility:** Every task is different. You should be able to describe what you want naturally without maintaining a library of instructions.
2. **Consistency:** When you repeat a task, you want predictable results without having to reconstruct the requirements every time.

Neither principle is wrong. The difficulty is finding the right boundary between them.

## I think the solution is three layers

**1. Persistent instructions**

Things that should apply almost everywhere.

For example:

- Your coding conventions.
- Your preferred communication style.
- General formatting preferences.

These shouldn't need to be repeated in every conversation.

**2. Reusable task definitions**

Things you perform repeatedly and where consistency matters.

For example:

- Text summarization.
- Text reproduction for speech.
- Generating technical specifications.
- Code reviews.

These deserve dedicated prompts because they define repeatable workflows.

**3. Ordinary instructions**

Everything else.

Just describe the task in natural language. No dedicated prompt required.

## The important distinction

I'd introduce one simple rule for deciding whether a prompt deserves to exist:

**Does this prompt save more effort than it costs to maintain?**

If you use something twice a year, probably not.

If you use it every week and expect consistent results, probably yes.

If it contains instructions that should apply to every project, it probably belongs in persistent instructions rather than a separate prompt.

## One more thought

I suspect the biggest mistake people make is treating prompts as reusable commands rather than reusable specifications.

A good reusable prompt shouldn't prescribe every step ChatGPT must perform.

It should define:

- The objective.
- The constraints.
- The expected output.
- The quality criteria.

Then let the model figure out how to accomplish the task.

**My philosophy would be: maintain a small library of reusable specifications, not a massive library of prompts.**

That seems like a much more sustainable approach.

---

# Structure

I think you're moving towards a useful distinction: **tasks versus guidelines**.

Your collection contains two fundamentally different things:

1. Instructions defining what ChatGPT should accomplish.
2. Instructions defining how ChatGPT should accomplish it.

I'd organize them like this:

```text
content/
├── tasks/
│   ├── srs/
│   │   ├── from-code.md
│   │   ├── from-description.md
│   │   ├── refactor.md
│   │   ├── sync.md
│   │   └── unit-test-specification.md
│   ├── text-summary.md
│   └── text-reproduction.md
│
├── guidelines/
│   ├── code-style.md
│   └── writing-style.md
│
└── templates/
    ├── specification.md
    └── simple-specification.md
```

### Why these names?

| Folder       | Purpose                                      |
| ------------ | -------------------------------------------- |
| `tasks`      | Defines what needs to be done.               |
| `guidelines` | Defines rules and preferences to follow.     |
| `templates`  | Defines the structure of expected documents. |

### My recommendation

I'd choose **`guidelines`** rather than `instructions` or `rules`.

- `Instructions` is too broad and overlaps with tasks.
- `Rules` sounds unnecessarily restrictive.
- `Guidelines` naturally accommodates coding conventions, formatting preferences, writing preferences, and other standards.

This gives you three clean categories:

**Tasks = What to do.**

**Guidelines = How to do it.**

**Templates = How to structure the result.**

I think that's a much better foundation for a small, maintainable collection.

---

# Let prompts evolving

Exactly. I think that's the right way to approach it.

A prompt becomes valuable through repeated successful use, not because it looks well designed in a Markdown file.

Over time, you'll discover:

- Which prompts consistently produce good results.
- Which need refinement after real-world use.
- Which prompts naturally combine into larger workflows.
- Which are redundant and can eventually be discarded.
- Which deserve automation.

And Feature Factory is already a good example of a prompt collection evolving into a workflow.

**Let actual usage determine the future architecture of your prompt library. Don't try to predict it in advance.**

For now, let the prompts prove their value. 🙂
