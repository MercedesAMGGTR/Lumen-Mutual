# 02 User flows: Submit and track a claim (core feature, epic KAN-5)

> Fictional company for training purposes. All data is simulated.
> Version 2 · Status: **Draft, not signed off** · 2026-12-06

Requirement IDs in brackets refer to `docs/03-requirements.md`.

## Member flow (public website)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#F2F4F7', 'primaryTextColor': '#1E293B', 'primaryBorderColor': '#334155', 'lineColor': '#64748B', 'secondaryColor': '#FFFFFF', 'tertiaryColor': '#FFFFFF', 'edgeLabelBackground': '#FFFFFF', 'clusterBkg': '#FFFFFF', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    A([Member opens lumen-mutual website]) --> B[Log in: email + password]
    B --> C{Password correct?}
    C -- No --> C1[Generic error: 'email or password not recognised'<br/>login_failed event logged] --> C2{5 failures in 15 min?}
    C2 -- No --> B
    C2 -- Yes --> C3[Account locked for 15 min<br/>member told to wait or reset password] --> X1([End])
    C -- Yes --> D[Enter MFA code]
    D --> D1{MFA code valid?}
    D1 -- No --> C1
    D1 -- Yes --> E[My claims dashboard<br/>own claims only · login_succeeded logged]
    E --> F[Start a new claim]
    F --> G{Member's policy active and<br/>4-week deferred period met?}
    G -- No --> G1[Explain why a claim can't be made yet<br/>offer the chatbot or HR contact] --> E
    G -- Yes --> H[Fill in claim: first day off sick,<br/>reason category, salary confirmation]
    H --> H1{Form valid?}
    H1 -- No --> H2[Show field errors, keep entered data] --> H
    H1 -- Yes --> I[Upload evidence: fit note and supporting documents]
    I --> I1{File type, size and<br/>malware scan OK?}
    I1 -- No --> I2[Upload rejected, reason shown<br/>file discarded, upload_rejected logged] --> I
    I1 -- Yes --> J[Review and submit]
    J --> K[Claim saved as SUBMITTED<br/>reference shown, claim_submitted logged]
    K --> L[Track claim: status timeline]
    L --> M{Handler asked for more information?}
    M -- Yes --> N[Member adds information or a new document] --> L
    M -- No --> O{Decision made?}
    O -- No --> L
    O -- Approved/Rejected --> P[Decision and reason shown<br/>claim read-only from now on] --> X2([End])

    E -. member tries to open a claim ID<br/>that isn't theirs .-> Z1[404 Not found<br/>access_denied logged] --> E
    L -. Ask a question .-> Q[Policy chatbot]
    Q --> Q1{Answer found in member's own<br/>organisation's policy documents?}
    Q1 -- Yes --> Q2[Answer with the policy section it came from] --> L
    Q1 -- No --> Q3["'I can't answer that': link to the policy PDF<br/>and HR contact; never guesses"] --> L
```

What goes wrong, and what the member sees:

| Situation | What happens |
| --- | --- |
| Wrong password or MFA code | Same generic message either way; after 5 failures in 15 minutes the account locks for 15 minutes (SR-04) |
| No permission (another member's or another organisation's claim) | A plain "not found", never "forbidden", so the claim's existence isn't revealed; logged as `access_denied` (SR-01, SR-02) |
| Failed upload (wrong type, too big, malware found) | The file is rejected and discarded, the reason is shown, and the member can try another file (SR-03) |
| The chatbot can't answer | It says so, links the policy PDF and the HR contact, and never makes up cover (SR-05) |
| Session expires mid-claim | Draft is kept; the member logs in again and carries on (FR-03) |

## Staff flow (admin portal): the claims handler

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#F2F4F7', 'primaryTextColor': '#1E293B', 'primaryBorderColor': '#334155', 'lineColor': '#64748B', 'secondaryColor': '#FFFFFF', 'tertiaryColor': '#FFFFFF', 'edgeLabelBackground': '#FFFFFF', 'clusterBkg': '#FFFFFF', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    A([Claims handler opens admin portal]) --> B[Staff SSO login + MFA]
    B --> B1{Authenticated?}
    B1 -- No --> B2[Denied, login_failed logged] --> X([End])
    B1 -- Yes --> C[Claims queue<br/>only organisations the handler is assigned to]
    C --> D[Open a claim]
    D --> D1{Assigned to this claim's organisation<br/>and no conflict of interest?}
    D1 -- No --> D2[404 Not found, access_denied logged] --> C
    D1 -- Yes --> E[View claim and evidence<br/>evidence_viewed logged]
    E --> F{Enough evidence?}
    F -- No --> G[Request more information from the member] --> C
    F -- Yes --> H[Approve or reject with a reason]
    H --> I[Decision saved, claim locked<br/>claim_decided logged] --> X2([End])
```

## Member asks the AI assistant (designed now, built after F2)

The assistant sits in its own trust zone, TB-AI. Full design and threat model: `docs/05-ai-assistant-threat-model.md`.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#F2F4F7', 'primaryTextColor': '#1E293B', 'primaryBorderColor': '#334155', 'lineColor': '#64748B', 'secondaryColor': '#FFFFFF', 'tertiaryColor': '#FFFFFF', 'edgeLabelBackground': '#FFFFFF', 'clusterBkg': '#FFFFFF', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    A([Member on a claim page asks a question]) --> B[Chat service verifies the token<br/>org_id and user_id from token,<br/>never from the question]
    B --> C{Input guardrail:<br/>prompt attack or denied topic?}
    C -- Yes --> C1[Fixed refusal shown<br/>chatbot_blocked logged] --> X1([End])
    C -- No --> D[Retrieve sections from own<br/>organisation's knowledge base,<br/>org_id filter set by server]
    D --> E[Model answers from those sections only]
    E --> F{Output guardrail:<br/>grounded, no personal data?}
    F -- No --> F1["'I can't answer that'<br/>links policy PDF<br/>and HR contact"] --> X2([End])
    F -- Yes --> G[Answer shown as plain text<br/>with its policy section] --> X3([End])
```

| Situation | What happens |
| --- | --- |
| The question names another organisation or member | Ignored: the organisation comes from the token (SR-09); retrieval cannot reach another organisation (SR-10) |
| The question tries to override the assistant's rules | Blocked by the input guardrail; fixed refusal; `chatbot_blocked` logged (SR-12) |
| The answer would contain markup or an outside link | Shown as plain text; links only to allow-listed policy pages (SR-13) |
| Too many questions in a short time | Rate limit applies; the assistant says it can't answer and links the policy PDF (SR-15) |

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First draft |
| 2 | 2026-12-06 | Explicit diagram colours for light and dark mode; AI assistant flow added (KAN-5) |
