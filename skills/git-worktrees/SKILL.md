---
name: git-worktrees
description: "You MUST use this to run work in parallel: an isolated git worktree on its own branch, so each agent (or spec) gets a separate workspace without colliding. The goal is one branch and a clean main tree per piece of work, torn down when it lands. You are not allowed to check the same branch out in two worktrees, and you must never force-remove a worktree with uncommitted work. Trigger phrases: worktree, parallel agents, isolated checkout, clean up worktree."
argument-hint: "Point at the work, e.g. 002-search (spec id) or a branch name."
---

# Git Worktrees

Parallel work needs parallel space. A worktree is a second working directory on its own branch, sharing the same git history — so two agents (or two specs) can build at once without stepping on each other's files or index.

Per `AGENTS.md`, one feature = one branch = one PR. When several features are ready in the roadmap, a worktree per feature lets them proceed in parallel. This skill is **self-contained** — use it whenever you want an isolated workspace; whoever is coordinating (you directly, or a workflow command when it's active) sets up and tears down the space for it.

## The Model

| Thing         | What it is                                                    | Where it lives            |
| ------------- | ------------------------------------------------------------- | ------------------------- |
| **Worktree**  | A second working dir on its own branch, sharing one history.  | `<parent>/<repo>-<slug>/` |
| **Branch**    | One feature = one branch = one PR.                            | `feat/NNN-slug`           |
| **Main tree** | The original checkout, usually on `main`/a long-lived branch. | repo root                 |

## When to Use

- Two or more independent specs/features should be built at the same time.
- You want to compare or run two branches side by side without stashing.
- You're starting a feature and want an isolated workspace that keeps the main checkout clean.

**Do NOT use** when the work is a single task on the current branch — just work in place. And never use worktrees as a way to work on the same branch in two places: one branch, one worktree.

## Core Rules

- **One branch, one worktree.** Git refuses a branch checked out in two worktrees; don't fight it.
- **Name for the work, not the person.** Use the spec id (`002-search`), so the space is traceable to the plan.
- Use the project feature branch or a unique temporary unit branch with the recorded feature base.
- Verify the workspace and baseline using [implementation policy](../development-loop/references/implement.md).
- **Never force-remove a worktree with uncommitted work.** If it has changes, stop and ask; it may be the user's in-progress work.
- **Clean up when the branch is done.** Once the branch is landed or discarded (the phase-close step), remove its worktree (this skill owns that clean-up).

## Procedure

### 1. Pick the work and its branch
Select the assigned feature or unit and confirm its branch and directory are unused with `git worktree list`. For units use a unique name such as `work/NNN-slug-U2` and supply the exact base SHA to the creation command.
From the roadmap (`specs/_roadmap.md`) and the feature's `specs/NNN-slug/status.md`, pick an independent feature that can run in parallel. Its branch is `feat/NNN-slug` (`AGENTS.md`). Confirm it isn't already checked out somewhere: `git worktree list`.

### 2. Create the worktree

Place it as a sibling of the main repo so it's easy to find and outside the working tree:

```bash
git worktree add -b feat/NNN-slug ../<repo>-NNN-slug
```

For a unit use `git worktree add -b work/NNN-slug-U2 ../repo-NNN-slug-U2 <base-sha>` with actual values.

### 3. Set up and verify the baseline

Check setup and environment. Reuse baseline evidence only for identical inputs and environment. Otherwise run the declared baseline. Report failures before editing and respect installation permissions.

### 4. Work

Hand the worktree to the loop — `implement -> review`. Whoever is coordinating keeps the main tree clean while this runs.

### 5. Clean up

After verified integration or explicit discard, check the worktree is clean before removing it.

```bash
git worktree remove ../<repo>-NNN-slug
```

Pass `--force` **only** after confirming there are no uncommitted changes you'd lose. Then prune stale entries: `git worktree prune`.

## Red Flags

| Thought                                       | Reality                                                                        |
| --------------------------------------------- | ------------------------------------------------------------------------------ |
| "Two worktrees on the same branch is fine"    | Git won't allow it, and it wouldn't help anyway. One branch, one worktree.     |
| "I'll force-remove it, there's nothing there" | Check for uncommitted changes first — they may be the user's in-progress work. |
| "Skip setup, I'll just start coding"          | An unverified baseline hides failures you'll later blame on your change.       |
| "Name it after me / just `tmp`"               | Name by spec id so the space traces back to the plan.                          |
| "Leave finished worktrees lying around"       | Remove them when the branch is done; run `git worktree prune`.                 |

## Completion Check

A worktree is used correctly when ALL are true:

- [ ] Each feature or temporary unit has an isolated branch and worktree.
- [ ] It's a sibling of the main repo, named for the spec.
- [ ] Applicable baseline evidence is current.
- [ ] Work was done through the loop; the main tree stayed clean.
- [ ] When finished, the worktree was removed (no force while uncommitted work existed) and `git worktree prune` run.
