# AGENTS.md

This project uses the `agent-workflow` operating model.

Read before doing substantive work:

- `planning/project.md`
- `planning/_workflow/operating-model.md`
- `planning/_workflow/hierarchy.md`
- `planning/_workflow/approval-gates.md`
- `planning/_workflow/execution-rules.md`
- `planning/_workflow/bug-policy.md`
- `planning/_workflow/transcript-intake.md`

Core rules:

- Use `Project -> Initiative -> Feature -> Requirement`.
- Treat `feature` as the main working unit.
- Respect FDD and TDD approval gates.
- Implement from the active feature's `delivery/tasks-active.md`.
- Update tasks, tests, bugs, and structural notes as work changes.
- Keep active files concise and archive stale detail into `history/`.
- Prefer the local files in this project over any external copy of the workflow.
