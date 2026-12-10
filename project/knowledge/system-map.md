# System map

What exists, how the parts connect, who owns each, and how to reach it. This is structure, which
changes slowly. It is not state: for what a part is doing right now, use the tool named in the
"How to look" column.

If an inventory or infrastructure-as-code already describes this, generate this file from that
source so it cannot drift.

## Request path

<List the layers a request passes through, outermost first.>

1. `<edge or firewall>`
2. `<CDN or load balancer>`
3. `<API layer>`
4. `<services>`
5. `<data stores>`

## Parts

| Part | What it does | Depends on | Owner | Runs in | How to look |
|---|---|---|---|---|---|
| `<name>` | <one line> | <parts> | <team> | <cluster, account or region> | <dashboard, query or command> |

## Access

| To do this | Use | Scope |
|---|---|---|
| Read logs and metrics | `<tool or MCP server>` | Read-only |
| Inspect a running resource | `<command or script>` | Read-only |
| Change anything | A pull request through the pipeline | Never directly |

## Known quirks

- <A part that behaves in a way a newcomer would not expect, and why.>
