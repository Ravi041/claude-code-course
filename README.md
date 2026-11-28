# Claude Code course

A free, plain-words course on Claude Code, from zero to shipping real projects.
17 short lessons. Each one has an overview, the key commands, exercises and a few questions to check yourself.

This repo is the written course. The video (about 19 minutes, one scene per lesson) is published separately, so there are no video files here.

> Facts (install commands, plans, prices, features) are as of **28 Nov 2026**. Claude Code moves fast. If something here disagrees with the [official docs](https://code.claude.com/docs), trust the docs.

## Who it's for

- You can use a terminal and git at a basic level.
- You've never used Claude Code, or you use it but only as "chat in a terminal".
- You want the full picture: setup, daily use, customizing it for a team, and automating it.

## How to use it

1. Watch the video once, start to finish.
2. Then go lesson by lesson here and **do the exercises in a real project**. Reading alone won't stick.
3. Keep [CHEATSHEET.md](CHEATSHEET.md) open while you work.

## Course outline

| # | Lesson | Part | Video |
|---|--------|------|-------|
| 01 | [What is Claude Code](lessons/01-what-is-claude-code.md) | Start | 0:48 |
| 02 | [Plans and where it runs](lessons/02-plans-and-where-it-runs.md) | Start | 1:48 |
| 03 | [Installation and setup](lessons/03-installation-and-setup.md) | Start | 2:52 |
| 04 | [Your first session](lessons/04-your-first-session.md) | Start | 3:56 |
| 05 | [Built-in slash commands](lessons/05-built-in-slash-commands.md) | Start | 5:02 |
| 06 | [Permission modes and settings](lessons/06-permission-modes-and-settings.md) | Control | 6:04 |
| 07 | [CLAUDE.md and memory](lessons/07-claude-md-and-memory.md) | Control | 7:08 |
| 08 | [Managing context](lessons/08-managing-context.md) | Control | 8:10 |
| 09 | [Git with Claude Code](lessons/09-git-with-claude-code.md) | Control | 9:10 |
| 10 | [Custom slash commands](lessons/10-custom-slash-commands.md) | Extend | 10:12 |
| 11 | [Hooks](lessons/11-hooks.md) | Extend | 11:12 |
| 12 | [MCP servers](lessons/12-mcp-servers.md) | Extend | 12:16 |
| 13 | [Subagents](lessons/13-subagents.md) | Extend | 13:18 |
| 14 | [Skills and plugins](lessons/14-skills-and-plugins.md) | Extend | 14:20 |
| 15 | [Headless mode and automation](lessons/15-headless-mode-and-automation.md) | Ship | 15:24 |
| 16 | [Build and deploy a project end to end](lessons/16-build-and-deploy.md) | Ship | 16:26 |
| 17 | [Workflows and best practices](lessons/17-workflows-and-best-practices.md) | Ship | 17:38 |

### The four parts

- **Start (1–5):** what it is, plans and where it runs, install, your first session, built-in slash commands.
- **Control (6–9):** permission modes and settings, CLAUDE.md and memory, managing context, git.
- **Extend (10–14):** custom slash commands, hooks, MCP servers, subagents, skills and plugins.
- **Ship (15–17):** headless mode and CI, building and deploying a project end to end, workflows and habits.

## What you need

- A Claude **Pro, Max, Team or Enterprise** plan, or a Claude Console account with an API key. The free plan doesn't include Claude Code.
- macOS 13+, Windows 10+, or a recent Linux (Ubuntu 20.04+, Debian 10+, Alpine 3.19+). 4 GB+ RAM.
- git, and ideally the GitHub CLI (`gh`).
- A real project to practise on. Any language.

## Quick start

```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex

cd your-project
claude          # log in the first time, then start asking
```

## Final project

By the end of lesson 16 you'll have built and deployed a small habit-tracker app with Claude Code, with:
a CLAUDE.md, tests, a custom slash command, one hook, one subagent, a Dockerfile and a CI workflow.

## License

Course text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Share and adapt with credit.
Claude and Claude Code are products of Anthropic. This is an independent course, not official Anthropic material.
