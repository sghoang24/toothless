# Scoped handoff

Use an ignored scratch directory per run and feature. Give each unit a unique brief, report and review path. Keep evidence available across worker worktrees and resume. Never include secrets or conversation history.

- Build `review-context.md` once with indexed AC text, contract references, applicable conventions and strategy. Refresh changed sections on revision. Send only relevant sections to each reviewer.
- Generate `unit-<N>-brief.md` from the approved unit. Include feature, unit, attempt, worker, task IDs and outcomes, ACs, exact values, Verify lines, owned paths, read-only interfaces, applicable project rules, risk, test commands, base, workspace, report path and the report format below. Resolve ambiguity before dispatch.
- Append one record per attempt to `unit-<N>-report.md`. Keep raw logs separate and link only relevant excerpts. Use the actual commit or immutable tree identifier.

```yaml
feature: 002-search
unit: U2
attempt: run7-002-U2-author-01
worker: author-002
status: DONE
base: "<base>"
head: "<head>"
covers: [AC-3, AC-4]
checks:
  - {task: T3, command: "<command>", result: "<expected RED then GREEN>", evidence: "<log pointer>"}
gate:
  code: "green — <test and location>"
  security: "n/a — <reason>"
  ui: "green — <screen and reference>"
  ux: "green — <states walked>"
concerns: []
```

For fixes include the previous head, finding IDs, what changed and refreshed checks. Record unavailable checks and pre-existing failures explicitly. The coordinator keeps only status, revision and pointers in shared state.
