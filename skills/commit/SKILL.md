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
1. Inspect the working tree:
   - `git status --porcelain` — what changed.
   - `git diff --staged` (and `git diff` for unstaged) — the actual content.
   - If nothing is staged yet, stage the relevant changes first (`git add <paths>`;
     ask the user before a blanket `git add -A` if the set is ambiguous).
2. Generate a commit message based on the changes:
   - **Type**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, etc.
   - **Scope** (optional): e.g., `(api)`, `(ui)`.
   - **Description**: Short imperative summary (e.g., "add user authentication").
   - **Body** (optional): Detailed explanation, one bullet per change, if needed.
3. Show the message to the user and ask for confirmation.
4. On approval, commit **via a message file** — never inline (see the rule below):
   - Write the full message (subject, blank line, then body) to `.git/PI_COMMIT_MSG`
     using your file-writing tool.
   - Run `git commit -F .git/PI_COMMIT_MSG`.
   - That single `-F` invocation is the entire commit step.
5. Confirm the result with `git log -1 --stat`.

## Committing: always use `-F`, never a multi-line `-m`

**Do NOT run `git commit -m "<message>"` for a message that has a body or any
newline.** Passing a multi-line message inline is unreliable: many models
(especially smaller / local ones) drop everything after the first newline, so
the shell receives a bare `git commit -m` and Git aborts with

```
error: switch `m' requires a value
```

The agent then re-issues the identical broken command and loops forever. Writing
the message to a file and committing with `git commit -F <file>` removes all
shell-quoting and newline handling from the equation, and behaves identically
across every model.

Correct (robust everywhere):

```bash
# message already written to .git/PI_COMMIT_MSG by the file-writing tool
git commit -F .git/PI_COMMIT_MSG
```

Wrong (fragile — loops on weaker models):

```bash
git commit -m "feat(api): add auth

- token validation"
```

`.git/PI_COMMIT_MSG` lives inside `.git/`, so it is never tracked and needs no
cleanup, and the sandbox's read-write workdir already covers it.

## Example message (the content written to the file)
```
feat(api): add user authentication endpoint

- Implement JWT token validation
- Add /login and /register routes
```

## Tools Used
- file-write / editor: write the commit message to `.git/PI_COMMIT_MSG`.
- `bash`: run `git status`, `git diff`, `git add`, `git commit -F`, `git log`.
- confirmation prompt (`user_select` / ask-user-question): confirm the message
  before committing.
