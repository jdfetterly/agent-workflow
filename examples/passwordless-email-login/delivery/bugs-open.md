# Open Bugs

- Artifact: Delivery Bugs
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Status: active
- Last Updated: 2026-03-13

## Bug Entries

- [ ] BUG-001 Reused token returns generic error instead of re-request guidance
  Severity: medium
  Status: open
  Source: testing
  Requirement refs: `REQ-002`
  Task refs: `TASK-002`
  Test refs: `TC-004`
  GitHub issue: none
  Steps to reproduce:
  1. Use a valid login token successfully
  2. Reuse the same token
  Expected:
  - User is told to request a new login link
  Actual:
  - User sees a generic error page with no recovery path
  Notes:
  - Keep local for now unless shared ownership is needed
