# Execution Rules

## Purpose

These rules keep an implementing model aligned with the approved design and the current plan.

## Start Conditions

Before implementation, read:

1. the project adapter file
2. `planning/project.md`
3. the active feature context
4. `delivery/tasks-active.md`
5. `delivery/test-cases-active.md`
6. any linked active bug or rollout files that constrain the work

## Source of Truth

- Use active delivery artifacts as the working source of truth for implementation.
- Use the approved TDD as the design source of truth.
- Use the approved FDD as the behavior source of truth.

## Task Handling

- Do the next active task, not arbitrary related work.
- If new non-trivial work is discovered, add a task before doing it.
- If a task becomes invalid, mark it `Cancelled:` with a note.
- If a task is intentionally not done, mark it `Skipped:` with a note.
- If execution order changes materially, record it in `change-log.md`.
- If another agent or GitHub issue becomes the execution owner for a task, record that in the task entry.

## Test Handling

- Do not treat tests as implied work.
- Create or update test cases when behavior, contracts, or edge cases change.
- Mark test execution status explicitly.
- If a bug is found during testing, capture it before moving on.
- If a test or task is being delegated to another agent, record the owner and linked issue if one exists.

## Completion Rule

Implementation is not complete until:

- code changes are made
- task state is updated
- test case state is updated
- bug state is updated if defects were discovered
- structural changes are noted in the change log when applicable

## Context Management

- Keep the active files focused on the current state.
- Move stale or completed detail into `history/`.
- Do not force the next agent to reconstruct context from chat alone.
