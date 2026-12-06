# Lumen Mutual

> Fictional company for training purposes, built in the Cyber Agoge Project Build Room. All data is simulated.
>
> **Designed for production, built by me, deployed on demand for demonstration.**

Lumen Mutual is a fictional mutual insurer in London. It gives employer organisations group income-protection cover. When an insured employee is signed off sick, they claim through Lumen Mutual and get part of their salary paid while they recover.

## What it does

- **Members** (employees of a customer organisation) submit a claim, upload their fit note and track the decision.
- **Customer HR admins** manage their own organisation's members and see claim status, never medical evidence.
- **Claims handlers** (staff, admin portal) review evidence and decide claims.
- **Staff admins** (admin portal) set up customer organisations and staff accounts.
- **Partners** (brokers and benefits platforms) read policy and claim status through the public API, for their own clients only.
- A **policy chatbot** on AWS Bedrock answers questions from the member's own organisation's policy documents.

## Who uses it

Two fictional customer organisations, Calder Valley Haulage and Northgate Bakeries, whose data must never mix.

## What's sensitive

- Medical evidence and fit notes (restricted)
- Claim details, salary and bank details (confidential)
- Member identity and contact details (confidential)
- Chatbot transcripts (confidential: they may contain any of the above)

## Where things are

| Path | What |
| --- | --- |
| `company.md` | Company facts every AI skill reads first |
| `CLAUDE.md` | Agent rules: Jira key, framework, "no code without a linked Jira story" |
| `decisions.md` | Decisions log, newest first |
| `docs/01-product.md` | What the app does: roles, permissions, features, MVP |
| `docs/02-user-flows.md` | User flow for the core feature |
| `docs/03-requirements.md` | Functional, non-functional and security requirements, with Jira keys |
| `docs/04-dfd-and-hld.drawio` | Four pages, open in draw.io: DFD level 1, DFD level 2 for the claim feature, high-level design (with Watchfloor), and the proposed AWS account structure |
| `.claude/skills/` | The AI team: 15 role skills |

Requirements live here; tickets live in Jira project `KAN`.

## How it runs

One architecture and one codebase describe the full production system. Environments differ only by configuration, never by security.

| Profile | What it is | Cost |
| --- | --- | --- |
| Production | The full design: documented, planned with Terraform, not run | Estimated only |
| Demo | Same modules in one AWS account, small sizes, created before a demonstration and destroyed after | Nothing out of pocket (AWS Free plan credits) |
| Showcase | Static front end and a recorded walkthrough, always on | Free |
| Local | The app on a laptop | Free |

Details, accepted risks and teardown: `docs/06-deployment-profiles.md`.

## Secret scanning

```
pip install pre-commit
pre-commit install
```

gitleaks then blocks any commit that contains a secret. Copy `.env.example` to `.env` for local settings; `.env` is git-ignored.
