# Active Test Cases

- Artifact: Delivery Test Cases
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Status: in-progress
- Last Updated: 2026-03-13
- Source TDD Test Design: `../tdd/test-design.md`

## Rules

- Track test design and test execution explicitly.
- Link each test case to requirement IDs and task IDs where relevant.
- Update status when results change.
- Move stale closed detail to `history/` when needed.

## Test Cases

- [x] TC-001 Generic response is preserved for known and unknown emails
  Requirement refs: `REQ-001`
  Task refs: `TASK-001`
  Preconditions:
  - One known user exists
  - One unknown email is available
  Steps:
  1. Submit known email
  2. Submit unknown email
  Expected result:
  - Both requests return the same confirmation response
  Execution status: passed
  Notes:
  - Confirms account enumeration protection

- [ ] TC-002 Eligible known user receives a login email
  Requirement refs: `REQ-001`
  Task refs: `TASK-001`
  Preconditions:
  - Fake inbox is configured
  Steps:
  1. Submit known email
  2. Inspect fake inbox
  Expected result:
  - One login email is received
  Execution status: not-run
  Notes:
  - Pending mailer environment wiring

- [ ] TC-003 Expired token is rejected
  Requirement refs: `REQ-002`
  Task refs: `TASK-002`
  Preconditions:
  - Token expiry can be simulated
  Steps:
  1. Issue token
  2. Advance time past expiry
  3. Open token link
  Expected result:
  - Login is rejected and re-request guidance is shown
  Execution status: not-run
  Notes:
  - None

- [ ] TC-004 Reused token is rejected
  Requirement refs: `REQ-002`
  Task refs: `TASK-002`
  Preconditions:
  - Token consume path is implemented
  Steps:
  1. Use valid token once
  2. Use same token again
  Expected result:
  - Second use is rejected
  Execution status: not-run
  Notes:
  - None

- [ ] TC-005 Throttle applies after repeated requests
  Requirement refs: `REQ-003`
  Task refs: `TASK-003`
  Preconditions:
  - Throttle configuration is loaded
  Steps:
  1. Submit repeated requests in the throttle window
  Expected result:
  - Throttle is applied and generic response is preserved
  Execution status: not-run
  Notes:
  - None
