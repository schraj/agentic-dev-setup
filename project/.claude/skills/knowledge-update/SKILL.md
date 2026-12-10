---
name: knowledge-update
description: Update the knowledge base in knowledge/ with what was learned during a task. Use at the end of every task before reporting it done, when a knowledge document turns out to be wrong, and when a person answers a question about the system.
---

# Update the knowledge base

The knowledge base holds what search cannot find. Keep it current so the next session starts
from what this one learned.

## Steps

1. List what you learned in this task that `knowledge/` lacked or had wrong. Keep only what was
   surprising: something you would not have found by searching the code.
2. For each item, find the document it belongs in. Edit that document. Create a new one only
   when no existing document fits, and add it to the index in `knowledge/README.md` with a
   "read this when" line.
3. Check each statement you are about to write against the code or the live system.
4. If you learned nothing that qualifies, change nothing and say so.

## What to write

| Write | Do not write |
|---|---|
| Why something is the way it is | What the code does |
| A term to search for and where to start | A log of what you changed |
| A rule about what must not happen, with the reason | Anything a search would find |
| An answer a person gave, and who gave it | Secrets, credentials, customer data |

## Rules

- Edit, don't append. No dated notes.
- Keep documents thin and pointing outward.
- Changes to skills, `CLAUDE.md`, hooks or settings are policy, not knowledge. Propose those in a
  pull request for a person to review.
