# Contracts

- Artifact: TDD Contracts
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Last Updated: 2026-03-13

## Interfaces, APIs, Events, and Contracts

| Interface | Direction | Contract Summary | Error Cases |
| --- | --- | --- | --- |
| `POST /auth/passwordless/request` | client -> server | Accepts email address, returns generic confirmation payload | validation failure, throttled |
| `GET /auth/passwordless/consume?token=...` | browser -> server | Validates token, creates session, redirects | expired token, used token, invalid token |
| mailer send request | server -> provider | Sends templated login email | provider failure |

## Security and Authorization Notes

- Do not reveal account existence in request responses.
- Store token identifiers hashed where feasible.
- Ensure token consumption is atomic to prevent replay.
