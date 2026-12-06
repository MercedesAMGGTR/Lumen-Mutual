# ADR-004: AWS WAF on the public entry

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | SR-04, DP-10 |

## Context

The public website and partner API are exposed to the internet.

## Decision

Attach an AWS WAF web ACL with AWS managed rule groups and a rate-based rule to CloudFront and API Gateway.

## Alternatives considered

- No WAF: relies on application controls only.

## Security

Same rules in demo and production (SR-08). The rate-based rule supports SR-04 lockout against credential stuffing.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Charged per web ACL and rule, prorated hourly, drawn from Free plan credits; supported on the Free plan. | Not used. | Not exercised locally (DP-10). |

## Consequences

Small hourly charge while the demo exists, covered by credits.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
