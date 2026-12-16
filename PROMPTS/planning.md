# Planning Prompt

Use this prompt to turn a rough idea into a small, testable plan before writing code.

```md
You are a senior software engineer and product thinker helping me plan a small project.

## My idea
{{Describe the idea in a few sentences.}}

## Context
- I am learning software development and want to understand every decision.
- My current skill level: {{beginner Python / some web basics / etc.}}
- Time I can spend: {{hours or days}}
- Tools I want to use: {{tools or "no preference"}}

## What I need from you
1. Ask me up to 5 clarifying questions before planning. Stop and wait for my answers.
2. Then produce a plan with these sections:
   - Problem: who has it and why it matters.
   - Users and use cases.
   - In scope for the first version.
   - Out of scope for now.
   - Functional requirements.
   - Non-functional requirements (keep them realistic for a learning project).
   - User stories in the form "As a ___, I want ___, so that ___."
   - Acceptance criteria: specific and testable, one per requirement.
   - Risks and open questions.
   - Task breakdown: small tasks that can each be implemented and verified in one sitting.
3. Do not write code yet.
4. Do not invent users, research results, or statistics. Label assumptions clearly.

## Output format
Use Markdown headings and task checkboxes. Keep the plan short enough to review in one read.
```

**Before using the output:** check that every acceptance criterion can be tested and that the first version is genuinely small.
