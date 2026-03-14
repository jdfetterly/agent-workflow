# Local Execution Rules

Use the local planning files as the source of truth for execution.

Default rules:

- read `planning/project.md`
- read `planning/_workflow/approval-gates.md`
- read the active feature context
- implement from `delivery/tasks-active.md`
- update `test-cases-active.md` as tests are created and executed
- capture defects in `bugs-open.md`
- record structural plan changes in `change-log.md`
- move stale detail into nearby `history/` directories

Edit this file if the project needs stricter or looser rules.
