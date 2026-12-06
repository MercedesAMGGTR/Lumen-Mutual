# ADR-022: GitHub Pages for the showcase profile

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | DP-09 |

## Context

Reviewers need an always-on view at no cost.

## Decision

Publish static pages and a link to the recorded walkthrough from `showcase/` with GitHub Pages.

## Alternatives considered

- S3 and CloudFront static hosting: small but non-zero cost.

## Security

Static pages only: no login, no data and no back end, so there is nothing to protect beyond the repository itself.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Not used. | Not used. | Free for a public repository. | Not used. |

## Consequences

Always available, clearly labelled as a recording (DP-09).

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
