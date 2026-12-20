---
name: fight
description: "Use /fight, fight mode or continue to coordinate a project, feature or scoped fix from approved intent through independent review and PR. Routes work by risk and maintains resumable state."
---

# Fight mode

## Inputs

You are the single coordinator. Read project rules, granted permissions, the user's scope and stop condition. Resume from `specs/_state.md` and the active feature's `status.md`. Load only the relevant roadmap rows, approved revision, design references and plan. Inspect actual revisions before trusting saved progress.

## When to Use

Use for managed delivery and substantial changes. **Do NOT use** for questions, read-only exploration or an unrelated standalone skill.

## Core Rules

- Default to semi-autonomous delivery through an authorized PR after scope and plan approval. Respect narrower checkpoints. Never infer permission for Git operations, dependencies, merge, phase closure or deployment. Keep existing security and destructive-action safeguards. Never force-push or push to a protected branch.
- Only the coordinator schedules agents, integrates changes and writes shared tracking files. Phase skills describe what the coordinator does. Workers own assigned drafts, code, tests and private reports only. Do not send history or unrelated project rules.
- Delegate discovery only for unresolved questions. Use specialists for material decisions. Never add a second coordinator or let a worker approve its own changes. When independent review is unavailable, stop at review and request a fresh session.
- Reuse approvals bound to unchanged scope, spec revision, design and plan. Ask for changed decisions only. Stop for blockers, missing authority, mandatory gates and requested checkpoints.

## Procedure

1. **Classify scope.**
   - Quick requires explicit, unambiguous, low-risk intent, one concern, an existing pattern and no contract, schema, permission or dependency change. Record the instruction, acceptance check, reuse rationale and unit in a short brief. The explicit request supplies approval for this exact scope. Use isolated scratch state if no feature exists. Escalate on scope drift.
   - Feature reuses approved project context. For standalone work obtain a testable feature spec via [brainstorming](../brainstorming/SKILL.md). In a roadmap use [roadmap](../roadmap/SKILL.md) for missing or changed acceptance criteria.
   - Project starts with an approved PRD via [brainstorming](../brainstorming/SKILL.md). Use [roadmap](../roadmap/SKILL.md) for roadmap approval and active spec approval. Later phases stay outlines.
2. **Prepare non-quick work.** Require approved specs. Run [system-design](../system-design/SKILL.md) for shared decisions and feature deltas. Draft [planning](../planning/SKILL.md) from criteria, including [test strategy](../test-strategy/SKILL.md). Approve ordinary design and plan together. Resolve Deep design separately before detailed planning. Confirm design references, checks and approved units before code.
3. **Execute.** Select the first ready feature in dependency order. Use [development-loop](../development-loop/SKILL.md) for all units including quick work. The loop owns verification, retries, independent review and final coverage. Keep `_state.md` as the active cursor and `_status.md` as the landed PR ledger. For quick work keep equivalent evidence in scratch.
4. **Land.** Follow [closing-a-phase](../closing-a-phase/SKILL.md) for the feature PR. If publication is outside authorization, present the verified candidate and request the missing permission. Stop at the open PR. Require explicit merge approval, confirmed landing and a separate phase release decision. Standalone work has no roadmap transition.
5. **Release.** Require green [milestone journeys](../e2e-testing/SKILL.md), project checks and explicit deploy approval before [deploy](../deploy/SKILL.md).
6. **Report.** At checkpoints give location, evidence, next action and any decision needed. Record elapsed time, dispatch count, retries, full-suite runs and available token usage per feature in a short scratch summary. Mark unknowns unavailable. Compare like-sized changes and account for cache use when available.

## Red Flags

- A new worker asking for unchanged plan approval needs the recorded scope and permissions.
- A later milestone without detailed specs is expected. A missing active approval blocks implementation.

## Completion Check

- [ ] Scope, approvals and current state match the actual candidate.
- [ ] Required review and verification evidence is current. Report the exact stop point and PR or blocker.
