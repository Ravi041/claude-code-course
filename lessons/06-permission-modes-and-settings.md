# Lesson 06 · Permission modes and settings

**Part:** Control · **In the video:** 6:04 · **Facts as of:** 28 Nov 2026

## Overview

Permission modes decide how much Claude can do without asking. Settings files let you allow the boring stuff (so it stops asking) and deny the scary stuff (so it never can).

## Key ideas

- Modes: `default` (shown as Manual, asks before edits and commands), `acceptEdits` (edits files freely, still asks for commands), `plan` (read-only, writes a plan first), `auto` (decides on its own with safety checks, where available), `bypassPermissions` (asks nothing, sandbox only). `dontAsk` exists for scripted runs.
- Shift+Tab cycles modes in a session. Start with a mode: `claude --permission-mode plan`.
- Settings files: `~/.claude/settings.json` (you, every project), `.claude/settings.json` (team, commit it), `.claude/settings.local.json` (you, this project, git-ignored). Plus managed settings for companies.
- Deny rules always win, even in bypass mode.

## Key commands

| Command | What it does |
|---|---|
| `Shift+Tab` | cycle permission modes |
| `claude --permission-mode plan` | start in plan mode |
| `/permissions` | view and edit allow/deny rules |

## Exercises

1. Add this to `.claude/settings.json` in a test repo and see that Claude no longer asks before `npm test`:
   
   ```json
   {
     "permissions": {
       "allow": ["Bash(npm test)", "Bash(git diff *)"],
       "deny": ["Read(./.env)", "Bash(git push *)"]
     }
   }
   ```
2. Ask Claude to read `.env`. Confirm it's blocked.
3. Do one medium task fully in plan mode: read the plan, change one step, then let it build.

## Check yourself

- Which mode is read-only?
- You allowed `Bash(*)` but denied `Bash(git push *)`. Can Claude push?

## Read more

- [Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Settings](https://code.claude.com/docs/en/settings)

---

← [05 · Built-in slash commands](05-built-in-slash-commands.md) · [Course outline](../README.md) · [07 · CLAUDE.md and memory](07-claude-md-and-memory.md) →
