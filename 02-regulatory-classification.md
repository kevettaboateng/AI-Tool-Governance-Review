# 2. Regulatory Classification and Framework Mapping

## EU AI Act

Harbourview serves EU customers and partners, so the EU AI Act is in scope for AI systems it uses in that business. Under the Act, Harbourview is a **deployer**: it uses an AI system provided by someone else.

| Question | Assessment |
|---|---|
| Is it a **prohibited practice** (e.g. manipulation, social scoring)? | No |
| Is it **high-risk** (Annex III uses such as creditworthiness checks, recruitment or access to essential services)? | **No.** It's used for internal software development, not decisions about people |
| Does it fall under the **transparency obligations** (e.g. a chatbot that talks to the public)? | No. Users are internal engineers who know they're using AI |
| Is the underlying model a **general-purpose AI (GPAI) model**? | Yes. GPAI obligations fall on the **model provider**, not on Harbourview |
| **Classification** | **Minimal or limited risk (provisional).** This depends on the tool's intended purpose, its features and how it's actually used. It is reviewed at every reassessment trigger and isn't treated as settled |

**Obligations that still apply to Harbourview:**
- **AI literacy:** staff using AI systems need enough training to use them responsibly. This is covered by the mandatory training in the usage standard.
- Keep the classification on record and **reassess if the use changes**. For example, if the tool were used to build credit-decision logic or a customer-facing chatbot, the classification would change.

> **Key point:** a low regulatory classification doesn't mean low risk. The main risks here are security and data-protection risks, so they're handled through Harbourview's cyber risk framework rather than the AI Act.

## UK and other considerations
- **UK:** there's no single AI law. The relevant expectations come from UK GDPR (if personal data reaches prompts), FCA operational resilience and outsourcing rules (the vendor becomes part of the software supply chain), and the FCA's principles-based approach to AI.
- **US:** SEC Reg S-P applies if customer information were ever exposed through the tool, which is another reason to ban customer data in prompts.

## NIST AI RMF mapping

| Function | How this review applies it |
|---|---|
| **Govern** | Intake process, risk tiering, named owners, a usage standard, and sign-off by the Cyber GRC Lead |
| **Map** | Intake form records the context, users, data flows, agent features and intended use |
| **Measure** | Pilot metrics: secret-scanning hits, SAST findings in AI-assisted code, policy breaches, and review of a sample of logs |
| **Manage** | Controls, phased rollout, risk register, 90-day review, and a process for revoking access |

## ISO/IEC 42001 (AI management system) alignment

| Clause / Control area | Evidence in this review |
|---|---|
| AI policy | AI usage standard (file 04) |
| AI risk assessment | File 03 |
| AI system impact assessment | Intake and tiering (file 01) |
| Third-party / supplier relationships | Vendor security review triggered |
| Monitoring and measurement | Logging standard and pilot metrics |
