---
name: system-design
description: "Use project mode for overall architecture after roadmap approval. Use phase mode for detailed design, contracts and UI from approved active specs before planning."
argument-hint: "project | phase [feature ID]"
---

# System design

## Inputs

| Mode | Required input | Decision |
| --- | --- | --- |
| `project` | Approved PRD and roadmap, known constraints and existing system if any | Which components exist, what each owns and how they interact across the product |
| `phase` | Approved architecture and approved specs for the current phase | How the active behaviors work within those boundaries |

## When to Use

Use `project` for the initial system map or a material architecture change. Use `phase` for a phase, named feature or design revision. **Do NOT use** to invent requirements, split tasks or write product code.

## Core Rules

- Resolve scope before depth. Honor explicit scope. Otherwise follow [fight](../fight/SKILL.md). For a standalone feature without a roadmap, use phase mode with the approved feature spec and existing conventions. Never fabricate a project roadmap.
- Keep one owner per decision. Read only relevant sections and approved references. Preserve prior decisions, approval history and unrelated work.
- Choose [depth](./references/design-depth.md) by risk. Reuse existing patterns directly. Handle Light, reversible decisions inline. For Standard or Deep shared decisions dispatch one [architect](./references/architect-prompt.md) for the scope. No worker for unchanged decisions. Escalate high-impact uncertainty.
- Keep drafts distinct from accepted records. Use the [question bank](./references/question-bank.md) only for unresolved decisions affecting outcomes.

## Procedure

### Project — establish the baseline

1. Read `docs/product/PRD.md` and `specs/_roadmap.md` across phases. Feature specs and plans are **not prerequisites**. Map product capabilities to components, responsibilities, integrations and data owners. Separate existing components from planned ones.
2. Cover stack, module versus service boundaries, conceptual domain relationships, key flows, API conventions, trust and access policy, deployment and applicable UI foundations. Record hard-to-reverse choices as ADRs. Defer field lists, endpoint payloads, screen mocks and implementation tasks to their active phase.
3. Present the component map, rationale and open trade-offs for explicit approval. Persist the approved [architecture](./references/architecture-template.md) at `docs/architecture/architecture.md` with `status: approved` and a stable revision. Link UI foundations under `docs/design/` when needed. A draft or file presence alone is insufficient. For legacy designs reuse evidence of approval or confirm existing decisions once.
4. On subsequent phases compare changed requirements against the recorded owners and constraints. Reuse unchanged architecture without another dispatch or approval. For a material change, propose only the affected sections, identify consumers and obtain approval before bumping the revision. Recheck only affected specs, designs and plans. Resume the interrupted step.

### Phase — detail the active work

1. Default to all unfinished features of the active phase. Narrow only for a named feature or changed scope. Require approved acceptance criteria. Route missing approvals to [roadmap](../roadmap/SKILL.md). Read the relevant architecture sections and ADRs once. A conflict with a system decision returns to project mode for that decision.
2. Resolve shared contracts before consumers. Name the owning feature and link consumers to it. Detail only the needed schema, endpoints, error semantics, flows and screens. For new UI interactions dispatch a [frontend designer](./references/frontend-design-prompt.md) with existing tokens and the changed states. Reconcile loading, empty, failure and recovery paths. Use Lavish for visual review when available.
3. For Reuse cite the precedent. For Light record a short delta. For Standard define concrete interfaces and examples. For Deep decisions such as authorization, migration or concurrency, cover failure paths and rollback and obtain separate approval before detailed planning. Never ask again for already approved project decisions.
4. Hand ordinary proposals to [planning](../planning/SKILL.md) for one joint phase approval. Standalone design requests stop at design approval. After approval keep detailed decisions in the owner's `specs/NNN-slug/design.md`, changed screens in `docs/design/` and diagrams only when useful. For Reuse or Light a plan entry suffices, or use `design.md` when no plan is requested. Record architecture revision and spec references. Update only the relevant next-step pointers.

## Red Flags

- Waiting for feature specs to draw the system map creates a circular dependency.
- A new phase does not justify a fresh system design. A small permissions diff still warrants Deep review.

## Completion Check

- [ ] Project work has a traceable component map, explicit approval and revision before managed specification begins.
- [ ] Phase work has owned contracts and a reuse decision or delta per affected feature. Pending joint proposals remain drafts until approved.
