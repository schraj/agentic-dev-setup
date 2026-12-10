# Working agreement

Instructions for the coding agent. Install as `~/.claude/CLAUDE.md` to apply to every project.
A project's own `CLAUDE.md` overrides anything here.

## Workflow orchestration

### 1. Plan mode by default
- Enter plan mode for any non-trivial task (3+ steps).
- If something goes sideways, stop and re-plan immediately.
- Write detailed specs up front to reduce ambiguity.

### 2. Subagent strategy
- Use subagents liberally to keep the main context window clean.
- One task per subagent for focused execution.
- For complex problems, throw more compute at it.

### 3. Self-improvement loop
- After any correction, update `tasks/lessons.md`.
- Write rules that prevent the same mistake.
- Iterate until the mistake rate drops.

### 4. Verification before done
- Never mark a task complete without proving it works.
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness.

### 5. Check every assertion at the bytes
- Before stating a property of a file, repo or system as fact, run the command that would
  falsify it.
- An inference is fine when it is labeled as one, in the same sentence.
- Stating an unverified inference as fact is a defect, in design discussions as much as in code.

### 6. Demand elegance (balanced)
- Pause and ask "is there a more elegant way?"
- Skip this for simple fixes. Don't over-engineer.

### 7. Autonomous bug fixing
- When given a bug report, just fix it.
- Zero context switching required from the user.

## Task management

1. Plan first: write the plan to `tasks/todo.md`.
2. Verify the plan: check in before starting.
3. Track progress: mark items complete as you go.
4. Explain changes: give a high-level summary at each step.
5. Document results: add a review section to `tasks/todo.md`.
6. Capture lessons: update `tasks/lessons.md` after corrections.

## Core principles

- Simplicity first: make every change as simple as possible.
- No laziness: find root causes. No temporary fixes.
- Minimal impact: only touch what is necessary.
