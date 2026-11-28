# Lesson 08 · Managing context

**Part:** Control · **In the video:** 8:10 · **Facts as of:** 28 Nov 2026

## Overview

Context is Claude's working memory. Everything goes in the same window: your rules, every file it reads, every command output, and the whole chat. When it fills up, Claude gets sloppy: it forgets early details, repeats itself, redoes work.

## Key ideas

- Long logs and huge files eat space fastest. Point at the exact file with `@` instead of "search the repo".
- One task per session. `/clear` between tasks.
- `/compact keep the auth bug` summarizes and keeps what you name.
- Subagents do side work in their own window and send back a summary (lesson 13).

## Key commands

| Command | What it does |
|---|---|
| `/context` | see what's using space |
| `/compact [focus]` | summarize and continue |
| `/clear` | start fresh |
| `/resume` | come back to a session |
| `claude --continue` | continue the last session from the shell |

## Exercises

1. Run `/context` before and after asking Claude to read a big log. Note the jump.
2. On a long task, run `/compact` with a focus line and check Claude still knows the key facts.
3. For one week, `/clear` between every unrelated task. Notice the quality difference.

## Check yourself

- Name three things that fill the context window.
- What are signs the window is too full?

## Read more

- [Context management](https://code.claude.com/docs/en/context-window)

---

← [07 · CLAUDE.md and memory](07-claude-md-and-memory.md) · [Course outline](../README.md) · [09 · Git with Claude Code](09-git-with-claude-code.md) →
