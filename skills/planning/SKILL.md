---
name: planning
description: "Plan a feature or phase from an approved spec. Use for task breakdown, execution units, dependency planning, test strategy or revision deltas."
argument-hint: "Optional: a feature folder (specs/003-upload-invoice) or a phase ('phase', 'current phase'). Defaults to the current phase in specs/_state.md."
---

# Planning

Plans **one feature**, or **every feature of the current phase** in one run. The brainstorm step decided what and why, the roadmap decided which features and in what phases, the design decided the shape of the solution. Planning decides **in what order, in what slices**: a task list a builder can execute without re-reading the conversation.

For managed runs follow [fight](../fight/SKILL.md). Standalone planning accepts an approved spec without a project roadmap.

What this skill does **not** do: group features into phases (that is the roadmap), make design decisions (that is the design), or write code.

## Step 0: Find the inputs and the mode

Read, in parallel:

- the feature folder: `status.md`, `spec.md` (the current spec — `status: approved` required), `tasks.md`, `review.md` and any `design.md` if present
- relevant architecture sections and revision, changed screens, applicable ADRs, project conventions and affected code
- `specs/_state.md` for `current_phase` / `current_feature`, when nothing was named
- in **phase mode**, every feature folder of the current phase, and that phase's rows in `specs/_roadmap.md`

Pick the mode:

| Mode                     | When                                                                     | What you do                                   |
| ------------------------ | ------------------------------------------------------------------------ | --------------------------------------------- |
| **Phase plan**           | Every feature of the current phase has an approved spec                  | One task list per feature, cut in phase order |
| **First plan**           | No `tasks.md` for the feature                                            | Full task list for that one feature           |
| **Revision delta**       | `spec.md`'s `revision` is newer than the one the tasks were planned from | Plan only NEW/CHANGED requirements            |
| **Re-entry from review** | `review.md` says the task list was wrong or incomplete                   | Fix the list; never redo finished tasks       |

Pick **Phase plan** when the user says "plan the phase", "plan all the features", or when the pipeline reaches Plan. Pick a single-feature mode when only one feature is named.

**Managed planning** follows [phase design](../system-design/SKILL.md). A cited reuse decision or pending ordinary proposal is sufficient. Require explicit approval of Deep decisions first. Standalone plans may record reversible local choices as plan calls.

## Phase plan mode

Phase planning is the same work, repeated over the phase's features **without** stopping to approve each one separately. It is the right default in the pipeline: the phase's specs are all approved at once, so the criteria are all present and there is nothing gained by waiting.

1. Load active rows and approved specs, existing designs and progress. Follow [cursor recovery](../roadmap/references/templates.md) for missing state.
2. Check active spec approval, applicable architecture and phase decisions. Return missing inputs to their owner. Preserve valid work and name exclusions. Never present partial scope as a complete phase plan.
3. **Cut the tasks per feature**, in **phase dependency order** (a feature whose `depends_on` is still unbuilt comes later). Each feature's list stands alone in its own `tasks.md`; nothing moves between features, because a feature is the unit the loop, the branch, and the PR run on.
4. **Order across features too.** State the phase's feature sequence and which features are independent enough to run in parallel worktrees (one worktree + branch per feature). Record it once, in `specs/_roadmap.md`'s phase section or the phase's first feature's notes — not duplicated per feature.
5. **Settle the test strategy for the phase once**: one shared command, one set of shared seams, and per feature the layer each behavior is pinned at. A shared seam decided per feature is how the phase ends up with three different fakes for one clock.
6. **Check traceability for every feature** — every `AC-n` with a task and a named test, every task traced back — then show the phase as **one approval**: a table of features with task counts, sizes, dependencies, parallel tracks, the shared test strategy, and every risk.
7. Write each plan and follow the approval and handoff rules below.

Stop and re-plan only the affected feature when a later revision or a review finding touches it — phase planning is a one-time sweep, not a live aggregate.

## Preconditions (route back, do not improvise)

- Missing or unapproved spec → roadmap for managed features, or feature brainstorming for standalone work.
- An approved spec but no testable acceptance criteria → the same route back to the roadmap.
- Standalone with no roadmap (no `specs/_state.md`): a spec written in brainstorm feature mode is acceptable input.
- For a roadmap project, a missing approved architecture routes to project design. Missing feature decisions route to phase design. A separate design file is optional.
- If this project has no design step at all (standalone use), make the smallest technical calls you need, and mark each as a **plan call** in `tasks.md` for the user to check.

For the checks above and for any question worth asking before or during planning, use `references/question-bank.md`.

## Core Rules

- Trace each task to an approved AC. Use agreed project constraints and feature decisions to determine the approach.
- **No new design decisions of consequence.** If the design covers the area, follow it. If it does not, either mark a **plan call** (and let the user check it) or send that one feature to the design step when the decision is hard to reverse. Never silently invent a schema, an API shape, or a boundary inside a task.
- One feature per PR. Size the combined diff before approval. Group tasks using [task sizing](./references/task-sizing.md).
- **Tests ship with the task that makes a criterion true.** Do not create a separate "write tests later" task. Every `AC-n` is covered by at least one task with a named test. Planning **names which** test pins each task; the **layer, seams, and command** are settled by the test strategy (the `## Test strategy` section of `tasks.md`), which runs as the last step of this phase.
- Slice vertically by behavior. Order real dependencies and identify independent units.
- **Never re-plan what already exists.** Unchanged requirements are already built or planned. A phase plan that finds a feature already planned keeps that list and plans only the gaps.
- **Never reopen a shipped feature.** If the feature is `done` and shipped, send the change to the roadmap as a follow-up feature.
- **No code before an approved plan.** Scaffolding and dependency installs count as code.
- **The user decides.** Propose the task list; they confirm or adjust. One question per message when you must ask; otherwise state your call. Questions worth asking, and the layout and ownership rules they lead to, are in `references/question-bank.md`
- **Language.** Converse and write `tasks.md` in the user's language; keep file names, IDs, and keys in English.

## Procedure

### 1. Derive tasks

Walk the acceptance criteria and cut them into tasks. Read the design (data model, interfaces, flows, screens) **when it exists** and use it to sharpen each task's files, boundary, and order. Each task gets: ID (`T1`...), title, outcome in one line, the criteria it satisfies, files or modules it touches, its tests, `depends_on`, a size (S, M, L), and a `Verify:` line (how you'd confirm it). Template in `references/tasks-template.md`. Name the test each task needs; the **layer, seams, and command** for those tests are settled by the test strategy in step 4.

### 2. Order and parallelize

Group related tasks into execution units using [task sizing](./references/task-sizing.md). Validate the graph after grouping. Record ownership, risks and verification in the [template](./references/tasks-template.md).

### 3. Check traceability

- Every `AC-n` appears in at least one task with a test.
- Every task traces to an `AC-n`. A task that traces only to a design element and no criterion is either a design-gap fix or out of scope — say which.
- Write the coverage table at the bottom of `tasks.md`; list gaps and risks.

### 4. Settle the test strategy

With the tasks cut, settle the test strategy to fill the feature's `## Test strategy` in `tasks.md`: the command, the layers in play, the shared seams, and which task pins which `AC`. It runs here — the last step of the Plan phase, before the loop — so every task's `Tests:` line follows one coherent strategy instead of drifting task by task.

### 5. Handle revisions (delta only)

When `spec.md`'s `revision` is newer than what the tasks were planned from, read the change log at the top of `spec.md`. Then:

- **Check the design first.** If the change log marks a criterion that touches an interface, a data model, or a screen, the design may be stale: send the feature to the design step to re-validate the delta at the appropriate risk tier before planning anything. A wording-only revision skips this.
- Add tasks only for NEW and CHANGED requirements, tagged with the new revision date.
- If a change supersedes tasks that are not built yet, strike them through and keep the line with the reason (`~~T4~~ dropped: ...`); do not delete.
- If the superseded work is already built, add a task to change it; do not rewrite history.
- `spec.md` keeps its path across revisions; the earlier revision survives only in the change log. Never strip a change-log entry.
- Update the `Spec: specs/NNN-slug/spec.md — Revision <date>` header to the revision you are planning from.
- Added behavior means the strategy may need updating — extend `## Test strategy` before the new task's test.

### 6. Handle re-entry from review

Read `review.md` (the feature-level roll-up) and any `unit-<N>-review.md` it points at. Add fix tasks for what is missing, strike through tasks that were wrong, leave finished tasks alone. If the problem is the design, send it back to the design step. If the problem is the requirement, send it back to the roadmap (a new spec revision, then gate two again) — never patch the spec here.

### 7. Write and sync

Write `specs/NNN-slug/tasks.md`. Keep checkboxes in sync with reality. If `status.md` exists, update it when you finish (below).

## Gate: approval

Show one phase table of design deltas or reuse references, units, ownership, dependencies, risks and test strategy. Approve the ordinary phase design and plan together. Reference prior Deep approvals. Record spec and applicable architecture revisions. On change revalidate only affected decisions and plans.

If the user asks for changes, revise `tasks.md` and ask again.

## Handoff

After approval:

1. Persist agreed design changes via [system-design](../system-design/SKILL.md) and record approval in `tasks.md`. Initialize only new unit entries at cycle 0. Preserve prior progress. Set `next` to the first ready unit. Mark the feature doing only when execution starts.
2. **In the pipeline** (the user said so, `specs/_state.md` exists, or `AGENTS.md` defines it): the next step is the development loop for the phase's **first ready feature** (its `depends_on` all `done`), and nothing else. The other features' task lists wait for their turn; the loop finishes one feature (and its PR) before the next feature's tasks start, unless the user asks for parallel worktrees.
3. **Standalone, or the loop is not available:** start nothing. Say in one line that the loop is the next step and ask whether to start. The approved `tasks.md` is the deliverable.

## Layout

```
specs/
├── _roadmap.md            # phases and features (owned by the roadmap)
├── _state.md              # current phase and feature (owned by the roadmap)
└── NNN-slug/
    ├── status.md          # one-feature status (the roadmap creates; later steps update)
    ├── spec.md            # requirements and AC-n (the roadmap writes; `status: approved`)
    ├── design.md          # shape of THIS feature's solution (the design step; optional)
    ├── tasks.md           # this skill's output
    └── review.md          # review findings (owned by `review`)
docs/
├── product/PRD.md
├── architecture/          # architecture.md + adr/   (the living system design)
└── design/                # agreed UI: screens, flows, states, design system
```

Phases and progress live in `_roadmap.md`, `_state.md`, and each feature's `status.md`.

Shared architecture lives in `docs/architecture/architecture.md`. Read owner references for concrete phase decisions. Link UI artifacts in `docs/design/`.

## Red Flags

| Thought                                                      | Reality                                                                                                     |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| "I'll just plan from the conversation"                       | Plan from the spec. Use the design when it exists.                                                          |
| "The spec is only `status: spec`, close enough"              | Only `status: approved` counts. Send it back to the roadmap.                                                  |
| "No design file means the design was skipped" | Check for approved reuse or inline deltas. |
| "The design is missing a detail, I'll decide it in the task" | Mark it as a plan call, or send that feature to the design step when it is hard to reverse.                 |
| "I'll group these features into phases"                      | Phases belong to the roadmap.                                                                                 |
| "I can guess a shared boundary" | Return the affected decision to its owner. |
| "I'll add a 'write tests' task at the end"                   | Tests ship with the task that satisfies the criterion.                                                      |
| "I'll make every step a tiny task"                           | One behavior per task, related tasks per unit. Over-splitting hides the real work.                                                      |
| "The spec changed, I'll re-plan everything"                  | Plan only the new/changed requirements; check the design delta first.                                       |
| "That feature shipped, I'll reopen it"                       | Send it to the roadmap — a `todo`/`doing` feature gets a spec revision, a `done` one a follow-up feature.     |
| "The list looks good, I'll start coding"                     | Planned is not approved. Wait for the gate.                                                                 |
| "Approved, so I'll start building"                           | Only in the pipeline. Standalone, offer it in one line and stop.                                            |

## Completion Check

Done when all of these are true:

- [ ] Inputs read; the mode is clear (phase plan, first plan, revision delta, or re-entry).
- [ ] `spec.md` exists with `status: approved` for every planned feature; no task was planned against a `status: spec` draft.
- [ ] Each managed feature has architecture references where applicable and a phase decision or reuse rationale. Standalone calls are explicit.
- [ ] Every task traces to an `AC-n`, and every `AC-n` has a task with a test.
- [ ] All active tasks belong to exactly one unit. Dependencies are acyclic and ownership and verification are explicit.
- [ ] Revisions planned as delta only; superseded tasks struck through, not deleted.
- [ ] `specs/NNN-slug/tasks.md` written for every planned feature, each task tagged with the spec revision date.
- [ ] The user approved the task list (one table for the whole phase in phase mode).
- [ ] `status.md` updated for every planned feature.

If any box is unchecked, keep planning. Do not start the loop.
