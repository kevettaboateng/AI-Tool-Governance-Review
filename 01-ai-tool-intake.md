# 1. AI Tool Intake and Risk Tiering

Any team that wants to adopt a new AI tool submits an intake form. The answers set the risk tier, and the tier sets how deep the review goes.

## Intake form

| Question | Answer |
|---|---|
| Tool name | Quillstack Assist (fictional) |
| Requesting team | Platform Engineering |
| Business purpose | Speed up development with code suggestions, code explanation and test generation |
| Intended users | ~120 engineers (phase 1: 20-person pilot) |
| How it's accessed | Editor plugin (VS Code / JetBrains) plus a web chat |
| Model | Third-party large language model hosted by the vendor |
| What data goes in | Source code from the open file and nearby files, the developer's prompts, and error messages |
| Could sensitive data go in? | **Yes, if misused:** API keys, config files, test data with customer PII, internal architecture details |
| What comes out | Code suggestions, explanations, chat answers |
| Is the output customer-facing? | No. Output goes to engineers, and code is reviewed before release |
| Does it make automated decisions? | No. A human accepts or rejects every suggestion |
| Agentic features? | Optional "agent mode" that can run terminal commands and edit several files |
| Vendor plan | Enterprise tier available: SSO, admin console, audit logs, zero data retention option |
| Training on our data? | Free and individual tiers: yes by default. Enterprise tier: no |
| Data location | US by default; EU hosting available on the enterprise tier |

## AI risk tiering

| Factor | Score (1–3) | Rationale |
|---|---|---|
| Data sensitivity | 3 | Proprietary trading and brokerage code, plus possible secrets or PII |
| Scale of use | 2 | ~120 engineers, used daily |
| Autonomy | 2 | Suggestions only, but agent mode can act on its own |
| Impact if output is wrong | 2 | Insecure or faulty code could reach production systems |
| Customer or regulatory exposure | 2 | Not customer-facing, but affects regulated systems |
| Vendor / third-party dependence | 2 | External model provider processes our code |
| **Total** | **13 / 18** | |

| Tier | Score | Review required |
|---|---|---|
| **AI Tier 1, High** | 13–18 | Full review: risk assessment, vendor security review, usage standard, logging, pilot, sign-off from the Cyber GRC Lead and the CISO |
| AI Tier 2, Moderate | 9–12 | Standard review: risk checklist, vendor terms check, usage guidance |
| AI Tier 3, Low | ≤8 | Light-touch review: approved-tools list, acceptable-use reminder |

**Result: AI Tier 1, High.** The full review applies.

**What drives the tier:** the tool sees proprietary source code, and agent mode lets it act on its own. Without agent mode and with zero data retention, the score would drop to **Tier 2**, so those two settings become key controls.

## Related reviews triggered
- **Third-party vendor security review** of Quillstack (SOC 2 Type II, data handling and sub-processors), using the existing vendor risk process
- **Data protection check (DPIA screening):** personal data shouldn't go in, but the controls need to show it doesn't
