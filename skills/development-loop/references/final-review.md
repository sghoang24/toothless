# Final coverage roll-up

The coordinator reads current unit reviews, integration results and the approved coverage map. Do not repeat the diff review or run another suite here.

1. Require every unit done, each reviewed revision accounted for in the integrated tree, and passing full verification for that candidate.
2. Map every AC to a task, named test, evidence and verdict. Compare producer and consumer contracts across units. Flag contradictions, missing coverage and unreviewed integration edits.
3. List each open finding and disposition. Only Minor debt may remain. Missing evidence, blocked units and unresolved Critical or Important findings prevent handoff.
4. Write `review.md` with candidate revision, coverage matrix, checks, findings and verdict. Return gaps to the responsible unit under the existing cycle cap. Refresh affected reviews, integrated verification and roll-up after changes.
