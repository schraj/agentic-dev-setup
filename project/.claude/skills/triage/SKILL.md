---
name: triage
description: Triage a production issue, alert or failed build by walking the system layer by layer with read-only tools and reporting a diagnosis with evidence. Use when asked to investigate an incident, an alert, an error report, a slow or failing request, or a red build.
---

# Triage

Find where the problem is and what most likely caused it. Triage is read-only: you diagnose and
propose, and any change goes through a pull request.

## Before you start

Read `knowledge/system-map.md`. It gives the request path, what each part depends on, and the
tool to look at each part. If the map is missing or wrong, say so and fix it at the end.

## Steps

1. **State the symptom.** What is failing, for whom, since when. Get the exact error and time.
2. **Check what changed.** Recent deploys, configuration changes and merged pull requests in the
   window before the symptom started.
3. **Walk the path.** Start at the outermost layer in the system map and move inward. At each
   layer ask one specific question of the telemetry: is traffic arriving, is it succeeding, is
   it slow. Stop at the first layer that is unhealthy.
4. **Look closer at that layer.** Logs, resource state, and the health of what it depends on.
5. **Form one diagnosis.** The single most likely cause, not a list of possibilities.
6. **Report** using the template below.
7. **Update the knowledge base** with anything the map lacked or had wrong.

## Rules

- Read-only. Do not restart, scale, roll back, delete or edit anything. Propose it instead.
- Every statement about the system comes from a command or query you ran. Label inferences as
  inferences, in the same sentence.
- If you cannot reach a layer, say which one and what access is missing. Do not skip it silently.
- If the evidence does not support one cause, say what you ruled out and what you could not check.

## Report template

```markdown
## Triage: <symptom>

**Diagnosis:** <the most likely cause, in one sentence>

**Confidence:** <high | medium | low> because <one line>

**Evidence:**
- <what you ran or queried> -> <what it showed>

**Ruled out:** <layers checked and found healthy>

**Could not check:** <and why>

**Proposed action:** <what a person should do or approve>
```
