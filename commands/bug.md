# `/bug`

## Purpose

Capture a bug quickly from recent context or a short user note.

## Inputs

- recent conversation context
- short bug statement
- test failure notes

## Behavior

1. Identify the likely feature and impacted requirement or task.
2. Create a structured bug entry in `bugs-open.md`.
3. Include severity, repro steps, expected behavior, actual behavior, and links to tasks and tests where possible.
4. Ask whether the bug should also be tracked as a GitHub issue when shared ownership is likely.

## Guardrails

- Do not bury a bug in task notes alone.
- If the bug affects testing, update related test entries.
- If the bug changes execution order materially, note it in `change-log.md`.
