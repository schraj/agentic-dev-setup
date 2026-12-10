# agentic-dev-setup

A default setup for a developer starting to work with a coding agent. It begins with one file:
a `CLAUDE.md` that tells the agent how to work.

## What is here

| File | What it is |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | A working agreement for the agent: plan first, verify before done, check every assertion, learn from corrections |

## Install

Copy `CLAUDE.md` to `~/.claude/CLAUDE.md`. Claude Code then loads it in every project.

```sh
mkdir -p ~/.claude
cp CLAUDE.md ~/.claude/CLAUDE.md
```

To apply it to one project only, copy it to that project's root instead. A project's own
`CLAUDE.md` takes precedence over the one in your home directory.

## What it asks of the agent

- **Plan before building.** Any task of three or more steps starts in plan mode, with the plan
  written to `tasks/todo.md` and checked with you before work starts.
- **Prove it works.** Nothing is marked done without tests run, logs checked, or behavior shown.
- **Check every assertion at the bytes.** Before stating something about a file, repo or system
  as fact, the agent runs the command that would show it to be false. Inferences are allowed
  when labeled as inferences.
- **Learn from corrections.** After any correction, the agent writes a rule to
  `tasks/lessons.md` so the same mistake is not repeated.
- **Keep changes small.** Simplest change that works, root causes over patches, nothing touched
  that does not need to be.

The agent creates `tasks/todo.md` and `tasks/lessons.md` in each project as it works.

## Origin

The workflow, task management and core principles sections are adapted from guidance attributed
to Boris Cherny, the creator of Claude Code. "Check every assertion at the bytes" was added from
experience running long unattended agent builds.
