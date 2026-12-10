---
name: contract
description: Write a definition of done before starting a ticket, so completion can be checked against evidence. Use when starting any ticket or task that changes code, configuration or infrastructure, before writing the change.
---

# Contract before work

A contract is a short definition of done that makes completion checkable. Write it before the
change, and get it approved before you build.

## Steps

1. Read the ticket and the knowledge documents it touches. If the ticket does not have enough
   information to work, stop and write the questions that would unblock it. Do not guess.
2. Write the contract to `tasks/todo.md` using the template below.
3. Propose a risk tier and say why in one line.
4. Show the contract and wait for approval. For a `light` contract, proceed unless told otherwise.
5. When the work is finished, fill in the evidence column. Every criterion needs evidence that
   someone else can open: a test name, a command and its output, a CI run, a screenshot.
6. A criterion without evidence is not done. Say so plainly instead of marking it complete.

## Risk tiers

| Tier | Use for | Gate |
|---|---|---|
| `light` | A small, reversible change in one place | No approval needed; evidence still required |
| `standard` | Most tickets | Approval of the contract before building |
| `full` | Anything touching data, security, shared infrastructure or many users | Approval of the contract and of a written plan with impact and rollback |

## Template

```markdown
## Contract: <ticket id and title>

**Risk tier:** <light | standard | full> because <one line>

**What changes:** <one or two sentences>

**What does not change:** <the boundaries of this work>

| # | Acceptance criterion | How it will be checked | Evidence |
|---|---|---|---|
| 1 | <observable behavior> | <test, command or inspection> | <filled in when done> |

**Assumptions:** <anything you decided without being told, each one a question someone can answer>

**Rollback:** <how to undo this>
```

## Rules

- Criteria describe behavior someone can observe, not work you will do.
- Include at least one criterion for what must keep working.
- A test counts as evidence only if it would fail when the criterion is broken.
