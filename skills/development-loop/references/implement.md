# Implementation and verification policy

Use the project's declared commands and approved strategy. Stricter project checks always apply. Never weaken a check or invent a command.

| Boundary | Required evidence |
| --- | --- |
| Feature start | Coordinator records a clean baseline once, including revision and environment. |
| Each changed behavior | Write a focused failing test first. Confirm the expected failure, implement the smallest fix, then show GREEN. For a bug reproduce it first. |
| Refactor | Run affected tests after edits. For mechanical changes prove unchanged behavior with existing tests and check every member. |
| Unit head or fix | Run affected module tests, applicable formatting, lint and type checks, and every task's Verify items. Walk changed screens and states where applicable. |
| Shared contract, high risk or uncertain impact | Immediately expand to the full relevant suite. Use the full declared suite when isolation is uncertain. |
| Integrated feature | Coordinator verifies all declared checks on the exact candidate before PR. Release journeys belong to the milestone. |

Read results and capture relevant failures, warnings and exit status. Investigate unexpected failures before retrying. If required checks are unavailable, report BLOCKED. Reuse evidence only for identical inputs, command and environment.

Self-review the diff against every AC and the allowed files. Answer each lens in one line with green and evidence, n/a and reason, or open with severity and location.

- code — behavior, tests, layer and scope.
- security — trust boundaries, authorization, secrets and input handling.
- ui — screen and state against the agreed design.
- ux — flows, loading, empty, error and recovery.

Report concerns explicitly. Do not claim suite-wide success for targeted runs.
