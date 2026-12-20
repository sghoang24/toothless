---
name: git-worktrees
description: "Create or resume one isolated Git worktree per feature for parallel development. Use for branch isolation, worktree setup and safe cleanup after landing."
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
- Keep all units and fixes on the same feature branch. Only the coordinator allocates worktrees.
- Verify the workspace and baseline using [implementation policy](../development-loop/references/implement.md).
- **Never force-remove a worktree with uncommitted work.** If it has changes, stop and ask; it may be the user's in-progress work.
- **Clean up when the branch is done.** Once the branch is landed or discarded (the phase-close step), remove its worktree (this skill owns that clean-up).

## Procedure

### 1. Pick the work and its branch

Check the assigned branch, directory and recorded base against `git worktree list` and branch history. Reuse a matching workspace on resume. If an existing branch has no checkout, verify ownership and attach it without `-b`. Stop on ambiguous ownership.

### 2. Create the worktree

Place it as a sibling of the main repo so it's easy to find and outside the working tree:

```bash
git worktree add -b feat/NNN-slug ../repo-NNN-slug <target-sha>
```

Replace the placeholders with the feature ID, sibling path and verified target SHA. Never default to the coordinator checkout HEAD.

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

- [ ] Each parallel feature has one isolated branch and worktree.
- [ ] It's a sibling of the main repo, named for the spec.
- [ ] Applicable baseline evidence is current.
- [ ] Work was done through the loop; the main tree stayed clean.
- [ ] When finished, the worktree was removed (no force while uncommitted work existed) and `git worktree prune` run.
