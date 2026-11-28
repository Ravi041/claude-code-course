# Lesson 01 · What is Claude Code

**Part:** Start · **In the video:** 0:48 · **Facts as of:** 28 Nov 2026

## Overview

A chatbot gives you text. Then you copy it, paste it, run it and fix what breaks. You do the work.

Claude Code is an agent. You give it a goal. It reads your files, edits them, runs commands, checks the result and keeps going until the job is done. It works inside your real project, in your terminal (or your editor, the desktop app, the web, your phone).

You stay the boss. By default it asks before it edits a file or runs a command.

## Key ideas

- Chatbot = answers. Agent = actions in a loop: goal → read → edit/run → check → repeat.
- It sees your actual repo. You don't paste code into it.
- It can read and search code, edit many files, run tests and builds, use git, write docs, and talk to other tools through MCP.
- It's not autocomplete. Think of it as a fast teammate that needs clear asks and a review.

## Key commands

| Command | What it does |
|---|---|
| `claude` | start an interactive session in the current folder |
| `claude "why is the login test failing?"` | start a session with a first prompt |

## Exercises

1. Write down 3 tasks from your last week that took you more than 30 minutes. Mark which ones are "read and understand", "change code", or "run and check". Those are your first Claude Code tasks.
2. Watch the lesson 1 hands-on scene again and list every tool call Claude made (Read, Bash, Update). Notice it ran the test **before** and **after** the fix.

## Check yourself

- What is the difference between a chatbot and an agent, in one sentence?
- Who approves edits and commands by default?

## Read more

- [Overview](https://code.claude.com/docs/en/overview)

---

[Course outline](../README.md) · [02 · Plans and where it runs](02-plans-and-where-it-runs.md) →
