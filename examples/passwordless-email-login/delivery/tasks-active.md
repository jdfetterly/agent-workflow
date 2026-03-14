# Active Tasks

- Artifact: Delivery Tasks
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Status: in-progress
- Last Updated: 2026-03-13
- Source TDD: `../tdd/index.md`

## Execution Rules

- Work from this file during implementation.
- Add non-trivial newly discovered work before doing it.
- Mark completed work with `- [x]`.
- Mark cancelled work as `- [ ] Cancelled:` with a note.
- Mark skipped work as `- [ ] Skipped:` with a note.
- Record material sequencing changes in `change-log.md`.
- Move stale completed items into `history/` when this file gets noisy.

## Active Work

- [x] TASK-001 Add passwordless login request endpoint
  Objective: Accept email submissions and return a generic confirmation response.
  TDD refs: `../tdd/index.md`, `../tdd/contracts.md`
  Depends on: None
  Planned touchpoints: `server/auth/request-handler`, `tests/auth/request`
  Definition of done:
  - Request endpoint accepts email input
  - Generic response is returned
  - Mailer path is invoked for eligible users
  Verification:
  - Integration test covers known and unknown email response behavior
  Notes:
  - Completed before UI wiring to stabilize the request contract

- [ ] TASK-002 Implement single-use token issuance and consumption
  Objective: Generate tokens, enforce expiry, and invalidate tokens on first use.
  TDD refs: `../tdd/architecture.md`, `../tdd/data-model.md`
  Depends on: `TASK-001`
  Planned touchpoints: `server/auth/tokens`, `server/auth/consume`, `tests/auth/tokens`
  Definition of done:
  - Token issue and consume path exists
  - Expired and reused tokens are rejected
  Verification:
  - Unit tests for expiry and replay
  - Integration test for consume endpoint
  Notes:
  - None

- [ ] TASK-003 Implement throttle policy for repeated requests
  Objective: Apply a throttle window before issuing a new login token.
  TDD refs: `../tdd/architecture.md`, `../tdd/data-model.md`
  Depends on: `TASK-001`
  Planned touchpoints: `server/auth/throttle`, `tests/auth/throttle`
  Definition of done:
  - Excessive requests are throttled
  - Generic response behavior remains unchanged
  Verification:
  - Unit and integration coverage for throttle conditions
  Notes:
  - Added after clarifying abuse handling requirements

- [ ] TASK-004 Add staging e2e coverage and observability checks
  Objective: Validate the passwordless flow in staging and capture operational signals.
  TDD refs: `../tdd/test-design.md`, `../tdd/rollout.md`
  Depends on: `TASK-002`, `TASK-003`
  Planned touchpoints: `e2e/auth/passwordless`, `monitoring/auth`
  Definition of done:
  - E2E flow passes in staging
  - Metrics and alerts are configured
  Verification:
  - Staging runbook executed
  Notes:
  - None

## Recently Completed

- [x] TASK-000 Draft delivery plan from approved TDD
  Notes:
  - Move old planning bootstrap steps to `history/` when no longer useful
