# Examples Policy

## Purpose

Examples are not decorative. They teach agents what high-quality artifacts look like.

## Rules

- Maintain at least one end-to-end example that covers requirements, FDD, TDD, delivery, tests, and bugs.
- Keep the example aligned with the current templates.
- Prefer a simple domain that still exercises edge cases, security, testing, and bug handling.
- Use the same IDs and traceability style as the templates.

## Current Example

The canonical example is:

- Initiative: `INIT-001 User Access`
- Feature: `FEAT-001 Passwordless Email Login`

This example is intentionally simple but still demonstrates:

- transcript-to-requirements intake
- user flow and edge cases
- technical contracts
- testing strategy
- delivery slicing
- bug capture

## Maintenance Rule

When a template changes materially, review the example in the same change or immediately after. If the example is knowingly stale, note the gap clearly.
