# Lesson 11 · Hooks

**Part:** Extend · **In the video:** 11:12 · **Facts as of:** 28 Nov 2026

## Overview

Hooks are scripts that run at fixed moments, every single time. A prompt is a suggestion, Claude might forget it. A hook is code, it always runs.

## Key ideas

- Main events: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Notification`, `Stop`, `SubagentStop`, `PreCompact`, `SessionEnd`. There are 30+ in total.
- Config shape: event → matcher groups → handlers. Handler types include `command`, `http`, `prompt` and `agent`.
- The hook gets JSON on stdin (tool name, inputs like `tool_input.file_path`).
- Exit 0 = fine. Exit 2 from `PreToolUse` blocks the action and stderr is shown to Claude. Other codes don't block.
- Hooks live in settings files, plugins, and skill/agent frontmatter. `/hooks` shows them.

## Key commands

| Command | What it does |
|---|---|
| `/hooks` | see configured hooks |

## Exercises

1. Add an auto-format hook to `.claude/settings.json`:
   
   ```json
   {
     "hooks": {
       "PostToolUse": [{
         "matcher": "Edit|Write",
         "hooks": [{
           "type": "command",
           "command": "jq -r .tool_input.file_path | xargs npx prettier -w"
         }]
       }]
     }
   }
   ```
2. Write a `PreToolUse` hook that exits 2 when the file path contains `.env`. Ask Claude to edit `.env` and watch it get blocked.
3. Add a `Notification` or `Stop` hook that plays a sound or sends you a message.

## Check yourself

- Why use a hook instead of a line in CLAUDE.md?
- Which exit code blocks a tool call?

## Read more

- [Hooks](https://code.claude.com/docs/en/hooks)

---

← [10 · Custom slash commands](10-custom-slash-commands.md) · [Course outline](../README.md) · [12 · MCP servers](12-mcp-servers.md) →
