# Feature

- Artifact: Feature
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Feature Name: Passwordless Email Login
- Status: approved
- Last Updated: 2026-03-13
- Owner: Product + Engineering

## Objective

Provide a secure passwordless login flow that lets a user authenticate via a one-time email link.

## Scope Summary

- In scope: login link request, token validation, expiration, one-time use, abuse throttling
- Out of scope: account registration, social login, MFA expansion

## Requirement Inventory

| Requirement ID | Title | Status | Priority |
| --- | --- | --- | --- |
| REQ-001 | Request one-time email login link | approved | High |
| REQ-002 | Expire and invalidate used links | approved | High |
| REQ-003 | Throttle repeated login link requests | approved | Medium |

## Traceability

- Requirements index: `requirements/index.md`
- FDD: `fdd.md`
- TDD: `tdd/index.md`
- Delivery: `delivery/tasks-active.md`

## Open Questions

- Final throttle key strategy
