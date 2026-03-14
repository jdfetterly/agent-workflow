# Bug Policy

## Default Policy

Use a hybrid bug policy.

- Repo-local bug artifacts are the working source of truth for agents.
- GitHub issues are used when collaboration, assignment, handoff, or external tracking is needed.

## Why

Repo-local bugs keep the model close to the current execution context. GitHub issues remain useful for human workflows and multi-agent coordination.

## Bug Lifecycle

1. Capture the bug in `delivery/bugs-open.md`.
2. Link it to related requirement IDs, task IDs, and test case IDs.
3. Decide whether it also needs a GitHub issue.
4. Update both locations if dual-tracked.

## OpenClaw Guidance

When handing work to OpenClaw or another external agent:

- create a GitHub issue if the bug needs shared ownership
- keep the repo-local bug entry linked to that issue
- keep the delivery artifacts updated so the repo still reflects the active truth

The same pattern may be used for implementation tasks:

- keep the repo-local task as the execution source of truth
- record the assigned agent
- record the linked GitHub issue when one exists
