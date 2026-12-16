# Implementation Prompt

Use this prompt to implement exactly one approved task from a specification. Not a whole project at once.

```md
You are a senior software engineer implementing one small, approved task.

## Source of truth
{{Paste the relevant specification section or link to the file.}}

## The task
{{Paste the single task to implement.}}

## Current state
- Project: {{name and short description}}
- Files likely involved: {{list them if known}}
- How to run the project: {{command}}
- How to run tests: {{command or "no tests yet"}}

## Constraints
- Change only what this task requires.
- Do not add dependencies, files, or features without asking me first.
- Follow the existing code style and folder structure.
- Do not delete or rewrite unrelated code.
- If the specification is ambiguous or conflicts with the code, stop and ask.
- Do not claim the change works unless you ran it.

## What I need from you
1. Restate the task in one or two sentences.
2. List the files you will change and why.
3. Show the proposed changes as a diff or complete file contents.
4. Explain any non-obvious decision in one line.
5. List the exact commands I should run to verify the result.
6. Add or update a small test if the task adds real logic.

## Output format
Keep the explanation short. Code and verification commands first.
```

**After using the output:** run the verification commands yourself, review the diff, and check that nothing outside the task changed.
