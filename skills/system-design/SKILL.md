---
name: system-design
description: "Design a feature or active phase from approved acceptance criteria. Use for shared architecture, interface decisions, UI mockups, design deltas or risk assessment before implementation."
---

# System design

## Inputs

Approved specs in scope, relevant architecture and ADRs, design system, shared contracts and unanswered decisions. Use the [question bank](./references/question-bank.md) only for material uncertainty.

## When to Use

Use for a new phase, feature or changed boundary. **Do NOT use** to invent requirements, implement product code or redesign unchanged surfaces.

## Core Rules

- Design shared boundaries once. Assign each contract one owner. Consumers reference its version. Preserve existing decisions unless requirements or risk changed.
- Planning may draft from approved criteria. Resolve consequential decisions before authorizing implementation.
- Select depth by impact and reversibility. Escalate uncertainty affecting data, permissions or compatibility. Use [design depth](./references/design-depth.md) for details.

## Procedure

1. Map active ACs to existing patterns. For phase work identify shared entities, interfaces, failure modes and UI foundations before feature deltas. Exclude unapproved specs and report them.
2. Choose the smallest sufficient treatment for each area.

| Tier | Trigger | Output |
| --- | --- | --- |
| Reuse | Existing pattern covers the requirement | Link the precedent and record why it fits in the plan. |
| Light | Local reversible change | Brief delta, affected data and checks in the plan. |
| Standard | New component or contract | Boundaries, data, interface examples and relevant diagram. |
| Deep | Authorization, sensitive data, migration, concurrency or costly reversal | Failure paths, security, rollback, trade-offs, ADRs and risk-specific diagrams. |

3. For Standard or Deep shared work dispatch one [architect](./references/architect-prompt.md) for the common scope. Supply approved excerpts, owners and prior decisions. Add a specialist only for an unresolved feature decision. Dispatch a [frontend designer](./references/frontend-design-prompt.md) for new screens or interactions. Reuse existing components and tokens. Research visual direction once when it changes. Request static mocks for changed flows only.
4. Reconcile contracts, screens, data states and dependencies. Check empty, loading, failure and recovery paths. Resolve cross-feature conflicts once at the owner. Keep drafts separate from approved records.
5. Present Deep decisions for separate explicit approval before detailed planning. For ordinary managed work include the proposal in [planning](../planning/SKILL.md) for joint approval. Standalone design requests get their own approval. Use Lavish for visual review when available. Keep its feedback session active until answered. Showing a mock alone does not approve it.
6. After approval persist shared changes in `docs/architecture/architecture.md` using the [template](./references/architecture-template.md), changed UI under `docs/design/` and feature-specific decisions in `specs/NNN-slug/design.md`. For Reuse and Light the plan entry suffices. Draw relevant diagrams with archify when available. Record references and next step in feature state. Reopen only changed decisions.

## Red Flags

- One architect per feature duplicates shared work.
- A small diff involving permissions still needs Deep treatment.

## Completion Check

- [ ] Every active decision has an owner, risk level and reference. No unresolved boundary is left for the implementer.
- [ ] The coordinator has either an explicit approval or a pending joint proposal. Code waits for the approved plan and agreed design.
