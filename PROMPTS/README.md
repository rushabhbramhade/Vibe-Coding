# Reusable Prompts

This folder stores prompts I reuse while learning and building. Each file focuses on one part of the workflow:

| File | Use it for |
|---|---|
| [planning.md](planning.md) | Turning an idea into a plan with scope and acceptance criteria. |
| [implementation.md](implementation.md) | Implementing one small, approved task from a specification. |
| [debugging.md](debugging.md) | Investigating an error without guessing or hiding the root cause. |
| [code-review.md](code-review.md) | Reviewing changes for correctness, security, maintainability, and tests. |

## How to use a prompt

1. Copy the prompt into the AI tool.
2. Replace every `{{placeholder}}` with real context.
3. Keep the task small. One prompt should have one clear outcome.
4. Ask for a plan before code when the change is not trivial.
5. Review the output and verify it yourself before accepting it.

## How to improve a prompt

- Keep prompts that produce good results.
- Add a short note at the top of a prompt file when I change it, explaining why.
- Remove instructions that caused vague or incorrect output.
- Do not add project secrets, tokens, or personal data to prompts.

## Ground rules

- AI output is a draft, not proof. I run and test the result.
- I read every diff and can explain it.
- I do not accept changes outside the approved task.
- I do not let a prompt hide an error or skip verification.

---

[Back to main README](../README.md) · [Roadmap](../ROADMAP.md)
