# ISACA AAISM quick cheatsheet

High-frequency governance, risk, and technical control references for ISACA Advanced in AI Security Management (`AAISM`).

## 1. ISACA scenario order of operations

| Scenario trigger | Best first step |
| :--- | :--- |
| New AI initiative proposed | Align with business objectives, classify data sensitivity, run initial risk and impact assessment |
| Shadow AI discovered | Inventory tools and data flows, evaluate risk exposure, provide approved alternative alongside policy |
| Critical model vulnerability reported | Contain or isolate affected endpoint/tool, assess business impact, follow incident response plan |
| New AI regulation announced | Perform gap analysis against current inventory and governance controls |
| Control cannot eliminate a risk completely | Quantify residual risk, document compensating controls, obtain formal business owner sign-off |

## 2. KPI vs KRI in an AI security program

| Metric type | Purpose | Examples |
| :--- | :--- | :--- |
| KGI (Key Goal Indicator) | Measures whether governance goals were met | 100% of high-risk AI systems registered and approved prior to production |
| KPI (Key Performance Indicator) | Measures control operating effectiveness | Percentage of AI models passing pre-release red teaming; mean time to revoke compromised API keys |
| KRI (Key Risk Indicator) | Early warning of rising exposure | Spike in blocked DLP uploads to public AI sites; rising model drift or prompt-injection attempt rate |

## 3. AI lifecycle security controls

| Lifecycle stage | Primary threats | Required management controls |
| :--- | :--- | :--- |
| Data collection & prep | Poisoning, unconsented PII, copyright infringement | Provenance records, data minimization, access control, integrity checksums |
| Training & fine-tuning | Backdoors, weight theft, insecure dependencies | Isolated build environments, signed artifacts, AI-BOM, experiment tracking |
| Validation & red teaming | Hallucinations, bias, jailbreaks, unsafe tool calls | Adversarial test suites, subgroup fairness checks, formal release gate |
| Deployment & inference | Prompt injection, extraction, DoS, cross-tenant leaks | API authentication, rate limits, tenant-scoped RAG ACLs, output validation |
| Monitoring & retirement | Concept drift, stale permissions, forgotten endpoints | Drift alerts, periodic access reviews, secure model and training-data disposal |

## 4. Third-party AI vendor checklist

- Contractual zero-retention and opt-out from using enterprise prompts or files to train shared vendor models.
- Sub-processor transparency and geographic data residency guarantees.
- Independent assurance reports (SOC 2 Type II, ISO/IEC 27001, ISO/IEC 42001) and right-to-audit clauses.
- Incident notification SLAs covering model breaches, data leakage, and upstream supply-chain compromises.
- Exit plan specifying data deletion and model portability.

Practice these scenarios with [20 free AAISM questions on PassIT](https://passitstudy.com/en/demo/isaca_aaism/#demo).
