# Naming and Status Conventions

## Identifier Hierarchy

Use these stable identifiers:

- `PROJ-###` for projects when a project-level ID is needed
- `INIT-###` for initiatives
- `FEAT-###` for features
- `REQ-###` for requirements
- `AC-###` for acceptance scenarios
- `TC-###` for test cases
- `TASK-###` for delivery tasks
- `BUG-###` for bugs

Feature folders should include the feature ID and a short slug, for example:

`FEAT-001-passwordless-email-login`

## File Naming

- Use lowercase hyphen-case for filenames and directories unless tool conventions require otherwise.
- Use explicit filenames for active artifacts such as `tasks-active.md`, `test-cases-active.md`, and `bugs-open.md`.
- Use `history/` subdirectories for archived files, grouped by month or milestone when useful.

## Artifact Status

Use these status values consistently:

- `draft`
- `proposed`
- `approved`
- `in-progress`
- `blocked`
- `done`
- `cancelled`
- `skipped`
- `archived`

## Approval States

Use the approval states below for FDD and TDD artifacts:

- `not-started`
- `ready-for-review`
- `approved`
- `approved-with-notes`
- `rejected`
- `superseded`

## Task State Conventions

For Markdown checklist files:

- `- [ ]` open
- `- [x]` done
- `- [ ] Cancelled:` cancelled with note
- `- [ ] Skipped:` skipped with note

Avoid inventing custom checkbox syntax that may not be portable across editors.

## Version Notes

Do not over-formalize versioning. Use dated update notes and explicit status unless a project genuinely needs semantic versions for its planning artifacts.
