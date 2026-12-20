# Toothless

A portable engineering workflow for coding agents. Install the pack in an existing project or use individual skills directly.

## Install

Install the skills into your project with the open
[skills CLI](https://github.com/vercel-labs/skills) (works with 70+ agents — Claude Code,
Codex, Copilot, Cursor, Omp, …):

```bash
npx skills add sghoang24/toothless          # choose skills + target agent
npx skills add sghoang24/toothless --list   # browse before installing
```

Add `-g` to install for all your projects instead of just the current one. Skills are plain
`SKILL.md` folders, so any agent that reads the Agent Skills layout can load them.

## Quick start

Use [fight](./skills/fight/SKILL.md) or install the optional [command](./commands/fight.md) in your agent's command directory.

```text
/fight Add product search using the existing list patterns
/fight continue
```

See the [skills catalogue](./skills/README.md) for standalone entry points. Project artifacts belong in the consuming repository. Keep model selection, permissions, workspace isolation and agent configuration in the host adapter.

## Companion skills

[Roadmap](./skills/roadmap/SKILL.md) uses Lavish for approvals. See [design](./skills/system-design/SKILL.md) for UI and diagram integrations.

Install [Lavish](https://github.com/kunchenguid/lavish-axi) with `npx skills add kunchenguid/lavish-axi --skill lavish`.

## Maintaining the pack

See [AGENTS.md](./AGENTS.md) for contribution rules. The npm package includes skills, commands, project guidance and the license. Runtime adapters live in the consuming project.
