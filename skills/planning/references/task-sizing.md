# Task and execution unit sizing

A feature targets one reviewable PR (about 300 changed lines). If the aggregate is too large, revisit feature scope before approval. A task names a testable outcome across the layers it needs. Avoid splitting by file or creating a separate testing task.

1. Assign every active task exactly once. Group related behaviors with common code, contracts and verification into one unit. Keep internal dependencies in execution order. A mechanical batch can use existing tests only when behavior is unchanged.
2. Split unrelated work, distinct risks, changes requiring independent decisions or a diff too large to review. Isolate high-risk boundaries. Carry task dependencies between groups into unit edges, excluding internal edges. Reject unknown IDs, duplicate assignment and cycles at both levels.
3. Record owned paths, read-only references, contract versions, affected checks and review floor for each unit. Use the [review tiers](../../development-loop/references/review.md). Execute units in dependency order on one branch. Compare combined ownership across features for scheduling.
4. Keep stable IDs on revisions. Preserve affected counters and revalidate dependency edges, verification and coverage.

Example: search and reset can share one query-state unit with separate tests. A changed response contract must be integrated before workers consume it.
