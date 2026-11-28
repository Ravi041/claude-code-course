# Lesson 15 · Headless mode and automation

**Part:** Ship · **In the video:** 15:24 · **Facts as of:** 28 Nov 2026

## Overview

`claude -p` runs once, prints the answer, and exits. No chat. That makes it a building block for scripts, cron jobs and CI. In GitHub Actions, the Claude Code action can review every PR or fix an issue when someone mentions @claude. For your own agents, use the Agent SDK.

## Key ideas

- `--allowedTools` says exactly what it may do, so it never stops to ask. Note the space before `*` in rules like `Bash(git diff *)`.
- `--output-format text|json|stream-json`. With JSON you can add `--json-schema` for structured output.
- `--continue` or `--resume <id>` to pick up a session.
- Start read-only in CI. Give write access later.

## Key commands

| Command | What it does |
|---|---|
| `claude -p "summarize what changed in the last 5 commits"` | one-shot answer |
| `cat error.log \| claude -p "what is the root cause?"` | pipe input in |
| `claude -p "list all TODOs" --output-format json > todos.json` | machine-readable output |
| `claude -p "fix the lint errors" --allowedTools "Read,Edit,Bash(npm run lint)"` | allow tools without prompts |

## Exercises

1. Write a shell alias that pipes `git diff` into `claude -p` and asks for a commit message.
2. Add the GitHub Action below to a test repo (add `ANTHROPIC_API_KEY` as a secret) and mention @claude in an issue:
   
   ```yaml
   on:
     issue_comment:
       types: [created]
   jobs:
     claude:
       runs-on: ubuntu-latest
       steps:
         - uses: anthropics/claude-code-action@v1
           with:
             anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
   ```
3. Run `claude -p` with `--output-format json` and parse the result with `jq`.

## Check yourself

- What does `-p` change about how Claude runs?
- How do you stop a headless run from waiting for permission?

## Read more

- [Headless](https://code.claude.com/docs/en/headless)
- [GitHub Actions](https://code.claude.com/docs/en/github-actions)

---

← [14 · Skills and plugins](14-skills-and-plugins.md) · [Course outline](../README.md) · [16 · Build and deploy a project end to end](16-build-and-deploy.md) →
