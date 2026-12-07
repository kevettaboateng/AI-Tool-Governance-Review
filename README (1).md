# AI Tool Governance Review: AI Coding Assistant at a Brokerage

A governance review of an AI coding assistant before it's rolled out to engineers at a regulated brokerage. It follows a repeatable **intake → review → decision** process: risk tiering, regulatory classification, an AI risk assessment, controls and a usage standard, and a final decision.

> **Note:** Both companies are fictional. **Harbourview Brokerage** (the client) and **Quillstack Assist** (the AI tool) do not exist. All findings and figures were invented to demonstrate method. No real vendor data is used.

## Scenario

Harbourview Brokerage is an API-first broker-dealer serving fintech partners in the UK, EU and US. Its engineering team wants to roll out **Quillstack Assist**, an LLM-powered coding assistant that suggests code, explains code and answers questions inside the developer's editor.

Engineers work on trading systems, the brokerage API and code that handles customer data. So the question is:

**Can we let engineers use this tool, and under what guardrails?**

## What's in this repo

| # | File | What it shows |
|---|------|---------------|
| 1 | [`01-ai-tool-intake.md`](01-ai-tool-intake.md) | Intake form and AI risk tiering: what the tool touches and who uses it |
| 2 | [`02-regulatory-classification.md`](02-regulatory-classification.md) | EU AI Act classification, plus NIST AI RMF and ISO/IEC 42001 mapping |
| 3 | [`03-ai-risk-assessment.md`](03-ai-risk-assessment.md) | Risks: prompt injection, data leakage, insecure code, hallucination, misuse, training on company data |
| 4 | [`04-controls-and-usage-standard.md`](04-controls-and-usage-standard.md) | Controls, approved and prohibited uses, and AI logging and evidence standards |
| 5 | [`05-decision-memo.md`](05-decision-memo.md) | Decision: approve with conditions, with owners, review date and a control-testing plan |
| 6 | [`ai-risk-register.csv`](ai-risk-register.csv) | AI risks tracked with ratings, controls, owners and status |

## Outcome

**Decision: approve with conditions, as a phased rollout.** Residual risk goes from **High** to **Medium**.

- Enterprise tier only, with **zero data retention and no training on Harbourview code**
- SSO-only access, with central admin controls and audit logs sent to the SIEM
- **Prohibited:** pasting secrets, customer data or production credentials into prompts
- Existing secure-development controls (code review, SAST and secret scanning) apply to **all** AI-generated code
- 30-day pilot with 20 engineers before wider rollout, then a review at 90 days

## Frameworks referenced

EU AI Act · NIST AI RMF 1.0 (plus the Generative AI Profile) · ISO/IEC 42001 · OWASP Top 10 for LLM Applications · NIST CSF 2.0 · ISO/IEC 27001:2022 · UK GDPR

## Method

```
Intake → Risk tiering → Regulatory classification → Risk assessment
      → Controls & usage standard → Decision → Pilot → Control testing → Periodic review
```

## Related project
- [Third-Party Cyber Risk Review](https://github.com/kevettaboateng/Third-Party-Vendor-Risk-Review): vendor security review of a KYC provider, including AI-specific vendor risk

---
*Author: Kevetta Boateng · [kevettaboateng.framer.website](https://kevettaboateng.framer.website) · [LinkedIn](https://www.linkedin.com/in/kevetta-boateng/)*
