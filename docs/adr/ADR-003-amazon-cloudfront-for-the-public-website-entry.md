# ADR-003: Amazon CloudFront for the public website entry

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | HLD edge tier, DP-06 |

## Context

Members and HR admins reach the public website over the internet and need TLS and a single entry point.

## Decision

Serve the public website and route API calls through CloudFront, with TLS 1.2 or later.

## Alternatives considered

- Expose the load balancer directly: no edge caching and a wider attack surface.

## Security

Only CloudFront can reach the origin; TLS is enforced at the edge. Demo uses the default CloudFront domain and certificate (DP-06).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Drawn from Free plan credits; supported on the Free plan. | Not used. | Not used; local TLS proxy instead. |

## Consequences

Edge protections such as AWS WAF attach here.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
