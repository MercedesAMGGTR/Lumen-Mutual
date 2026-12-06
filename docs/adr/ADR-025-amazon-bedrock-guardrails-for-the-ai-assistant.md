# ADR-025: Amazon Bedrock Guardrails for the AI assistant

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-5 |
| Related | F5, SR-05, SR-12, SR-16, docs/05-ai-assistant-threat-model.md |

## Context

The AI assistant threat model (docs/05) needs every prompt and answer checked for prompt attacks, denied topics, personal data and grounding before the member sees it (SR-12). ADR-013 chose the model but not how prompts and answers are filtered.

## Decision

Apply one Bedrock guardrail to every assistant turn, on input and on output: prompt-attack filter, denied topics (medical advice, claim decisions, other members), personal data masking and a contextual grounding check. The chat service calls the guardrail; a blocked turn returns a fixed refusal and logs `chatbot_blocked`.

## Alternatives considered

- Filters written in the chat service only: easier to bypass and more to maintain.
- A third-party guardrail service: a second supplier receiving member questions.

## Security

The guardrail is one layer, not the only one: the organisation still comes from the token (SR-09), retrieval is filtered by the server (SR-10) and output is still treated as untrusted (SR-13). The same guardrail configuration is used in every profile (SR-08).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Charged per text unit checked, drawn from Free plan credits; nothing runs between demonstrations. | Not used. | Same guardrail, drawing on the demo account's credits. |

## Consequences

Guardrail settings live in Terraform with the rest of the stack, so a change is reviewed like code. Built with the assistant, after F2.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version (KAN-5) |
