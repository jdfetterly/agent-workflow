# Functional Design Document

- Artifact: FDD
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Status: approved
- Approval Status: approved
- Approved By: user
- Last Updated: 2026-03-13
- Source Inputs: transcript, requirements index

## Problem Statement and Context

Users need a lower-friction login method than passwords. The system must support passwordless email login without leaking account existence and without enabling trivial abuse.

## Goals

- Let users request a one-time login link by email.
- Authenticate the user when a valid unused link is activated.
- Limit abuse and preserve a generic user-facing response.

## Non-Goals

- Account signup
- Social identity providers
- Full MFA policy changes

## Actors and User Types

| Actor | Description | Permissions / Constraints |
| --- | --- | --- |
| Returning user | Existing user requesting access | Must have an eligible account |
| Anonymous client | Non-authenticated requester | Must not learn account existence |
| Support / ops | Monitors delivery and failures | Uses logs and metrics only |

## Functional Scope Summary

The feature accepts a login link request, sends a one-time email when appropriate, validates token usage, rejects expired or reused links, and throttles excessive requests.

## User Workflows and Scenarios

### Primary Workflow

1. User enters an email address on the passwordless login form.
2. System returns a generic confirmation response.
3. System sends a one-time login link when the request is eligible.
4. User opens the link.
5. System validates the token and authenticates the user on first valid use.

### Alternate and Failure Paths

| Scenario | Expected Behavior | Related Requirements |
| --- | --- | --- |
| Unknown email | Return the same generic response without revealing account state | `REQ-001` |
| Expired link | Reject authentication and instruct the user to request a new link | `REQ-002` |
| Reused link | Reject authentication | `REQ-002` |
| Excessive requests | Apply throttling while preserving generic messaging | `REQ-003` |

## Functional Requirements

| Requirement ID | Requirement | Priority | Notes |
| --- | --- | --- | --- |
| REQ-001 | The system shall accept an email address and return a generic response for login link requests. | High | Do not leak account existence |
| REQ-002 | The system shall authenticate on first valid token use and reject expired or reused tokens. | High | One-time use required |
| REQ-003 | The system shall throttle repeated rapid requests. | Medium | User-facing response remains generic |

## Business Rules and Constraints

| Rule ID | Rule / Constraint | Rationale |
| --- | --- | --- |
| BR-001 | Login links are one-time use. | Prevent replay |
| BR-002 | Unknown emails receive the same generic response. | Prevent account enumeration |
| BR-003 | Excessive requests are throttled. | Reduce abuse and spam |

## Data Inputs and Outputs

| Type | Name | Source / Consumer | Notes |
| --- | --- | --- | --- |
| Input | Email address | User -> system | Submitted on login form |
| Output | Generic confirmation message | System -> user | Same for known and unknown addresses |
| Output | One-time login email | System -> user inbox | Sent only when eligible |

## Error Handling and Edge Cases

| Scenario | Expected Behavior | Related Requirements |
| --- | --- | --- |
| Email service outage | Preserve user response and surface operational failure through monitoring | `REQ-001` |
| Token reuse | Reject login and instruct re-request | `REQ-002` |
| Rate limit breach | Preserve generic response while enforcing throttle | `REQ-003` |

## Dependencies and Assumptions

### Dependencies

- Email delivery service
- Token storage or cache

### Assumptions

- Exact token expiry duration is configurable within policy bounds.

## Acceptance Scenarios

| AC ID | Scenario | Related Requirements |
| --- | --- | --- |
| AC-001 | Given an eligible known user, when a login link is requested, then the system sends an email and returns a generic response. | `REQ-001` |
| AC-002 | Given an unknown email, when a login link is requested, then the system returns the same generic response without sending account-revealing information. | `REQ-001` |
| AC-003 | Given an expired token, when the link is opened, then the system rejects the login and prompts a new request. | `REQ-002` |
| AC-004 | Given a previously used token, when it is reused, then the system rejects the login. | `REQ-002` |
| AC-005 | Given repeated requests in the throttle window, when another request is sent, then the system throttles it while preserving generic messaging. | `REQ-003` |

## Traceability Matrix

| Source Input | Requirement Coverage |
| --- | --- |
| Allow login by email link | `REQ-001`, `REQ-002` |
| Link should expire and only work once | `REQ-002` |
| Slow down repeated requests | `REQ-003` |
| Do not leak whether email exists | `REQ-001`, `BR-002` |
| Test in staging reliably | acceptance scenarios, TDD test design |

## Open Questions

- Final throttle key strategy requires technical design confirmation.

## Out of Scope

- Signup flow
- Additional MFA verification
