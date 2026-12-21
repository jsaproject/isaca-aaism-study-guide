# ISACA AAISM (Advanced in AI Security Management) study guide

Domain breakdown, management decision frameworks, control reference, and practice questions for ISACA `AAISM`.

> Want to test your exam readiness? Try [20 free AAISM practice questions on PassIT](https://passitstudy.com/en/certifications/isaca_aaism/) with no sign-up, full explanations, and domain scoring. Also available in [Spanish](https://passitstudy.com/certifications/isaca_aaism/) and [Portuguese](https://passitstudy.com/pt-br/certifications/isaca_aaism/).

## Exam snapshot

| Field | Details |
| :--- | :--- |
| Exam | ISACA Advanced in AI Security Management (`AAISM`) |
| Questions | 90 multiple-choice |
| Time limit | 150 minutes (2.5 hours) |
| Passing score | 450 on a scaled 200 to 800 scale |
| Official page | [isaca.org/credentialing/aaism](https://www.isaca.org/credentialing/aaism) |

## Domain weights

ISACA frames AAISM from a security manager's perspective. Technical controls carry the largest single share (38%), yet answers still reward governance alignment, business risk appetite, and measurable accountability over ad-hoc engineering fixes.

| Domain | Weight | Core focus |
| :--- | :---: | :--- |
| 1. AI governance and program management | 31% | AI security strategy, charter and decision rights, policies, metrics, stakeholder alignment, third-party oversight |
| 2. AI risk management | 31% | AI asset inventory, threat modeling, risk assessment, bias and privacy risks, treatment plans, residual risk sign-off |
| 3. AI technologies and controls | 38% | Model lifecycle security, data protection, prompt and inference defenses, MLOps hardening, red teaming, incident response |

See [CHEATSHEET.md](./CHEATSHEET.md) for ISACA decision priorities, AI risk treatment choices, and lifecycle control tables.

## Management distinctions ISACA tests

1. Governance vs management. Governance sets direction, risk appetite, policies, and decision rights (usually board or executive steering committee). Management plans, builds, runs, and monitors the AI security program inside those boundaries.
2. FIRST / BEST / MOST IMPORTANT questions. When a scenario asks what a security manager should do first after discovering unapproved AI tools or a new regulation, check for assessment, inventory, or alignment with business objectives before jumping to blocking or buying a tool.
3. Residual risk ownership. The AI security manager advises and documents residual risk, but the business owner or senior management accepts or rejects residual risk in writing.
4. Vendor shared responsibility. Buying a SaaS AI feature does not transfer accountability. Your organization stays responsible for data classification, contract terms (no training on customer inputs), access controls, and monitoring outputs.

## Quick self-check questions

### 1. Missing decision rights on an AI steering committee
An enterprise AI security committee can recommend pausing a model deployment, yet has no formal authority to enforce a hold. A product team ships a high-risk credit model with unresolved prompt-leakage findings. What is the primary governance root cause?

- A) Lack of GPU capacity in the staging cluster
- B) Undefined decision rights and missing executive enforcement authority in the governance charter
- C) Using a proprietary model instead of an open-weights model
- D) Failing to encrypt public marketing brochures

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

Committees without clear charter authority and release-gate enforcement become advisory only. In ISACA governance scenarios, fixing decision rights and escalation paths addresses the root cause.

</details>

### 2. First action after discovering shadow AI usage
Network logs reveal that three business units have been pasting customer contracts into public generative AI web apps. What should the AI security manager do FIRST?

- A) Terminate employees who accessed the sites
- B) Assess the scope of exposed data, understand the business use cases driving adoption, and report risk exposure to leadership
- C) Disable outbound HTTPS across the entire company
- D) Train an in-house foundation model from scratch

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

ISACA favors risk-based assessment before disruptive action. Quantifying what data left the boundary and why teams needed the tool lets management contain exposure while provisioning an approved enterprise option.

</details>

### 3. Validating residual risk before production release
After applying input filtering, RAG ACLs, and rate limiting to a customer-facing LLM assistant, red-team tests still show a low probability of indirect prompt injection. Who must formally accept the remaining residual risk?

- A) The external penetration tester
- B) The accountable business owner or authorized executive
- C) The SOC Tier 1 analyst on duty
- D) The cloud billing administrator

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

Security managers analyze risk and design controls, while business leadership owns risk acceptance aligned to organizational risk appetite.

</details>

## Suggested 3-week study plan

- Week 1: AI governance charters, RACI, policy integration with ISO 42001 and NIST AI RMF, and KPI/KRI design.
- Week 2: AI threat modeling, vendor risk management, data privacy intersections, and risk treatment documentation.
- Week 3: Technical AI security controls (training pipelines, RAG, agents, monitoring, AI incident playbooks) plus 90-question timed mocks.

## Practice more

- Explained sample questions (no sign-up): [Read AAISM practice questions](https://passitstudy.com/en/certifications/isaca_aaism/practice/) ([ES](https://passitstudy.com/certifications/isaca_aaism/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/isaca_aaism/practice/))
- Free 20-question timed mock exam: [Start free AAISM practice exam](https://passitstudy.com/en/demo/isaca_aaism/#demo)
- Full AAISM study pack (577 explained questions, 120 flashcards, 43 cheatsheet cards, and study guide in EN/ES/PT, EUR 2.99 one-time): [PassIT AAISM page](https://passitstudy.com/en/certifications/isaca_aaism/)

## Related free study guides

[CompTIA SecAI+ (CY0-001)](https://github.com/jsaproject/comptia-secai-plus-study-guide) | [ISACA AAIA](https://github.com/jsaproject/isaca-aaia-study-guide) | [ISO/IEC 42001 Lead Implementer](https://github.com/jsaproject/iso-42001-lead-implementer-study-guide) | [IAPP CIPP/E](https://github.com/jsaproject/iapp-cippe-study-guide) | [Snowflake SnowPro Core (COF-C03)](https://github.com/jsaproject/snowflake-snowpro-core-cof-c03-study-guide) | [Databricks GenAI Engineer](https://github.com/jsaproject/databricks-genai-engineer-study-guide) | [HashiCorp Terraform Associate (004)](https://github.com/jsaproject/hashicorp-terraform-associate-004-study-guide) | [IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) | [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide)
