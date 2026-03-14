# Requirement

- Artifact: Requirement
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Requirement ID: `REQ-001`
- Title: Request one-time email login link
- Status: approved
- Priority: High
- Last Updated: 2026-03-13
- Source: transcript

## Problem / User Need

Users should be able to authenticate without managing a password.

## Requirement Statement

The system shall allow a user to submit an email address and request a one-time sign-in link delivered by email.

## Actor

- Primary actor: returning user
- Supporting actors: email delivery service

## Trigger

The user chooses passwordless login and submits an email address.

## Preconditions

- The login page is available.
- The email transport is operational.

## Expected Behavior

1. The user enters an email address.
2. The system accepts the request and returns a generic response.
3. If the address is eligible, the system sends a sign-in email.

## Edge Cases

- Unknown addresses must not leak account existence.
- Email delivery failure should be logged and surfaced via operational monitoring.

## Acceptance Criteria

| AC ID | Acceptance Criterion |
| --- | --- |
| AC-001 | Given a valid eligible user, when the user requests a login link, then a sign-in email is sent. |
| AC-002 | Given an unknown email, when the user requests a login link, then the UI still returns the same generic response. |

## Dependencies

- Email delivery service

## Open Questions

- None

## Traceability

- Feature: `../feature.md`
- FDD: `../fdd.md`
- TDD: `../tdd/index.md`
- Tasks: `../delivery/tasks-active.md`
- Tests: `../delivery/test-cases-active.md`
- Bugs: `../delivery/bugs-open.md`
