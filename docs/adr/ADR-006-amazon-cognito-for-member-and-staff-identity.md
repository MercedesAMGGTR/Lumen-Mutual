# ADR-006: Amazon Cognito for member and staff identity

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | SR-04, SR-08 |

## Context

SR-04 needs MFA, lockout and no account enumeration, for members and staff.

## Decision

Use two Cognito user pools, one for members and one for staff, with MFA required in both.

## Alternatives considered

- Self-built authentication: high risk, against ASVS guidance.
- Third-party identity provider: extra account and cost.

## Security

MFA is required in every profile, including local (SR-04, SR-08). Pools are separate so a member token can never reach the admin portal.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Within the Cognito free tier for a few test users; supported on the Free plan. | Not used. | Local uses a Cognito user pool too; idle pools cost nothing. |

## Consequences

Login behaviour is identical in every profile.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
