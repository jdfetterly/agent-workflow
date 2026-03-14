# Delivery

This directory holds the execution-facing artifacts for the feature.

## Expected Files

- `tasks-active.md`
- `tasks-backlog.md`
- `test-cases-active.md`
- `bugs-open.md`
- `change-log.md`
- `history/`

## Rules

- implement from `tasks-active.md`
- update tests in `test-cases-active.md` as design or code changes affect verification
- capture bugs in `bugs-open.md`
- keep `change-log.md` limited to structural plan changes
- move stale completed detail into `history/`

## How This Keeps Agents On Track

The delivery directory turns the approved design into the active source of truth for implementation. An agent should not need to infer the current plan from old chat or diff history when these files are current.
