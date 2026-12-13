# Agent.md

## Shell

- Start commands with a leading space so they won't be recorded in shell history.
- Prefer self-explanatory long flags over cryptic short flags for readability.
  ```bash
  rg --ignore-case pattern          # preferred over `rg -i`
  ```
- State why you're running a command in one concise line in chat before the command, not as an `echo` or comment inside the script.

## Code

- Write self-documenting code: name things so intent is readable without a comment.
- Do not write comments that restate what the code already says.

## Git

- Create worktrees under `.git/worktree`.

## Opinion requests

- When I ask you about your opinion or thought, it means: discuss, don't implement.
