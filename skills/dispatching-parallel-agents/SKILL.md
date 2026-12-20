---
name: dispatching-parallel-agents
description: "Schedule independent execution units concurrently. Use for parallel tracks, fan out or independent workers with isolated workspaces and serial integration."
---

# Parallel execution

## Inputs

Approved unit graph, owned paths, reads, contract revisions, available workers, workspace capabilities and permissions.

## When to Use

Use when multiple units are ready. **Do NOT use** for dependent work, overlapping writes, changing shared contracts, uncertain isolation or a single unit. Fall back to serial execution.

## Core Rules

- Keep one coordinator and one PR per feature. Parallel workers within a feature use temporary isolated branches. No worker updates shared state or publishes a PR.
- Frozen read-only interfaces may be shared. Any write/write or write/read overlap, including generated files, shared test databases and mutable fixtures, requires serialization or isolation.
- Preserve the [development loop](../development-loop/SKILL.md) gates. Parallelism changes timing only.

## Procedure

1. Reject unknown dependencies and cycles. For each ready unit check predecessors integrated, scope, path ownership and contracts. Reserve a workspace and worker before dispatch. Respect capacity and leave room for independent review.
2. Use [git-worktrees](../git-worktrees/SKILL.md) for isolated checkouts with unique temporary names per unit. Record base and owner. Send only the unit brief and its scratch paths. Schedule independent work while other reviews run.
3. Collect immutable heads. Discard stale results after upstream changes. Wait for each independent verdict before integrating that change.
4. Integrate one accepted change at a time onto the feature branch within granted permissions. Verify affected seams. If the base changed, check for changed inputs and rebuild and re-review affected work. Resolve no conflict silently. Release dependents only after successful integration.
5. Clean up only verified, integrated, clean temporary workspaces. Preserve blocked work for recovery.

## Red Flags

A shared writable contract, missing ownership or an ambiguous base requires a serial schedule.

## Completion Check

- [ ] Each result is traceable to its reviewed revision. No duplicate dispatch or lost work.
- [ ] The coordinator has the integrated candidate for full feature verification.
