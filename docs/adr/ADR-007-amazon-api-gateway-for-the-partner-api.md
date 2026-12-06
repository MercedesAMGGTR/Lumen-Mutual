# ADR-007: Amazon API Gateway for the partner API

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | F6, SR-01 |

## Context

Partners need read-only access with per-partner scopes and quotas (F6).

## Decision

Expose the partner API through API Gateway with client credentials, scopes and usage plans.

## Alternatives considered

- Serve partner endpoints from the same load balancer: no per-partner quotas.

## Security

Per-partner scopes enforce read-only access to authorised organisations only (SR-01).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Charged per request, drawn from Free plan credits; supported on the Free plan. | Not used. | Partner endpoints called directly on the local API. |

## Consequences

Partner traffic is metered and can be throttled per partner.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
