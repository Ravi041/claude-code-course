# Lesson 12 · MCP servers

**Part:** Extend · **In the video:** 12:16 · **Facts as of:** 28 Nov 2026

## Overview

MCP (Model Context Protocol) is a standard plug. An MCP server wraps a tool (GitHub, Notion, a database, Sentry, a browser) and Claude gets new abilities: read tickets, query data, check errors, without you copying anything over.

## Key ideas

- Remote servers use `--transport http`. Local servers run a command (stdio). SSE is deprecated.
- Scopes: `local` (default, just you, this project), `project` (`.mcp.json` in the repo, shared), `user` (just you, all projects). Set with `--scope`.
- `/mcp` inside Claude shows status and handles OAuth logins.
- Only add servers you trust. They see what you send them.

## Key commands

| Command | What it does |
|---|---|
| `claude mcp add --transport http notion https://mcp.notion.com/mcp` | add a remote server |
| `claude mcp add --transport stdio airtable -- npx -y airtable-mcp-server` | add a local server (add --env KEY=value if needed) |
| `claude mcp list` | list servers |
| `claude mcp get <name>` | details for one server |
| `claude mcp remove <name>` | remove one |
| `/mcp` | status and login |

## Exercises

1. Add one MCP server you'd actually use (GitHub, Notion, Linear, Sentry, a DB).
2. Ask a question that needs it, e.g. "what are the 3 newest Sentry errors and where in our code do they come from?"
3. Add a server with `--scope project` and look at the `.mcp.json` it creates.

## Check yourself

- What does MCP give Claude?
- Which scope do you use to share a server with your team?

## Read more

- [MCP](https://code.claude.com/docs/en/mcp)

---

← [11 · Hooks](11-hooks.md) · [Course outline](../README.md) · [13 · Subagents](13-subagents.md) →
