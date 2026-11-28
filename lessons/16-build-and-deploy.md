# Lesson 16 · Build and deploy a project end to end

**Part:** Ship · **In the video:** 16:26 · **Facts as of:** 28 Nov 2026

## Overview

From an empty folder to a live app. Plan first, read the plan, push back. Let it build in small steps and run the tests itself. `/init` at the end so next time it remembers. Then add a Dockerfile and CI, open a PR, wait for green, and deploy. You approve the deploy, not Claude.

## Key ideas

- Plan mode first. A wrong plan is cheap to fix. Wrong code is not.
- Ask for tests early so Claude can check its own work.
- Any host works (Fly.io, Vercel, Render, AWS...). Tell it which one and keep the deploy command behind a permission prompt.
- Read the diff before anything goes live.

## Key commands

| Command | What it does |
|---|---|
| `mkdir habit-tracker && cd habit-tracker && git init` | new project |
| `claude --permission-mode plan` | start in plan mode |
| `/init` | write CLAUDE.md once the project exists |

## Exercises

1. Build the habit tracker: "build a small habit tracker web app: add habits, tick days, save to SQLite, with tests. Plan first."
2. Ask for a Dockerfile and a CI workflow that runs the tests. Push and open a PR.
3. Deploy to a free tier host of your choice. Keep the deploy command out of your allow list so it always asks.

## Check yourself

- Why plan before building?
- Who approves the deploy?

## Read more

- [Common workflows](https://code.claude.com/docs/en/common-workflows)

---

← [15 · Headless mode and automation](15-headless-mode-and-automation.md) · [Course outline](../README.md) · [17 · Workflows and best practices](17-workflows-and-best-practices.md) →
