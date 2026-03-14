# Technical Design Document

- Artifact: TDD Index
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Status: approved
- Approval Status: approved
- Approved By: user
- Last Updated: 2026-03-13
- Source FDD: `../fdd.md`

## Technical Goals

- Implement token-based passwordless authentication with one-time-use enforcement.
- Preserve generic request responses while supporting operational visibility.
- Support testable throttling and staging validation.

## Non-Goals

- Long-term password reset replacement
- Broader auth architecture changes

## File Map

- [architecture.md](architecture.md)
- [contracts.md](contracts.md)
- [data-model.md](data-model.md)
- [test-design.md](test-design.md)
- [rollout.md](rollout.md)

## Traceability Summary

| Requirement ID | Technical Coverage | Test Coverage |
| --- | --- | --- |
| REQ-001 | request endpoint, token issuer, mailer integration | `TC-001`, `TC-002` |
| REQ-002 | token store, token consumption, expiry validation | `TC-003`, `TC-004` |
| REQ-003 | request throttle service | `TC-005` |

## Risks and Tradeoffs

| Risk / Tradeoff | Impact | Mitigation / Decision |
| --- | --- | --- |
| Overly strict throttling blocks legitimate retries | Medium | Start with conservative limits and monitor staging behavior |
| Email latency degrades login experience | Medium | Instrument delivery timing and provide retry messaging |

## Open Questions

- None blocking
