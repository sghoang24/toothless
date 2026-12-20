---
name: dispatching-parallel-agents
description: "Schedule independent features within an approved phase. Use for parallel development, feature worktrees, dependency scheduling, aggregated PR progress or resuming a phase."
---

# Feature scheduling

## Inputs

Approved phase scope, roadmap dependencies, feature plans with owned paths and reads, feature cursors, target revision, permissions and worker capacity. Load summaries first. Open full briefs only for assigned units.

## When to Use

Use for phase execution and resume. **Do NOT use** to widen a named feature request, split a feature across branches or run dependencies before they land.

## Core Rules

- One coordinator owns the queue, shared state, integration and user updates. Each concurrent feature owns one branch, one isolated worktree and one PR. No nested coordinators. Keep units serial on that branch.
- Default to **two active features**. Allow three only when explicitly requested and resources permit. Reduce to one for serial requests, insufficient capacity or uncertain isolation. Reserve independent review capacity or queue reviews before new implementation. Never bypass review.
- A dependency is satisfied only by a confirmed merge into the intended target and recorded `done`. An approved plan, finished unit, open PR or approval to merge is insufficient.
- Compare aggregate writes against every other feature's writes and reads in both directions. Include generated outputs, lockfiles, migrations, contract owners, mutable fixtures, databases and ports. Shared immutable reads are safe. Serialize unknown or conflicting work. Separate worktrees alone do not resolve semantic conflicts.

## Procedure

1. **Reconcile before dispatch.** Read `specs/_state.md` and active phase feature statuses in the coordinator checkout. Use the [state template](../roadmap/references/templates.md). Check actual branches, worktrees, live jobs, reviewed heads and PR states. Recover a legacy `current_feature` from its actual status and scan for other in-flight work. Rebuild the active index. Never start a second writer, recreate an open PR or reset cycles. Quarantine ambiguous ownership until resolved.
   - Reattach to verified live jobs and count their slots. Restore the global stop for unresolved Critical findings, exhausted cycles or absent retry hypotheses.
   - For confirmed external merges into the intended target, verify the reviewed head and record landing once via [closing-a-phase](../closing-a-phase/SKILL.md) before selection. Escalate mismatched or unexpectedly closed PRs. Route `next: publish` or `next: merge` directly to the matching gate. Reopen stale work for review before publication or merge.
   - For interrupted `doing` work without live jobs and explicitly resolved blockers, reconcile changes and resume at the first unmet unit gate on the existing branch. Reacquire capacity first. Exclude the candidate’s own branch from conflict checks. Never overwrite uncommitted changes.
2. **Select ready features.** Reject unknown IDs or cycles. Prioritize resumable jobs, then approved unstarted work in roadmap order. Select only in-scope features with all prerequisites landed. Check conflicts against selected, running and still-unmerged work, including paused branches and pending PRs. Reserve each slot before selecting the next. Skip conflicts and continue scanning. Waiting on a dependency leaves the feature pending.
3. **Start or resume.** Resolve the latest target commit containing the prerequisites. With authorization use [git-worktrees](../git-worktrees/SKILL.md). Record branch, target, base, workspace and current unit. Issue a unique attempt ID per dispatch including review and retries. Record the owner and expected input revision before sending. Attempts never increment the cycle counter. Keep coordinator state and scratch outside worker diffs. Send a scoped brief with accessible paths even when plans are absent from the target. Drive one [development loop](../development-loop/SKILL.md) per feature from the same coordinator. Interleave results without waiting for a whole batch.
4. **Collect.** Accept results only for the matching feature, unit, attempt, owner and revision. Reject stale evidence. For an ordinary local blocker pause only that feature. After its job stops release capacity and retain ownership. On Critical, cycle cap, no new hypothesis or a shared safety failure stop scheduling, checkpoint live work and ask the human. Honor narrower stop conditions.
5. **Return capacity.** After full feature verification and roll-up, use [closing-a-phase](../closing-a-phase/SKILL.md) for that PR. Waiting for publication or merge releases the worker slot but retains the feature's ownership and workspace. No polling loops. Refill slots after completions or confirmed landings. If the target changes, recheck affected inputs and review any changed work before accepting results.
6. **Report once per checkpoint.** Give one row per relevant feature with ID, progress, status, PR or blocker, and action needed. Count only merged features as done. When nothing can progress, return the outstanding approvals or blocking paths. Resume from evidence on the next turn. Only a fully landed phase can enter phase review.

## Red Flags

- Two workers writing the same shared file need ordering even on different branches.
- A pending PR frees compute capacity but cannot unlock consumers.

## Completion Check

- [ ] Every live job maps to one feature and current unit. Only the coordinator writes workflow records.
- [ ] Each pending PR has its own reviewed head. Open or blocked work is visible in the aggregate report.
