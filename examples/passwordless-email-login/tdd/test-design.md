# Test Design

- Artifact: TDD Test Design
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Last Updated: 2026-03-13

## Strategy

Use unit tests for token and throttle logic, integration tests for request and consume flows, contract tests for mailer invocation, and end-to-end staging checks for the user journey.

## Planned Coverage

| Requirement ID | Test Level | What Will Be Verified |
| --- | --- | --- |
| REQ-001 | Integration | Generic response and email send behavior |
| REQ-001 | E2E | User receives and uses email link |
| REQ-002 | Unit + Integration | Expiry and single-use enforcement |
| REQ-003 | Unit + Integration | Throttle window behavior |

## Tooling and Data Notes

- Use a fake email inbox in staging.
- Use deterministic clock controls for expiry tests.
