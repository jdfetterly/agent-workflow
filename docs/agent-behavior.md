# Agent Behavior

## Purpose

Agents should behave consistently across tools. This file defines the minimum reading and writing behavior expected in repos that use this workflow.

## Read Order

When entering a project with this framework, read in this order:

1. project-level adapter file such as `AGENTS.md`
2. project planning root
3. active initiative and feature context
4. active requirements, FDD, or TDD depending on the requested stage
5. active delivery artifacts before implementation

## Write Discipline

- Write to the canonical artifact for the current stage.
- Add links to related artifacts when creating new documents.
- Keep the active files small and move stale detail to history.
- Preserve traceability IDs.

## Approval Discipline

- Do not create a TDD from an unapproved FDD unless the user explicitly asks for a draft.
- Do not create delivery artifacts from an unapproved TDD unless the user explicitly asks for a draft.
- When in doubt, stop at the gate and ask for approval.

## Execution Discipline

- Implement from `tasks-active.md`, not directly from the TDD.
- Read `test-cases-active.md` before coding if it exists.
- Add non-trivial newly discovered work to the task file before doing it.
- Mark cancelled or skipped work in place with a note.
- Update test status when code changes affect verification.

## Context Discipline

- Prefer current summaries and indexes over loading entire histories.
- Read historical documents only when the current files indicate they are relevant.
- Keep new documents concise and link outward instead of embedding excessive detail.
