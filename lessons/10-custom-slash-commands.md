# Lesson 10 · Custom slash commands

**Part:** Extend · **In the video:** 10:12 · **Facts as of:** 28 Nov 2026

## Overview

Typed the same prompt three times? Make it a command. It's a markdown file: the file name is the command name, `$ARGUMENTS` is whatever you type after it.

The newer home for this is a skill (`.claude/skills/<name>/SKILL.md`), which also creates `/name` and can bundle scripts. Both work.

## Key ideas

- Project commands: `.claude/commands/` (commit them, the team gets them).
- Personal commands: `~/.claude/commands/`.
- Frontmatter: `description`, `argument-hint`, and more (like `allowed-tools`, `model`).
- Good starters: `/fix-issue`, `/review-pr`, `/write-tests`, `/release-notes`.

## Key commands

| Command | What it does |
|---|---|
| `/fix-issue 123` | run your custom command with an argument |

## Exercises

1. Create `.claude/commands/fix-issue.md`:
   
   ```markdown
   ---
   description: Fix a GitHub issue by number
   argument-hint: [issue-number]
   ---
   Read issue #$ARGUMENTS with `gh issue view`.
   Find the cause. Fix it. Add a test.
   Run the tests until they pass.
   Commit with the message "Fix #$ARGUMENTS".
   ```
2. Run it on a real issue.
3. Write one more command for something you do weekly.

## Check yourself

- Where do shared project commands live?
- What does `$ARGUMENTS` hold?

## Read more

- [Skills (includes custom commands)](https://code.claude.com/docs/en/skills)

---

← [09 · Git with Claude Code](09-git-with-claude-code.md) · [Course outline](../README.md) · [11 · Hooks](11-hooks.md) →
