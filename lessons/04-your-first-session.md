# Lesson 04 · Your first session

**Part:** Start · **In the video:** 3:56 · **Facts as of:** 28 Nov 2026

## Overview

Open the terminal inside your project and start Claude. Don't ask for changes yet. Ask questions. Let it read the code with you. It opens files on its own, you never paste code.

Then ask for a small change. Claude plans the edit and asks you before touching anything: yes, yes and don't ask again, or no. Then ask it to run the tests.

## Key ideas

- Start in the project root, so Claude sees the whole repo.
- Good first questions: "explain this project in 5 lines", "where do we check passwords?", "how does a request reach the database?"
- First change should be small and testable, like adding a health route.
- Read the diff Claude shows you before you say yes.

## Key commands

| Command | What it does |
|---|---|
| `Enter` | send |
| `Esc` | stop Claude mid-step |
| `Esc Esc` | rewind to an earlier point |
| `Shift+Tab` | switch permission mode |
| `@path/to/file` | point Claude at a file |
| `! npm test` | run a shell command yourself, output goes into the chat |

## Exercises

1. In a project you don't know well, ask 5 questions and write down what you learned in 10 minutes.
2. Ask for one small change (a route, a CLI flag, a log line). Approve it, then ask Claude to run the tests.
3. Start a change, press Esc halfway, and redirect it with a clearer ask.

## Check yourself

- Why ask questions before asking for changes?
- What are the three answers to a permission prompt?

## Read more

- [Quickstart](https://code.claude.com/docs/en/quickstart)

---

← [03 · Installation and setup](03-installation-and-setup.md) · [Course outline](../README.md) · [05 · Built-in slash commands](05-built-in-slash-commands.md) →
