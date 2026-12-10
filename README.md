# agentic-dev-setup

A default setup for a developer starting to work with a coding agent. It is written for
[Claude Code](https://code.claude.com/docs). Copy what you need and change it to fit.

There are two parts: files for your machine, which apply to every project, and files for a
repository, which the whole team shares.

## What is here

| Path | Goes to | What it does |
|---|---|---|
| [`global/CLAUDE.md`](global/CLAUDE.md) | `~/.claude/CLAUDE.md` | The working agreement: plan first, verify before done, check every assertion, learn from corrections |
| [`global/settings.json`](global/settings.json) | `~/.claude/settings.json` | Permissions: read-only git commands run without a prompt, pushes ask first, secrets and destructive commands are denied |
| [`project/CLAUDE.md`](project/CLAUDE.md) | `<repo>/CLAUDE.md` | A template for how this repository works: commands, layout, conventions, what must never happen |
| [`project/knowledge/`](project/knowledge/) | `<repo>/knowledge/` | A knowledge base convention: an index, a system map and a glossary for what search cannot find |
| [`project/.claude/skills/`](project/.claude/skills/) | `<repo>/.claude/skills/` | Three starter skills: `contract`, `triage`, `knowledge-update` |
| [`project/.claude/hooks/protect-paths.py`](project/.claude/hooks/protect-paths.py) | `<repo>/.claude/hooks/` | A guardrail that blocks edits to the paths listed in `.claude/protected-paths` |
| [`project/.claude/settings.json`](project/.claude/settings.json) | `<repo>/.claude/settings.json` | Registers the hook and sets the project's permissions |
| [`project/.mcp.json.example`](project/.mcp.json.example) | `<repo>/.mcp.json` | Example connections to GitHub and Datadog |

## Install on your machine

```sh
mkdir -p ~/.claude
cp global/CLAUDE.md ~/.claude/CLAUDE.md
cp global/settings.json ~/.claude/settings.json
```

If you already have either file, merge by hand instead of copying over it.

## Install in a repository

From the root of your repository, with this one cloned beside it:

```sh
cp ../agentic-dev-setup/project/CLAUDE.md .
cp -R ../agentic-dev-setup/project/knowledge .
cp -R ../agentic-dev-setup/project/.claude .
cp ../agentic-dev-setup/project/.mcp.json.example .mcp.json   # optional
```

Then:

1. Fill in `CLAUDE.md`. Replace every `<placeholder>`. Keep it short.
2. Edit `.claude/protected-paths` to list what the agent must not edit in this repository.
3. Ask the agent to fill in `knowledge/system-map.md` and `knowledge/glossary.md` from the code,
   then correct what it gets wrong.
4. Commit all of it, so the whole team's agents work from the same files.

## The parts

### Working agreement

`global/CLAUDE.md` asks the agent to plan any task of three or more steps and check the plan with
you, to prove work is done by running it, and to write a rule to `tasks/lessons.md` after any
correction. "Check every assertion at the bytes" means that before stating something about a
file, repo or system as fact, the agent runs the command that would show it to be false.

### Permissions

`global/settings.json` has three lists. Rules are checked in the order deny, ask, allow, and the
first match wins.

| List | Effect | In this file |
|---|---|---|
| `allow` | Runs without a prompt | `git status`, `git diff`, `git log`, `git show`, `ls`, `pwd` |
| `ask` | Always asks first | `git push`, `git reset --hard`, `git clean` |
| `deny` | Never runs | Reading `.env` files, `~/.ssh` and `~/.aws`; `sudo`; `rm -rf`; force pushes |

Treat it as a starting point. Add the build, test and lint commands you run every day to `allow`.

### Knowledge base

The agent is good at searching code, so `knowledge/` does not repeat what the code says. It holds
what search cannot find: why something is the way it is, what lives outside the repository, the
term to search for, and what must never happen. The agent writes it and keeps it current. It is
treated as a map: the agent checks the code or the live system before acting on it.

### Skills

| Skill | When the agent uses it | What it produces |
|---|---|---|
| `contract` | Before starting a ticket | A definition of done with acceptance criteria, a risk tier, and evidence for each criterion when finished |
| `triage` | When asked to investigate an incident, alert or failed build | A read-only walk through the system map, ending in one diagnosis with evidence |
| `knowledge-update` | At the end of every task | Edits to `knowledge/` with what was learned |

### Guardrail hook

`protect-paths.py` runs before every Edit, Write and NotebookEdit call. If the target matches a
pattern in `.claude/protected-paths`, the call is blocked and the agent is told why. The default
list protects `.env` files, keys, CI workflows, and the hook's own configuration. It needs
`python3` on the path.

### MCP servers

`.mcp.json.example` connects the agent to GitHub and Datadog over their hosted MCP servers.
Start read-only: give the agent an account or role that can read but not write, and widen it
later. The Datadog URL is for the US1 site; other sites have their own. Add your ticketing
system the same way.

## What has been checked

- The three JSON files parse.
- The hook was run against nine sample tool calls and blocked the protected paths.
- In a real Claude Code session using `project/.claude/`, a write to `.github/workflows/ci.yml`
  was blocked by the hook, and a write to `.env` was blocked by the `Read(./.env)` deny rule.

Not checked: the allow and ask rules in a live session, the skills in use on a real ticket, and
the MCP connections, which need your own credentials.

## Origin

The workflow, task management and core principles sections of `global/CLAUDE.md` are adapted from
guidance by Boris Cherny, the creator of Claude Code. "Check every assertion at the bytes" was
added from experience running long unattended agent builds.
