# ADR-014: Retrieval store for policy documents

| Field | Value |
| --- | --- |
| Status | Proposed, needs Marwan's decision |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | SR-05 |

## Context

SR-05 needs retrieval partitioned by organisation. The HLD proposes Bedrock Knowledge Bases, which need a vector store, and some vector stores carry an always-on minimum charge.

## Decision

Keep the HLD's Bedrock Knowledge Base proposal for production and choose its vector store in this ADR before Session 3. Requirement: no always-on charge in the demo profile.

## Alternatives considered

- Option A: Knowledge Base on a vector store with no minimum charge.
- Option B: pgvector in the existing PostgreSQL database, with retrieval in the orchestrator (no extra service).

## Security

Whichever option is chosen, the organisation filter is applied on the server before retrieval (SR-01, SR-05).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Must be zero minimum charge. | Not used. | Same option as demo. |

## Consequences

A technology change to the HLD only if Marwan chooses option B.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
