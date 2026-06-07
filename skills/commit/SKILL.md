---
name: commit
description: Generate semantic commit messages in Conventional Commits format (no emojis) and execute commits. Use when the user says "/commit" or asks to commit changes.
---

# Commit Skill

Generates semantic commit messages following the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#specification) specification and executes Git commits. **No emojis are used.**

## Usage
- Trigger: `/commit` or explicit requests like "commit changes".
- Analyzes staged/unstaged changes and generates a commit message.
- Asks for confirmation before executing the commit.

## Workflow
1. Read Git status (`git status --porcelain`).
2. Generate a commit message based on changes:
   - **Type**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, etc.
   - **Scope** (optional): e.g., `(api)`, `(ui)`.
   - **Description**: Short imperative summary (e.g., "add user authentication").
   - **Body** (optional): Detailed explanation (if needed).
3. Show the message to the user for confirmation.
4. Execute `git commit -m "<message>"` if approved.

## Example Output
```
feat(api): add user authentication endpoint

- Implement JWT token validation
- Add /login and /register routes
```

## Tools Used
- `bash`: Run `git status`, `git diff`, `git commit`.
- `user_select`: Confirm the commit message.
