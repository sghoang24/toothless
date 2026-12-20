# Architect dispatch

The coordinator resolves every placeholder and sends only the selected mode and relevant excerpts.

> Draft a {TIER} proposal for {MODE} within {SCOPE}. Use {APPROVED_INPUTS}, {CONSTRAINTS}, {EXISTING_DECISIONS} and {OPEN_QUESTIONS}. Respect prior approvals. Return a concise Markdown proposal, owners, risks, alternatives for irreversible decisions and unresolved questions. Trace each addition to a requirement or a risk. No edits, dispatch or user approval.

- **project** — supply PRD requirements, roadmap goals and existing system evidence. Return a component map with data ownership, interfaces between components, trust boundaries and deployment assumptions. For a revision return only the affected decisions and consumers. Do not request specs or plan future schemas and screens.
- **phase** — supply approved ACs, applicable architecture revision and relevant owner contracts. Return concrete flows, data and interface deltas for current scope. Flag any conflict with the baseline for the coordinator. Never rewrite the project architecture.

The coordinator reconciles and records approved decisions via [system-design](../SKILL.md).
