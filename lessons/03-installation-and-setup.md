# Lesson 03 · Installation and setup

**Part:** Start · **In the video:** 2:52 · **Facts as of:** 28 Nov 2026

## Overview

One line installs it. The native installer updates itself in the background. Homebrew and WinGet installs don't auto-update, so upgrade those yourself.

Then go into a project folder and type `claude`. The first time, a browser opens to log in. If something is off, `claude doctor` tells you what.

## Key ideas

- Needs: macOS 13+, Windows 10 1809+ (or Server 2019+), Ubuntu 20.04+, Debian 10+ or Alpine 3.19+. 4 GB+ RAM, internet, a supported country.
- Log in with Pro, Max, Team, Enterprise, or a Console account (API key). The free plan does not include Claude Code.
- On native Windows, install Git for Windows so Claude can use Bash. Or use WSL.
- npm install still exists (`npm install -g @anthropic-ai/claude-code`, Node 22+), but the native installer is the recommended path. Never use `sudo npm install -g`.

## Key commands

| Command | What it does |
|---|---|
| `curl -fsSL https://claude.ai/install.sh \| bash` | install on macOS, Linux, WSL |
| `irm https://claude.ai/install.ps1 \| iex` | install on Windows PowerShell |
| `brew install --cask claude-code` | install with Homebrew (no auto-update) |
| `winget install Anthropic.ClaudeCode` | install with WinGet (no auto-update) |
| `claude --version` | check it's installed |
| `claude doctor` | check install health and settings |
| `claude update` | update now |

## Exercises

1. Install Claude Code and run `claude --version`.
2. Run `claude` inside a real project and log in.
3. Run `claude doctor` and read every line of output. Fix any warning it shows.

## Check yourself

- Which install methods update themselves?
- What's the first command to run when something feels broken?

## Read more

- [Setup](https://code.claude.com/docs/en/setup)

---

← [02 · Plans and where it runs](02-plans-and-where-it-runs.md) · [Course outline](../README.md) · [04 · Your first session](04-your-first-session.md) →
