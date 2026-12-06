# ADR-009: Python with FastAPI for the back-end API

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | Session 2 step 8 |

## Context

The Build Room recommends Python (FastAPI), Postgres and Docker Compose. Session 2 step 8 records the stack choice.

## Decision

Write the back-end API in Python with FastAPI.

## Alternatives considered

- Node.js with Express: fine, but not the course's live-build stack.

## Security

Authorisation is enforced in shared dependencies on every route, with no profile checks (SR-08).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| No licence cost. | No licence cost. | Not used. | No licence cost. |

## Consequences

Matches what the Build Room builds live.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
