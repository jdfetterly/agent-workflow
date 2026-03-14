# Active Test Cases

See the canonical worked example in `examples/passwordless-email-login/delivery/test-cases-active.md`.

- Artifact: Delivery Test Cases
- Project:
- Initiative ID:
- Feature ID:
- Status:
- Last Updated:
- Source TDD Test Design:

## Rules

- Track test design and test execution explicitly.
- Link each test case to requirement IDs and task IDs where relevant.
- Update status when results change.
- Move stale closed detail to `history/` when needed.

## Test Cases

- [ ] TC-001 User receives a valid login link
  Requirement refs: `REQ-001`
  Task refs: `TASK-001`
  Design status: drafted / ready / obsolete
  Preconditions:
  - User exists with a valid email
  Steps:
  1. Submit email address
  2. Open received email
  3. Activate login link
  Expected result:
  - User lands in an authenticated session
  Execution status: not-run / passed / failed / blocked
  Notes:
  - Add failure details or environment notes here
