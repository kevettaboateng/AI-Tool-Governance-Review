# 5. Decision Memo

**To:** Head of Platform Engineering; Cyber GRC Lead; CISO; Legal
**Re:** AI tool review of Quillstack Assist (fictional AI coding assistant)
**AI risk tier:** 1, High
**Decision:** ✅ **Approve with conditions, as a phased rollout**

---

## Summary

Quillstack Assist can be rolled out to engineers in phases. The productivity benefit is real. The main risks are code or secrets leaving Harbourview, insecure suggestions reaching production, and engineers using unapproved tools instead. All three can be controlled with the vendor's enterprise settings, our existing secure-development pipeline and a clear usage standard.

**Projected residual risk: Medium**, to be confirmed through pilot control testing, which is within appetite for an internal tool with a human reviewing all output.

## Why not reject?
Engineers already know these tools exist. If no approved option is available, some will use personal accounts that have **no retention controls, no logging and default training on our code**. Rejecting the tool would likely **increase** risk.

## Why not approve without conditions?
The tool sees proprietary trading and brokerage code, and agent mode can act on its own. Without enterprise settings and guardrails, the impact of a single mistake, like a pasted API key or training on our code, would be too high.

## Conditions

### Before the pilot (phase 1: 20 engineers, 30 days)
| # | Condition | Owner |
|---|---|---|
| 1 | Enterprise contract signed: no training, zero retention, IP indemnity, EU hosting | Legal |
| 2 | Third-party vendor security review completed (SOC 2 Type II, sub-processors) | Cyber GRC |
| 3 | SSO enforced; free and personal accounts blocked | IT |
| 4 | Agent mode disabled | Platform Engineering |
| 5 | Secret scanning and pre-commit hooks on all pilot repos | Security Engineering |
| 6 | Usage standard published; pilot users complete training | Cyber GRC |
| 7 | Admin logs forwarded to SIEM | Security Ops |

### Before wider rollout (phase 2: all engineers)
| # | Condition | Owner |
|---|---|---|
| 8 | Pilot review shows no unresolved data incidents and no rise in SAST findings | Cyber GRC + Engineering |
| 9 | First control tests passed (see file 04, Part D) | Cyber GRC |

### Before agent mode is considered (phase 3)
| # | Condition | Owner |
|---|---|---|
| 10 | Separate review: sandboxed environments only, command approval on, no production credentials reachable | Cyber GRC + Platform |

## Pilot success measures
- 0 confirmed incidents of customer data in prompts
- Secret-scanning alerts on AI-assisted commits investigated within 24 hours
- No measurable increase in SAST or high-severity findings compared with the baseline
- ≥90% of pilot users say the usage standard is clear (short survey)

## Sign-off and review

| Role | Responsibility |
|---|---|
| Business owner | Head of Platform Engineering (accepts residual risk) |
| Risk owner | Cyber GRC Lead |
| Approver | CISO |
| **Next review** | **90 days after go-live**, then every year, or sooner if the vendor, model, features or use change |

**When to reassess straight away:** the vendor changes its data terms, a material security incident at the vendor, agent mode is requested, or the tool is proposed for customer-facing or decision-making use, which would change the EU AI Act classification.
