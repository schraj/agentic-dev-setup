# <Project name>

<One or two sentences: what this system does and who uses it.>

The global working agreement in `~/.claude/CLAUDE.md` says how to work. This file says how this
repository works. Keep it short: rules and pointers, not explanations. Explanations go in
`knowledge/`.

## Commands

| Task | Command |
|---|---|
| Install dependencies | `<command>` |
| Build | `<command>` |
| Run all tests | `<command>` |
| Run one test | `<command>` |
| Lint and format | `<command>` |
| Run locally | `<command>` |

## Layout

| Path | What lives there |
|---|---|
| `<src/>` | <what> |
| `<tests/>` | <what> |
| `knowledge/` | What search cannot find: why things are the way they are. Start at `knowledge/README.md` |
| `tasks/` | `todo.md` (the current plan) and `lessons.md` (rules from past corrections) |

## Before you start a task

1. Read `knowledge/README.md` and open the documents that match the task.
2. Search the code with the terms those documents give you.
3. Treat the knowledge base as a map: check the code or the live system before acting on it.

## Conventions

- <Language, framework and style rules that a linter does not enforce.>
- <Branch naming, commit message format, pull request size.>
- <How errors are handled and logged here.>

## Never

- Never edit the paths listed in `.claude/protected-paths`. A hook blocks it.
- Never read or print secrets (`.env`, credentials, keys).
- Never push to the default branch. Open a pull request.
- <Anything specific to this system that must not happen, with the reason.>

## Done means

- Tests pass and the linter is clean, shown by running them.
- The change does what the ticket asked, checked against its acceptance criteria.
- `knowledge/` is updated with anything you learned that it lacked or had wrong.
