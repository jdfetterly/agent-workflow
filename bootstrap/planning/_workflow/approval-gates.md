# Approval Gates

## Purpose

Approval gates prevent agents from collapsing scope definition, technical design, and implementation planning into one uncontrolled artifact.

## Gate 1: FDD Approval

Before moving from requirements to technical design, the FDD should show:

- scope defined
- goals and non-goals stated
- key workflows covered
- requirement IDs and acceptance scenarios present
- open questions isolated clearly

Allowed statuses:

- `ready-for-review`
- `approved`
- `approved-with-notes`

Do not produce a production TDD from an unapproved FDD.

## Gate 2: TDD Approval

Before moving from technical design to delivery planning, the TDD should show:

- architecture and contracts defined
- major risks and tradeoffs surfaced
- test design covered
- rollout and operational concerns captured
- traceability back to the FDD

Allowed statuses:

- `ready-for-review`
- `approved`
- `approved-with-notes`

Do not produce a production delivery plan from an unapproved TDD.

## Draft Mode

Draft mode is allowed when the user explicitly asks for exploration, but the artifact must be labeled clearly as draft and not treated as execution-ready.
