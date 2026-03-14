# Requirement

- Artifact: Requirement
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Requirement ID: `REQ-003`
- Title: Throttle repeated login link requests
- Status: approved
- Priority: Medium
- Last Updated: 2026-03-13
- Source: transcript

## Problem / User Need

The feature should resist abuse and accidental request spam.

## Requirement Statement

The system shall limit rapid repeated login link requests for the same email and client context.

## Actor

- Primary actor: user or abusive client

## Trigger

Multiple login link requests occur in a short time window.

## Preconditions

- The request path is available.

## Expected Behavior

1. The system tracks recent request activity.
2. The system slows or rejects excessive requests.
3. The system preserves a generic user-facing response.

## Edge Cases

- Legitimate retries should still succeed after the throttle window.

## Acceptance Criteria

| AC ID | Acceptance Criterion |
| --- | --- |
| AC-005 | Given repeated requests inside the throttle window, when the user submits another request, then the system applies throttling while preserving the generic UI response. |

## Dependencies

- Request rate tracking storage

## Open Questions

- Whether throttling is keyed by email alone or email plus IP.

## Traceability

- Feature: `../feature.md`
- FDD: `../fdd.md`
- TDD: `../tdd/index.md`
- Tasks: `../delivery/tasks-active.md`
- Tests: `../delivery/test-cases-active.md`
- Bugs: `../delivery/bugs-open.md`
