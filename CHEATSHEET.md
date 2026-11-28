# Claude Code cheat sheet

Facts as of 28 Nov 2026. Check https://code.claude.com/docs for the latest.

## Install and update

| Command | What it does |
|---|---|
| `curl -fsSL https://claude.ai/install.sh \| bash` | install (macOS, Linux, WSL) |
| `irm https://claude.ai/install.ps1 \| iex` | install (Windows PowerShell) |
| `brew install --cask claude-code` | install with Homebrew |
| `winget install Anthropic.ClaudeCode` | install with WinGet |
| `claude --version` | check version |
| `claude doctor` | diagnose install and settings |
| `claude update` | update now |

## Start

| Command | What it does |
|---|---|
| `claude` | interactive session in this folder |
| `claude "question"` | start with a first prompt |
| `claude --continue` | continue the last session |
| `claude --resume` | pick a session to resume |
| `claude --permission-mode plan` | start in plan mode |
| `claude -p "prompt"` | headless: run once, print, exit |

## Keys

| Key | What it does |
|---|---|
| `Esc` | stop Claude |
| `Esc Esc` | rewind |
| `Shift+Tab` | cycle permission modes |
| `@path` | mention a file |
| `! cmd` | run a shell command yourself |

## Slash commands you'll use most

`/init` · `/clear` · `/compact [focus]` · `/context` · `/model` · `/resume` · `/rewind` · `/permissions` · `/memory` · `/usage` · `/config` · `/doctor` · `/mcp` · `/hooks` · `/plugin` · `/review` · `/diff`

## Where things live

| Thing | Personal (all projects) | Project (commit it) |
|---|---|---|
| Memory | `~/.claude/CLAUDE.md` | `./CLAUDE.md` (and `./CLAUDE.local.md`, git-ignored) |
| Settings | `~/.claude/settings.json` | `.claude/settings.json` (and `.claude/settings.local.json`) |
| Commands | `~/.claude/commands/` | `.claude/commands/` |
| Skills | `~/.claude/skills/<name>/SKILL.md` | `.claude/skills/<name>/SKILL.md` |
| Subagents | `~/.claude/agents/` | `.claude/agents/` |
| MCP servers | `--scope user` | `.mcp.json` (`--scope project`) |

## Permission modes

`default` (Manual) · `acceptEdits` · `plan` · `auto` · `dontAsk` · `bypassPermissions`. Deny rules always win.

## MCP

```bash
claude mcp add --transport http <name> <url>
claude mcp add --transport stdio <name> -- <command> [args...]
claude mcp list
claude mcp remove <name>
```

## Headless

```bash
claude -p "summarize the last 5 commits"
cat error.log | claude -p "root cause?"
claude -p "list TODOs" --output-format json
claude -p "fix lint" --allowedTools "Read,Edit,Bash(npm run lint)"
```
