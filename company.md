# Lumen Mutual

> Fictional company for training purposes. All data is simulated. Status: **Draft, not signed off**. Drafted by the Founder and Product owner skills on 2026-12-06 for Marwan Badawy (AI Security Engineer) to review.

Every skill reads this file first, so the whole team works from the same facts.

- **Company:** Lumen Mutual, a fictional insurance company (mutual insurer) in London
- **Mission:** Get employees who can't work through illness or injury paid quickly and fairly, without their private details ever reaching the wrong person.
- **Customers:** Calder Valley Haulage and Northgate Bakeries (both fictional employer organisations), whose data must never mix
- **Roles:** member (an employee of a customer organisation), customer HR admin, claims handler (staff), staff admin (staff), partner (API client)
- **Product:** public website with login, admin portal for staff, public API for partners (brokers and benefits platforms), AI chatbot on AWS Bedrock that answers policy questions
- **Security operations:** Watchfloor, an internal security operations console that runs locally, pulls the app's JSON security events (read-only), runs detections and supports alert triage. The AI suggests; the analyst decides.
- **Data:** structured (organisations, members, policies, claims, decisions, audit events) and unstructured (uploaded fit notes and medical evidence, claim notes, policy PDFs, chatbot transcripts)
- **Tools:** Jira KAN (lumenmutuals.atlassian.net), Confluence (not set up yet), draw.io, GitHub MercedesAMGGTR/Lumen-Mutual
- **Design:** diagrams in `docs/04-dfd-and-hld.drawio`, AI assistant design and threat model in `docs/05-ai-assistant-threat-model.md`, stack decisions in `docs/adr/`
- **Security framework:** OWASP ASVS 5.0, plus the OWASP Top 10 for LLM Applications (2025) for the chatbot
- **Delivery model:** designed for production, built by Marwan Badawy, deployed on demand for demonstration. Profiles: production (designed, not run), demo, showcase, local. Security never differs between profiles (docs/06-deployment-profiles.md).
- **AI assistant:** policy chatbot on Amazon Bedrock in eu-west-2, in-region models only (no cross-region inference); answers streamed; one read-only "my claim status" tool using the member's own token; retrieval from pgvector filtered by organisation; chat history kept 30 days; guardrails as application checks plus Bedrock Guardrails if available in-region.
- **Current phase:** Session 2 complete; threat model v1 drafted (docs/security). Next: Session 3 build of the demo profile.

## Company story (draft)

Lumen Mutual is owned by its member employers rather than by shareholders. It sells group income-protection cover to small and medium UK employers. If an insured employee is signed off sick for more than four weeks, Lumen Mutual pays a share of their salary until they return.

- **Business model:** an annual premium per employer, priced per covered employee. Brokers and benefits platforms sell the cover and earn commission.
- **Competitors (fictional):** Greyfold Assurance (cheap but slow, paper claims) and Ottery Group Risk (fast app, weak service).
- **Why customers switch to us:** claims decided in days, not weeks, with a member able to see exactly where their claim is.
- **Worst day:** one employer, or one employer's HR team, sees another member's medical evidence or claim. That ends trust in the mutual.
- **Risk appetite:** we accept slower claims over wrong payments. We don't accept any cross-organisation data exposure, or medical evidence being seen by anyone who doesn't need it to decide the claim.
- **Success metric:** median time from claim submitted to decision under 5 working days.
