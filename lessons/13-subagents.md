# Lesson 13 · Subagents

**Part:** Extend · **In the video:** 13:18 · **Facts as of:** 28 Nov 2026

## Overview

Subagents are helpers with their own context window, own instructions and own tools. Main Claude hands off a job, the subagent does the messy part, and sends back a short summary. Your main chat stays clean.

## Key ideas

- Built in: `Explore` (read-only search), `Plan` (read-only planning), `general-purpose`.
- Your own: a markdown file with YAML frontmatter in `.claude/agents/` (project) or `~/.claude/agents/` (you).
- Required: `name`, `description`. Optional: `tools`, `model` (sonnet, opus, haiku, fable, inherit...), `permissionMode`, `skills`, `mcpServers`, `hooks`, and more.
- The description is the key line. Claude reads it to decide when to call the agent.

## Key commands

| Command | What it does |
|---|---|
| `/agents` | reminder of where agents live (or just ask Claude to make one) |
| `> use the code-reviewer agent on my last commit` | call one by name |

## Exercises

1. Create `.claude/agents/code-reviewer.md`:
   
   ```markdown
   ---
   name: code-reviewer
   description: Reviews diffs for bugs and security. Use right after code changes.
   tools: Read, Glob, Grep
   model: sonnet
   ---
   You are a strict senior reviewer.
   List real bugs first, then risks.
   Skip style nits.
   ```
2. Ask Claude to review your last commit with it.
3. Ask a question that needs reading many files and say "use a subagent". Compare `/context` with and without.

## Check yourself

- Why does a subagent keep your main context clean?
- Which frontmatter field decides when Claude calls the agent?

## Read more

- [Subagents](https://code.claude.com/docs/en/sub-agents)

---

← [12 · MCP servers](12-mcp-servers.md) · [Course outline](../README.md) · [14 · Skills and plugins](14-skills-and-plugins.md) →
