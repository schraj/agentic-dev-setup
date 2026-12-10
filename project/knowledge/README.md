# Knowledge base index

This folder holds what search cannot find. The agent can already find where code is. It cannot
find why the code is that way, what is not in the repository, or what must never happen.

Agents write and maintain these documents. People are welcome to read them, but nobody has to
review them: they are assumed stale, and the agent checks the code or the live system before
acting on anything here.

## How to use it

1. Read this index.
2. Open the documents whose "read this when" line matches your task.
3. Search the code with the terms they give you, and verify before acting.

## Documents

Write each entry so an agent can choose from the line alone.

| Document | Read this when |
|---|---|
| [`system-map.md`](system-map.md) | You need to know what the parts are, how they connect, who owns each, and how to reach it |
| [`glossary.md`](glossary.md) | A ticket uses a word the code does not, or the other way round |
| `<area>.md` | You are changing <what this area covers> |

## What belongs here

| Write down | Leave out |
|---|---|
| Why something is the way it is: the incident or decision behind it | What the code does, which the code already says |
| Business rules, promises to customers, facts about systems outside this repo | Anything a search would find |
| The term to search for, and the repo or directory to start in | A log of what was changed, which belongs in the commit |
| Things that must not happen, and why | Secrets, credentials, customer data |

## Keeping it current

- **At the end of every task**, add what you learned that this folder lacked or had wrong.
- **When a document is wrong**, fix it then, while the evidence is in front of you.
- **When a person answers a question**, write the answer down so nobody is asked twice.
- **Edit, don't append.** Update the existing document. Dated notes pile up into contradictions.
- **Record what was surprising, not what was done.**
