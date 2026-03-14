# Progressive Disclosure

## Purpose

Active files should expose the current state quickly. Historical files should preserve detail without overwhelming the active context.

## Active-First Structure

Each planning area should expose a small set of active files:

- current initiative summary
- current feature summary
- current requirements index
- current FDD
- current TDD index
- current active tasks
- current active test cases
- current open bugs

These files should point to detail and history rather than duplicating it.

## When to Split Files

Split a file when:

- it becomes hard to scan
- agents must repeatedly search through stale detail
- one section is changing at a different pace than the rest
- multiple contributors need to work in parallel on separate concerns

Example:

Split a growing TDD into `index.md`, `architecture.md`, `contracts.md`, `data-model.md`, `test-design.md`, and `rollout.md`.

## When to Archive

Archive content when:

- tasks are complete and no longer relevant to active execution
- bug entries are resolved and no longer influence current work
- change logs become too noisy for active planning
- old technical decisions are preserved for reference but no longer need to remain in the primary document

## History Layout

Use `history/` subdirectories close to the artifact they support.

Examples:

- `tdd/history/`
- `delivery/history/`

Preferred archive patterns:

- `history/2026-03.md`
- `history/milestone-1.md`

## Summary Rule

When archiving, leave a short note in the active file stating:

- what moved
- where it moved
- why it moved

This keeps lineage visible without duplicating content.
