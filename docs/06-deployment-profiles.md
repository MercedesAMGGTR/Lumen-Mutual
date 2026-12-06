# 06 · Deployment profiles

> Fictional company for training purposes. All data is simulated.
> Version 1 · Owner: AI Security Engineer and DevOps engineer skills, for Marwan Badawy · Status: **Draft, not signed off** · 2026-12-06 · Jira: KAN-31, KAN-32

Lumen Mutual is **designed for production, built by me, deployed on demand for demonstration**.

## 1. The rule

1. **One architecture and one codebase.** The diagrams (`docs/04-dfd-and-hld.drawio`), decisions (`decisions.md`, `docs/adr/`) and code describe the full production system.
2. **Profiles differ only by configuration.** Every profile uses the same Terraform modules and the same application code. A profile's settings live in `infra/envs/<profile>/profile.tfvars` (sizes, counts, names, lifetimes, endpoints) or, for local, in `.env`.
3. **Security never differs** (SR-08). Nothing in code or infrastructure switches a security control on `DEPLOY_PROFILE`.
4. **Running profiles cost nothing out of pocket.** Production is designed and estimated, never run.
5. **No cloud resource is created or destroyed without Marwan's go for that run.**

## 2. Profiles at a glance

| Profile | Purpose | Where it runs | Lifetime | Data | Out-of-pocket cost |
| --- | --- | --- | --- | --- | --- |
| Production | The full design that the diagrams, requirements and ADRs describe | Planned for an AWS Organization (see the "AWS accounts" page of the diagrams); `terraform plan` only | Never applied | Would be real; in this project, none | Estimated only (section 6) |
| Demo | Live demonstration of the real system | Marwan's existing AWS account, one account, eu-west-2 | Created before a demonstration, destroyed after (maximum 4 hours) | Fake seed data for the two fictional organisations | Nothing: covered by AWS Free plan or Free Tier credits (AS-10) |
| Showcase | Always-available view for reviewers | GitHub Pages, from this public repo | Always on | None: static pages and a recorded walkthrough of a demo run | Nothing |
| Local | Building and testing on a laptop | Docker Compose on Marwan's laptop | While working | Fake seed data | Nothing (chatbot calls use the demo account's Bedrock budget) |

## 3. What never changes between profiles

These controls are identical in every profile that runs code. The showcase profile serves static pages only: it holds no data, has no login and calls no back end, so the controls below have nothing to protect there.

| Control | Requirement | How it stays identical |
| --- | --- | --- |
| Authentication with MFA and lockout | SR-04 | Same identity configuration module; MFA required in every profile, including local |
| Authorisation and object ownership checks | SR-02, SR-06, SR-07 | Same application code; no profile checks in authorisation code |
| Customer organisation separation | SR-01 | `org_id` taken from the server-side session in every profile; same database constraints |
| Safe evidence upload and malware scanning | SR-03 | Same scanner container in every profile (see ADR for the scanner) |
| Chatbot limits | SR-05 | Same retrieval filter, same system prompt, real Bedrock in demo and local |
| Encryption in transit | ASVS V12 | TLS on every endpoint; local runs behind a local TLS proxy with a locally trusted certificate |
| Encryption at rest | ASVS V11, V14 | Same encryption settings on the database and evidence store; local requires full-disk encryption on the laptop |
| Audit logging | NFR-04 | Same JSON security events; Watchfloor reads them in demo and local |
| Least privilege | ASVS V8, V13 | Same IAM policies from the same modules; deploys use short-lived OIDC credentials, never stored keys |
| Secrets handling | ASVS V13 | Secrets Manager in demo, `.env` (git-ignored) locally; never in code, tickets or Terraform variables files |

## 4. What each profile changes, why, and the risk accepted

IDs are stable; new rows are added at the end.

| ID | Profile | Change from production | Why | Risk accepted | Status |
| --- | --- | --- | --- | --- | --- |
| DP-01 | Demo | One AWS account, no AWS Organization, so no service control policies and no separate log archive account | Joining an Organization ends the AWS Free plan and its credits | No organisation-level guardrails during the demo window; mitigated by least-privilege IAM, MFA on every human login and a 4-hour lifetime | Draft |
| DP-02 | Demo | One Availability Zone and the smallest sizes (one container task, smallest database class, single-AZ database) | Stay within Free plan credits | No high availability; NFR-02 (99.5% availability) and the NFR-01 load test are not measured in demo | Draft |
| DP-03 | Demo | No GuardDuty, Security Hub or AWS Config | Not available on the AWS Free plan | No managed threat detection during the demo; CloudTrail and the app's JSON security events still flow to Watchfloor. This is a monitoring difference, not a change to any control in section 3 | Draft, needs Marwan's sign-off |
| DP-04 | Demo | Log retention of 7 days instead of 1 year | The account's demo resources are destroyed after use | Logs are not kept long term; export the Watchfloor case notes if a demo finding matters | Draft |
| DP-05 | Demo | Database deletion protection off; automated backups kept for 1 day | So that one teardown command removes everything | Data loss on teardown is intended: the data is fake and re-seeded on every run | Draft |
| DP-06 | Demo | No custom domain; uses the CloudFront and API Gateway default domains and their TLS certificates | A hosted zone and domain cost money | Less polished URLs; TLS is unchanged | Draft |
| DP-07 | Demo | Smallest suitable Bedrock model and a low budget | Keep chatbot cost within credits | Answers may be less fluent than with the production model; SR-05 tests still apply | Draft |
| DP-08 | Production | `terraform plan` only, never `apply` | Production is designed, not run (Build Room Session 3: demo stands in for staging) | Production configuration is proven valid by plan, not by running | Agreed |
| DP-09 | Showcase | Static front end and a recorded walkthrough only | Always on at no cost | Reviewers see a recording, not a live system; every page is labelled as a recording of the demo profile | Draft |
| DP-10 | Local | Docker Compose instead of ECS; PostgreSQL in a container; an S3-compatible store reached through the same S3 API with an endpoint setting | Free, offline-friendly development | Infrastructure-level controls (WAF, IAM on the bucket) are not exercised locally; the application-level controls in section 3 are | Draft |

## 5. Settings per profile

The same modules take these settings. Real files are added when the Terraform is built in Session 3.

| Setting | Production | Demo | Local |
| --- | --- | --- | --- |
| `deploy_profile` | `production` | `demo` | `local` (in `.env`) |
| Accounts | Organization: management, log archive, security tooling, production | One existing account | None |
| Availability Zones | 2 or more | 1 | Not applicable |
| Container tasks | 2 or more, autoscaling | 1 | 1 per service |
| Database | Multi-AZ, deletion protection on | Single-AZ, smallest class, deletion protection off | Container |
| Log retention | 365 days | 7 days | Local files |
| Bedrock model | Chosen in the chatbot ADR | Smallest suitable model | Same as demo |
| Threat detection | GuardDuty, Security Hub, Config | None (DP-03) | None |
| Domain | Custom domain | Default AWS domains | `localhost` with local TLS |
| Lifetime tag `ExpiresAt` | Not set | Creation time plus 4 hours | Not applicable |

Planned layout:

```
infra/
  modules/      edge, network, identity, app, partner-api, data, scanning, ai, logging, secrets, budget
  envs/
    production/profile.tfvars   plan only
    demo/profile.tfvars
docker-compose.yml               local profile
showcase/                        static pages for GitHub Pages
Makefile                         demo-up, demo-down, demo-check
```

## 6. Cost per profile

| Profile | Cost model | Guard |
| --- | --- | --- |
| Production | Never incurred. A monthly estimate is produced with the AWS Pricing Calculator in Session 3 and kept in this section | Not applicable |
| Demo | Usage is charged hourly and drawn from AWS Free plan or Free Tier credits; nothing reaches a card while credits remain. The first run measures real credit use per hour and records it here | Pre-flight check confirms the account plan and remaining credits (AS-10); an AWS Budgets zero-spend budget emails Marwan on the first cent of actual cost; demo is destroyed within 4 hours |
| Showcase | GitHub Pages on a public repository: free | Not applicable |
| Local | Free open-source tools. Chatbot calls draw on the demo account's Bedrock budget | Same zero-spend budget |

## 7. Tags

Every resource gets these tags through the provider's default tags, so nothing can be created untagged.

| Tag | Example | Purpose |
| --- | --- | --- |
| `Project` | `lumen-mutual` | Find everything that belongs to the project |
| `Profile` | `demo` | Cost view and teardown check per profile |
| `Owner` | `marwan` | Accountability |
| `ManagedBy` | `terraform` | Shows that changes go through code |
| `DataClass` | `fictional` | States that no real data is held |
| `ExpiresAt` | `2026-12-13T21:00Z` | When a demo resource must be gone |

## 8. One-command lifecycle

| Command | What it does | Needs Marwan's go for that run |
| --- | --- | --- |
| `make demo-check` | Pre-flight checks from `docs/07-demo-plan.md`; creates nothing | No |
| `make demo-up` | `terraform apply` with `infra/envs/demo/profile.tfvars`, then seeds fake data | Yes |
| `make demo-down` | `terraform destroy` with the same settings | Yes |
| `make prod-plan` | `terraform plan` with `infra/envs/production/profile.tfvars`; never applies | No |

After `make demo-down`, a tag search for `Project=lumen-mutual` and `Profile=demo` must return no resources, and the zero-spend budget must show no actual cost.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version (KAN-31, KAN-32) |
