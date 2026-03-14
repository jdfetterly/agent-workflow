# Architecture

- Artifact: TDD Architecture
- Project: `PROJ-001 Example SaaS App`
- Initiative ID: `INIT-001`
- Feature ID: `FEAT-001`
- Last Updated: 2026-03-13

## Architecture Overview

The system adds a passwordless login request endpoint, a token issuance and consumption service, a mailer integration path, and a throttle check that runs before token issuance.

## Components and Responsibilities

| Component | Responsibility | Depends On |
| --- | --- | --- |
| Login request handler | Accepts email submissions and returns generic response | throttle service, token issuer |
| Token issuer | Generates one-time login token and records metadata | token store |
| Mailer integration | Delivers login email | email provider |
| Token consumer | Validates token expiry and one-time-use semantics | token store, session creator |
| Throttle service | Enforces request rate policy | request tracking store |

## Primary Flow

1. Request handler accepts email submission.
2. Throttle service evaluates the request.
3. Token issuer creates a single-use token when eligible.
4. Mailer sends the login link.
5. Token consumer validates token use and creates a session.

## Failure and Alternate Flows

- Email delivery failure: preserve generic response, log delivery failure, emit alertable metric.
- Expired or used token: reject request and return re-request guidance.
