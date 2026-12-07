# 4. Controls and AI Usage Standard

## Part A: Technical and administrative controls

| Control | Type | Risk(s) | Owner |
|---|---|---|---|
| Enterprise tier only; free and personal accounts blocked | Preventive | R2, R8 | IT |
| Zero data retention and no-training setting enforced in admin console | Preventive | R1, R2 | IT / Security |
| Contract clause: no training on customer content; IP indemnity | Preventive | R2, R7 | Legal |
| SSO-only access; access removed through the leaver process | Preventive | R8 | IT / IAM |
| Agent mode disabled (phase 1) | Preventive | R4, R5 | Platform Engineering |
| Secret scanning and pre-commit hooks on all repos | Detective / Preventive | R1 | Security Engineering |
| Peer review, SAST, dependency and licence scanning on **all** code | Detective | R3, R6, R7 | Engineering |
| Approved package registry / proxy | Preventive | R6 | Platform Engineering |
| Block known unapproved AI tool domains on managed devices | Preventive | R8 | IT / Security |
| Mandatory AI usage training before access (also covers AI literacy) | Directive | R1, R4, R9 | Cyber GRC |
| Admin audit logs forwarded to SIEM | Detective | R1, R8 | Security Ops |

## Part B: AI usage standard for engineers (summary)

### ✅ Approved uses
- Generating, refactoring and explaining code in Harbourview repositories
- Writing unit tests and documentation
- Debugging with **sanitised** error messages
- Learning unfamiliar languages or libraries

### ⛔ Prohibited uses
- Pasting **secrets**: API keys, passwords, tokens, private keys or connection strings
- Pasting **customer data** or production data of any kind, including in logs or test data
- Using **personal or free AI accounts** for Harbourview work
- Using agent mode, or giving the tool access to **production systems or credentials**
- Committing AI-generated code **without understanding it** and without the normal review
- Using the tool to build **customer-facing AI features or decision logic** without a separate AI review

### ⚠️ Use with care
- **Trading, payments and authentication code:** call out AI-assisted changes in the pull request so reviewers know
- **New dependencies suggested by AI:** check the package exists and is from the approved registry
- **Content from outside sources** (issues, web pages, third-party READMEs) loaded into context: watch for prompt injection

### If something goes wrong
If you accidentally paste a secret or customer data into the tool, **report it to Security straight away**. You won't be blamed for reporting it. The secret will be rotated and the incident logged.

## Part C: AI logging and evidence standard

| What's logged | Where | Kept for | Used for |
|---|---|---|---|
| User sign-ins and seat assignments | Vendor admin console → SIEM | 12 months | Access reviews, finding shadow usage |
| Admin setting changes (retention, training, agent mode) | Vendor admin console → SIEM | 12 months | Spotting unauthorised changes to key controls |
| Feature usage (chat, completions, agent mode) | Vendor usage reports | 12 months | Pilot metrics, adoption, policy compliance |
| Secret-scanning alerts on AI-assisted commits | Code platform → SIEM | 12 months | Measuring R1 |
| Training completion | Learning platform | Length of employment | AI literacy evidence |

> **Note on prompt content:** zero data retention means prompt contents are **not** stored by the vendor. That's a deliberate trade-off: less data exposure, but less ability to investigate. Detection depends on secret scanning and usage logs.

## Part D: Control testing plan

| Control | Test | Frequency | Evidence |
|---|---|---|---|
| Zero retention and no-training settings | Screenshot of admin console settings; check against contract | Quarterly | Screenshot + config export |
| Personal accounts blocked | Try signing in with a personal account from a managed device | Quarterly | Test record |
| Agent mode disabled | Check admin policy; sample 5 users' editor settings | Quarterly | Policy export |
| Training before access | Reconcile active seats against training records | Monthly during pilot | Reconciliation report |
| Logs reaching SIEM | Confirm events from the last 7 days are in the SIEM | Monthly | SIEM query result |
