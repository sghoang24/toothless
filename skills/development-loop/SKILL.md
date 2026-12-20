---
name: development-loop
description: "Build a feature from approved tasks. Use for start development, implement the plan, run the dev loop or resume a unit. Group related behaviors, verify by risk and dispatch an independent reviewer per unit."
---

# Development loop

## Inputs

Read the active feature's approved spec revision, agreed design references, approved `tasks.md` including test strategy, and `status.md`. For an authorized quick fix the brief supplies the same scope, acceptance checks and design reuse decision. Resolve missing requirements before building.

## When to Use

Run after plan approval or to resume an interrupted implementation. **Do NOT use** to decide requirements, approve a plan or merge a PR.

## Core Rules

- One feature branch and PR. A task names a behavior. An execution unit groups related tasks that one author can implement and one reviewer can judge together. Internal dependencies and shared files are fine within a unit. A mechanical batch is the special case with no behavior change.
- Four lenses per unit, one fresh reviewer independent of the author, one verdict. No Critical or Important finding may be waived. A clean review cannot substitute for test evidence.
- The coordinator alone edits tracking files. Store `units` keyed by stable ID in feature `status.md`. Each entry holds status, cycle (send-backs), base, head, evidence and review pointers. Preserve `cycle_cap: 3`. Never reset counters on resume, replan or worker replacement.
- A new unit starts pending at cycle 0. On a send-back increment once for the entire round, record cause and next action. **Stop and ask the human** on Critical, the third send-back, or no new hypothesis. Block the unit and feature. Never dispatch a fourth attempt or count blocked work as complete.
- On any other send-back mark the unit pending with the new hypothesis. Reopen even a done unit on integration or roll-up failure, uncheck affected tasks, suspend dependent units and invalidate stale results. Preserve reviewed history. For fixes on an integrated branch record a fresh fix base and review its exact delta against prior findings. Resume dependents only after revalidation.

## Procedure

1. Check the plan's unit coverage, dependencies and ownership. For older plans, map existing tasks to units using [task sizing](../planning/references/task-sizing.md). Carry the old `current_unit` and `cycle` into its matching entry before retiring those fields. Preserve checked tasks, prior review evidence and blockers. If state is missing mid-run, reconstruct from history and evidence or stop for clarification.
2. On a clean authorized feature branch record the base revision and run the declared baseline once. Stop on unexplained red. Prepare the [context pack](./references/brief-and-report.md) once. On resume check actual workspace, revisions, worker ownership and evidence before scheduling. Reject stale results and invalidate affected dependents.
3. Pick **one** ready unit in dependency order on this feature branch. Keep at most one unit in flight through review and fixes. Mark the feature doing and record the exact unit base. Mark implementing and send the [implementer prompt](./references/implementer-prompt.md). Reuse the same feature author across approved units when the session is available, focused and consistent with the current head. Supply a new scoped brief each time. Replace stale or overloaded sessions. Never share an author session across features. Only the coordinator dispatches workers.
4. On NEEDS_CONTEXT supply missing facts. On BLOCKED resolve the cause or stop. Neither consumes a cycle without a rejected attempt. For DONE or DONE_WITH_CONCERNS inspect the actual diff, ownership, checks and four rows against the reported revision. Missing proof or failed checks send the unit back. Use the [verification policy](./references/implement.md) for scope and escalation.
5. Mark reviewing. Dispatch a fresh [reviewer](./references/reviewer-prompt.md) on the exact base-to-head diff. Follow [review](./references/review.md). A Critical or Important finding sends the unit back. For requirement, design or plan defects return to the owning phase for a delta and renewed approval. Otherwise resume the same author if available with the finding and changed hypothesis. Keep the original base. For re-review send the previous reviewed head, new head, prior findings and unchanged evidence to a fresh reviewer. Fall back to full unit review if ancestry, scope or evidence changed unexpectedly.
6. On clean or Minor only, integrate the reviewed change and record its resulting revision. Verify affected boundaries after integration. Review any conflict resolution or extra edits as changes. Only then mark done and tick member tasks. Advance to the next ready unit. If unfinished units cannot proceed, report the blocking path.
7. After all units integrate, run the full declared checks on the final candidate. Reuse a passing run only for the identical tree, environment and command. Route failures to the responsible unit, invalidate impacted results and repeat the gate after fixes. Run the [coverage roll-up](./references/final-review.md) and hand off to [closing-a-phase](../closing-a-phase/SKILL.md).

## Red Flags

- A worker's DONE is a claim. Check the diff and evidence before accepting it.
- A narrow test run cannot prove feature readiness. A changed candidate invalidates the final result.

## Completion Check

- [ ] Every planned task and AC has current evidence and independent review. No missing, blocked or failed units.
- [ ] Integrated checks and roll-up passed for the candidate. Report revision, results, outstanding Minor items and next gate.
