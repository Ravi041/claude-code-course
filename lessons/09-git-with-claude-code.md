# Lesson 09 · Git with Claude Code

**Part:** Control · **In the video:** 9:10 · **Facts as of:** 28 Nov 2026

## Overview

Claude speaks git fluently. It can branch, commit with clear messages, push, and open a PR with the GitHub CLI. But you decide what ships: read the diff and the message, then merge.

Git is also your safety net. Commit before a big ask, then let it go wild.

## Key ideas

- Flow: branch → change → commit → push → pull request.
- `/rewind` (or Esc Esc) rolls code and chat back to a checkpoint. Checkpoints are not a replacement for git commits.
- Parallel work: git worktrees give each branch its own folder. Run one Claude per worktree.
- Install the GitHub CLI (`gh`) so Claude can open PRs and read issues.

## Key commands

| Command | What it does |
|---|---|
| `git worktree add ../app-search feature/search` | second folder on a new branch |
| `/diff` | see the changes |
| `/review` | ask for a code review |
| `/rewind` | go back to a checkpoint |

## Exercises

1. Ask Claude: "make a branch, commit this with a clear message, open a PR". Read the PR it opens.
2. Make a deliberate mess, then use `/rewind` to undo it.
3. Create a worktree and run two Claude sessions on two features at once.

## Check yourself

- What should you do before a big, risky ask?
- What do worktrees let you do?

## Read more

- [Common workflows](https://code.claude.com/docs/en/common-workflows)

---

← [08 · Managing context](08-managing-context.md) · [Course outline](../README.md) · [10 · Custom slash commands](10-custom-slash-commands.md) →
