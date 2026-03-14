# Data Model

- Artifact: TDD Data Model
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Last Updated: 2026-03-13

## Storage Changes

| Change | Affected Store / Schema | Migration / Compatibility Notes |
| --- | --- | --- |
| Add passwordless token record | auth token store | New table or cache namespace |
| Add request throttle counter | rate limit store | TTL-based records |

## Retention and Privacy Notes

- Expired and consumed tokens should be pruned automatically.
- Email addresses used for throttling should follow existing privacy handling policies.
