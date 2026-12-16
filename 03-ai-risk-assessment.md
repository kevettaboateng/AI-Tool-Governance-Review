# 3. AI Risk Assessment

Each risk is rated **inherent** (before controls) and **residual** (after the controls in file 04).
Scale: Likelihood × Impact, each rated 1–3. Ratings: 1–2 Low, 3–4 Medium, 6–9 High.
> **Note on residual ratings:** residual ratings are **projected**. They assume the controls in file 04 are implemented and operate effectively. They become confirmed only once the control testing in file 04 (Part D) has been done during the pilot.

| # | Risk | Description | Inherent | Key controls | Residual |
|---|---|---|---|---|---|
| R1 | **Sensitive data in prompts** | Engineers paste API keys, credentials, config files or test data with customer PII into prompts or chat | **High (9)** | Usage standard bans it; secret scanning on repos; pre-commit hooks; enterprise zero data retention; training | **Medium (3)** |
| R2 | **Vendor trains on our code** | Proprietary trading and API code is used to train the vendor's models and could surface for other customers | **High (6)** | Enterprise tier only; contract clause banning training; personal and free accounts blocked | **Low (2)** |
| R3 | **Insecure or faulty code** | Suggested code has vulnerabilities (injection, weak crypto, missing auth checks) or subtle logic errors in trading code | **High (6)** | All code goes through existing peer review, SAST and dependency scanning; no exemptions for AI-generated code | **Medium (3)** |
| R4 | **Prompt injection** | Hidden instructions in code comments, READMEs, issues or web pages manipulate the assistant, e.g. into adding malicious code or leaking context | **Medium (4)** | Agent mode off in phase 1; engineers review all changes; awareness training | **Low (2)** |
| R5 | **Excessive agency** | Agent mode runs terminal commands, changes many files or touches production credentials without enough human review | **High (6)** | Agent mode **disabled** at pilot stage; later enabled only in sandboxes, with command approval on and no production credentials on developer machines | **Low (2)** |
| R6 | **Hallucinated packages and APIs** | Assistant suggests packages that don't exist or are malicious lookalikes ("slopsquatting"), or uses library functions that don't exist | **Medium (4)** | Approved package registry or proxy; dependency scanning; review checklist item | **Low (2)** |
| R7 | **Licensing and IP** | Suggestions copy code under restrictive open-source licences | **Medium (3)** | Vendor's duplicate-code filter enabled; vendor IP indemnity on enterprise tier; licence scanning | **Low (2)** |
| R8 | **Shadow AI** | Engineers use unapproved AI tools or personal accounts with no controls or logging | **High (6)** | An approved tool available is the main fix; block known unapproved AI domains on managed devices; staff told about the approved option | **Medium (3)** |
| R9 | **Over-reliance and skills erosion** | Engineers accept suggestions without understanding them, especially in critical trading logic | **Medium (4)** | Training; reviewers can ask "explain this code"; critical code paths flagged for more review | **Medium (3)** |
| R10 | **Vendor outage or change** | Tool unavailable, or the model changes behaviour without notice | **Low (2)** | Not on the critical path, so engineers can work without it; vendor change notifications | **Low (1)** |

## Summary

| | Inherent | Residual |
|---|---|---|
| Overall | **High** | **Medium** |
| Top risks to watch | R1 data in prompts, R3 insecure code, R8 shadow AI | |

## Why "Medium" residual is acceptable
- The tool never makes decisions on its own in phase 1. **A human reviews every line before it ships.**
- The highest-impact risk (R2, training on our code) is **almost entirely removed** by the enterprise contract.
- **Not adopting** an approved tool has its own risk: engineers are likely to use **unapproved tools with no controls (R8)**. A governed tool is safer than shadow AI.
