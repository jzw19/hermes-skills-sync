---
name: conventional-commit-guard
description: "Use when you want to enforce conventional commit messages and require explicit permission before any git commit or push operation."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [git, commit, conventional-commits, permission, safety, workflow]
    related_skills: [requesting-code-review, after-decision-review, plan]
---

# Conventional Commit Guard

## Overview
This skill ensures that all git commit messages follow the Conventional Commits specification (https://www.conventionalcommits.org) and requires explicit, session-scoped permission before any commit or push operation is performed. It does not persist permission across sessions—each session requires fresh approval.

## When to Use
- Before running `git commit` or `git push` in any repository.
- When you want to maintain a clean, standardized commit history.
- As a safety net to prevent accidental or unintended commits/pushes.
- When working with automated agents that may attempt to modify git state.

**Skip for:** 
- Bare repository initialization or configuration changes where no commits are intended.
- When you explicitly disable the guard for a specific operation (by not invoking this skill).

## How to Use

Follow this procedure **every time** you intend to commit or push changes:

### 1. Stage Your Changes
```bash
git add <files>   # or git add -A to stage all
```

### 2. Generate a Conventional Commit Message
The skill will help you craft a message that conforms to:
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types** (choose one):
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Formatting, missing semi-colons, etc. (no code change)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `perf`: A performance improvement
- `test`: Adding or correcting tests
- `chore`: Changes to build process or auxiliary tools/libraries
- `revert`: Reverts a previous commit

**Examples:**
- `feat(auth): add OAuth2 login flow`
- `fix(api): handle null user ID in endpoint`
- `docs(readme): clarify installation steps`
- `refactor(core): simplify user service logic`

You can either:
- Manually write the message following the format, or
- Use the helper prompt below to generate a draft:

```
Please suggest a conventional commit message for these changes:
[PASTE YOUR GIT DIFF OR DESCRIBE CHANGES HERE]
```

The agent will propose a message. Review it carefully.

### 3. Request Explicit Permission
Before any git operation, the agent **must** show you the exact commit message it intends to use and ask for your confirmation.

You will see something like:
```
Proposed commit message:
feat(api): add user profile endpoint

Do you approve this commit and any associated push? (yes/no)
```

**You must respond with "yes" (or equivalent explicit approval) for the operation to proceed.** Any other response will abort the git command.

### 4. Execute the Command
If you approve, the agent will run:
```bash
git commit -m "<approved message>"
```
and, if pushing is intended:
```bash
git push   # or git push <remote> <branch>
```

If you do not approve, the agent will abort and wait for further instructions.

### 5. Permission Scope
- Permission granted in this step applies **only to the immediate commit/push operation** being approved.
- It does **not** carry over to subsequent commits, even in the same session.
- It does **not** persist to parallel sessions (e.g., sub-agents spawned via `delegate_task`) or future sessions.
- Each commit/push requires a fresh approval cycle.

## Configuration
- No configuration required. The skill relies on the agent's ability to read/write files and run git commands via the terminal tool.
- Works in any git repository on any platform (Linux, macOS, Windows).

## Common Pitfalls
- **Skipping the permission step**: Always wait for the agent to show the commit message and ask for approval. Do not assume prior consent.
- **Using non-conventional messages**: If you manually override the message, ensure it still follows the `<type>: <description>` format (or scoped variant). The agent will gently remind you if it detects a violation.
- **Assuming permission persists**: Remember that approval is strictly per-operation and per-session. A "yes" for one commit does not authorize another.
- **Forgetting to stage changes**: The guard only operates on staged changes. Run `git add` first.
- **Mixing with other automation**: If you have other scripts that run `git commit`/`push`, invoke this skill before them or integrate its logic.

## Verification Checklist (for the skill itself)
- [ ] The skill can be loaded without error via `/skill conventional-commit-guard`.
- [ ] When invoked, it prompts the user to stage changes (if not already done).
- [ ] It helps generate or review a conventional commit message.
- [ ] It always presents the exact commit message and requires explicit user approval before proceeding.
- [ ] It correctly handles user approval ("yes") and rejection (any other input).
- [ ] After approval, it executes the git commit and/or push as intended.
- [ ] It does not retain approval across multiple invocations in the same session.
- [ ] It works in a test git repository with sample changes.

## User Preference Context
This skill was shaped by explicit user preferences demonstrated during its creation. See `references/user-preference-context.md` for details on how user requirements for explicit permissions, conventional commits, and session-scoped approvals influenced this skill's design.

---
*Tip: For convenience, you can alias this skill to a slash command or integrate it into your workflow via a personal alias, but the core approval step must remain manual to satisfy the session-scoped permission requirement.*