# Lesson 07 · CLAUDE.md and memory

**Part:** Control · **In the video:** 7:08 · **Facts as of:** 28 Nov 2026

## Overview

CLAUDE.md is a note Claude reads at the start of every session. Run `/init` and it writes a first version. Put in what you'd tell a new teammate on day one: how to run it, how to test it, the rules, the gotchas.

The trick: when Claude makes the same mistake twice, add one line.

## Key ideas

- Locations: `~/.claude/CLAUDE.md` (you, all projects), `./CLAUDE.md` or `./.claude/CLAUDE.md` (team, commit it), `./CLAUDE.local.md` (you, this project, git-ignore it), subfolder `CLAUDE.md` (loads when Claude works there). Companies can set a managed one.
- `@path/to/file` inside CLAUDE.md imports another file. Keeps the main file short.
- No CLAUDE.md but there's an `AGENTS.md`? Claude reads that.
- `.claude/rules/*.md` can hold rules that only apply to certain paths.
- Keep it short and true. Long, stale CLAUDE.md files hurt more than they help.

## Key commands

| Command | What it does |
|---|---|
| `/init` | generate CLAUDE.md from your repo |
| `/memory` | open and edit memory files |

## Starter CLAUDE.md

```markdown
# shop-api

## Commands
- npm run dev   (start)
- npm test      (all tests)
- npm run lint

## Rules
- TypeScript strict, no `any`
- Never edit migrations by hand
- Small commits, clear messages

See @docs/api.md for routes
```

## Exercises

1. Run `/init` in a real project. Delete anything that isn't true or useful. Get it under 40 lines.
2. Add a `## Commands` section with the exact dev, test and lint commands.
3. Next time Claude repeats a mistake, add one rule line and test it in a fresh session.

## Check yourself

- Which CLAUDE.md should you commit to git?
- How do you pull another file into CLAUDE.md?

## Read more

- [Memory](https://code.claude.com/docs/en/memory)

---

← [06 · Permission modes and settings](06-permission-modes-and-settings.md) · [Course outline](../README.md) · [08 · Managing context](08-managing-context.md) →
