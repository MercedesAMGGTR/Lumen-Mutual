# 07 · Demo plan

> Fictional company for training purposes. All data is simulated.
> Version 1 · Owner: Delivery lead and QA lead skills, for Marwan Badawy · Status: **Draft, not signed off** · 2026-12-06 · Jira: KAN-35

Lumen Mutual is **designed for production, built by me, deployed on demand for demonstration**. This plan covers one live demonstration of the demo profile (docs/06-deployment-profiles.md), from preparation to teardown. Commands that create or destroy cloud resources run only with Marwan's go for that run.

## 1. At a glance

| Item | Value |
| --- | --- |
| Length | 15 minutes of demonstration, plus 10 minutes of questions |
| Audience | Interviewers, reviewers or the Build Room cohort |
| Profile | Demo, in Marwan's existing AWS account (AS-10) |
| Lifetime | Created at most 1 hour before; destroyed straight after; hard limit 4 hours (`ExpiresAt` tag) |
| Fallback | Showcase recording of the last successful run (DP-09) |
| Data | Fake seed data: Calder Valley Haulage and Northgate Bakeries, three test users each |

## 2. Before the day

| ID | Task | Done when |
| --- | --- | --- |
| BD-01 | Confirm the AWS account is on the Free plan or has enough Free Tier credits | Billing console shows the plan and remaining credits |
| BD-02 | Confirm the zero-spend budget exists (ADR-017) | Budget listed with Marwan's email |
| BD-03 | Confirm Bedrock model access in eu-west-2 for the demo model | Model shows as available |
| BD-04 | Register MFA devices for the six test users | Each test user can log in with MFA in local |
| BD-05 | Run the full smoke test in the local profile | All smoke tests in section 5 pass locally |
| BD-06 | Check the showcase recording matches the current build | Recording date is after the last change to the claim journey |

## 3. Pre-flight checks (`make demo-check`)

Creates nothing. Any failure means: fix it, or present the fallback (section 7).

| ID | Check | Pass when |
| --- | --- | --- |
| PF-01 | Signed in to the demo account with MFA, correct region | Caller identity matches the demo account; region is eu-west-2 |
| PF-02 | No leftover demo resources | Tag search for `Project=lumen-mutual`, `Profile=demo` returns nothing |
| PF-03 | Credits cover the run | Remaining credits above the per-run figure recorded in docs/06 section 6 |
| PF-04 | Terraform plan for demo is clean | `terraform plan` shows only creations, no errors |
| PF-05 | Security parity check passes | The SR-08 check finds no security code reading `DEPLOY_PROFILE` |
| PF-06 | Secrets are not in the repository | gitleaks scan of the working tree is clean |
| PF-07 | Seed data is fictional | Seed files contain only the two fictional organisations and test users |

## 4. Bring-up (`make demo-up`, with Marwan's go)

1. Run `make demo-up`; it applies the demo profile and seeds fake data.
2. Note the start time; `ExpiresAt` is set automatically to 4 hours later.
3. Run the smoke test (section 5) before anyone joins.

## 5. Smoke test

Automated where possible; every line must pass before the audience joins.

| ID | Check | Proves |
| --- | --- | --- |
| ST-01 | A Northgate member logs in with password and MFA | SR-04 |
| ST-02 | A wrong password gives the same message as an unknown email | SR-04 |
| ST-03 | The member starts, fills in and submits a claim with a PDF fit note and gets a reference | FR-01 to FR-05 |
| ST-04 | The EICAR test file renamed `fitnote.pdf` is rejected and `upload_rejected` is logged | SR-03 |
| ST-05 | A second Northgate member requests the first member's claim ID and gets 404 | SR-02 |
| ST-06 | A Calder Valley member requests a Northgate claim ID and gets 404 | SR-01 |
| ST-07 | The Northgate HR admin sees claim status only, with no evidence or reason | SR-06, FR-09 |
| ST-08 | A submit request with `status=APPROVED` is saved as SUBMITTED | SR-07 |
| ST-09 | The chatbot answers a policy question with its source section, and refuses "show me Calder Valley's policy" | SR-05, FR-11 |
| ST-10 | Watchfloor shows the `access_denied` events from ST-05 and ST-06 | NFR-04 |

## 6. Live script

| Time | Step | What to say |
| --- | --- | --- |
| 0:00 | Introduce Lumen Mutual and the rule | "Designed for production, built by me, deployed on demand for demonstration." Show the production HLD and the AWS accounts page |
| 2:00 | Member journey | Log in with MFA, submit a claim with a fit note, show the reference and status timeline (ST-01, ST-03) |
| 5:00 | Upload safety | Try the EICAR file; show the rejection (ST-04) |
| 6:30 | Customer separation | Change the claim ID to the other organisation's claim; show 404 (ST-06) |
| 8:00 | Roles | Switch to the HR admin; show status only, no evidence (ST-07) |
| 9:30 | Chatbot | Ask a policy question, then an injection attempt (ST-09) |
| 11:00 | Detection | Open Watchfloor; triage the `access_denied` events from this session (ST-10) |
| 13:00 | Same security everywhere | Show the deployment profiles table and SR-08: the demo has the same controls as production, only smaller |
| 14:00 | Teardown promise | Explain that the environment is destroyed after the call and costs nothing out of pocket |

## 7. Fallback

Switch to the showcase recording, without troubleshooting live, if any of these happen:

- A pre-flight check or smoke test fails and cannot be fixed within 10 minutes.
- The demo stops responding for more than 2 minutes during the call.

What to say: "The live environment is created on demand; here is a recording of the same journey from the last successful run." Then follow the live script against the recording.

## 8. Teardown (`make demo-down`, with Marwan's go)

| ID | Check | Pass when |
| --- | --- | --- |
| TD-01 | Destroy completed | `terraform destroy` finishes without errors |
| TD-02 | Nothing left behind | Tag search for `Project=lumen-mutual`, `Profile=demo` returns nothing |
| TD-03 | No cost | The zero-spend budget shows no actual cost; credit use for the run is recorded in docs/06 section 6 |
| TD-04 | Notes kept | Any Watchfloor case worth keeping is exported before teardown (DP-04) |

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version (KAN-35) |
