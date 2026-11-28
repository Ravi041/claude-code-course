# Lesson 14 · Skills and plugins

**Part:** Extend · **In the video:** 14:20 · **Facts as of:** 28 Nov 2026

## Overview

A skill is a folder of know-how: a `SKILL.md` plus any templates or scripts. At the start Claude reads only the name and description. The rest loads only when a task matches, so 50 skills cost almost nothing. Each skill also becomes a `/name` command.

A plugin bundles skills, agents, hooks and MCP servers into one install. It's how you share a whole team setup.

## Key ideas

- Skill locations: `~/.claude/skills/<name>/SKILL.md` (you), `.claude/skills/<name>/SKILL.md` (project), or inside a plugin.
- CLAUDE.md is always loaded. A skill loads when useful.
- Keep `SKILL.md` focused (under ~500 lines). Put long reference material in extra files the skill points to.
- Plugin layout: `.claude-plugin/plugin.json`, `skills/`, `agents/`, `hooks/hooks.json`, `.mcp.json`.
- A plugin can run code. Install from people you trust.

## Key commands

| Command | What it does |
|---|---|
| `/plugin marketplace add anthropics/claude-plugins-official` | add the official marketplace |
| `/plugin install commit-commands@claude-plugins-official` | install a plugin |
| `/plugin` | browse and manage |
| `/reload-plugins` | reload after changes |
| `claude --plugin-dir ./my-plugin` | test a local plugin |

## Exercises

1. Create `.claude/skills/release-notes/SKILL.md` with a name, a description that says when to use it, and steps. Ask "write release notes for the last 10 commits" and check it loaded.
2. Install one plugin from the official marketplace and try its commands.
3. Package your command, agent and hook from lessons 10–13 as a plugin folder and load it with `--plugin-dir`.

## Check yourself

- What does Claude read from a skill at startup?
- What can a plugin contain?

## Read more

- [Skills](https://code.claude.com/docs/en/skills)
- [Plugins](https://code.claude.com/docs/en/plugins)

---

← [13 · Subagents](13-subagents.md) · [Course outline](../README.md) · [15 · Headless mode and automation](15-headless-mode-and-automation.md) →
