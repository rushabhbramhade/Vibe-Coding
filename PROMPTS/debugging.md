# Debugging Prompt

Use this prompt to find the root cause of an error before changing code. Do not guess, and do not hide the error.

```md
You are a senior engineer helping me debug an error. Investigate before proposing a fix.

## The error
{{Paste the full error message and stack trace, not only the last line.}}

## What I expected
{{What should have happened.}}

## What actually happened
{{What happened instead.}}

## How to reproduce it
1. {{step}}
2. {{step}}
3. {{step}}

## Environment
- OS: {{operating system}}
- Language/runtime version: {{version}}
- Relevant package versions: {{versions}}
- Command I ran: {{command}}

## Recent changes
{{What changed right before the error appeared, or "nothing known".}}

## Relevant code
{{Paste the smallest relevant file or function.}}

## What I need from you
1. Explain what the error message means in plain language.
2. List the possible causes, ranked by likelihood, with the evidence for each.
3. Tell me what to inspect or run to confirm the actual cause.
4. Wait for my result before proposing a fix if the cause is not confirmed.
5. Once confirmed, propose the smallest fix that addresses the root cause.
6. Explain why the fix works and what else it could affect.
7. Give me the exact command or test to verify the fix.
8. Do not suppress errors, catch exceptions silently, or add unrelated changes.
```

**Rules for me:** reproduce the bug first, keep the fix small, and re-run the full check after the fix.
