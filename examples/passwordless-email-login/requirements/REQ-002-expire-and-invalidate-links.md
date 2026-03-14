# Requirement

- Artifact: Requirement
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Requirement ID: `REQ-002`
- Title: Expire and invalidate used links
- Status: approved
- Priority: High
- Last Updated: 2026-03-13
- Source: transcript

## Problem / User Need

Login links must be safe to use and should not remain valid indefinitely.

## Requirement Statement

The system shall enforce that each login link expires after a short time window and becomes invalid immediately after successful use.

## Actor

- Primary actor: returning user

## Trigger

The user activates a passwordless login link.

## Preconditions

- A link has been issued.

## Expected Behavior

1. The system validates the token.
2. The system rejects expired tokens.
3. The system rejects reused tokens.
4. The system authenticates the user on first valid use.

## Edge Cases

- Clock skew should not create inconsistent expiry behavior.

## Acceptance Criteria

| AC ID | Acceptance Criterion |
| --- | --- |
| AC-003 | Given an expired token, when the user opens the link, then the system rejects the login and prompts the user to request a new link. |
| AC-004 | Given a previously used token, when the user opens the link again, then the system rejects the login. |

## Dependencies

- Token persistence or cache layer

## Open Questions

- Exact expiry duration remains configurable.

## Traceability

- Feature: `../feature.md`
- FDD: `../fdd.md`
- TDD: `../tdd/index.md`
- Tasks: `../delivery/tasks-active.md`
- Tests: `../delivery/test-cases-active.md`
- Bugs: `../delivery/bugs-open.md`
