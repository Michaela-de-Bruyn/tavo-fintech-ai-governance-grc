# TAVO FinTech | AI Governance, Privacy & Security Assurance

A practical Governance, Risk and Compliance (GRC) case study for a fictional South African fintech. The project designs an organisational process for the safe use of generative AI tools such as **Claude** and **Cursor**, with **POPIA** and security assurance at its centre.

> **Case study:** TAVO FinTech (Pty) Ltd — fictional organisation  
> **Project status:** Initial governance baseline — draft for review  
> **Version:** 0.1  
> **Last updated:** 7 December 2026  
> **Security monitoring platform:** Wazuh

All company details, systems, staff, risks, records and test evidence in this repository are fictional or synthetic. Nothing here represents a real organisation, a legal opinion, an audit, a certification assessment or a claim that TAVO complies with POPIA or any standard.

## 1. The business problem

TAVO employees are adopting generative AI to speed up software development, analysis, documentation and day-to-day work. The organisation has not yet established consistent rules for:

- what information employees may submit to AI tools;
- whether personal information, customer transaction data or confidential source code may be shared;
- how tools and suppliers are assessed before use;
- how prompts, outputs, retention, training settings and cross-border processing are governed;
- who approves use cases and accepts residual risk; and
- how the organisation monitors, evidences and tests the controls.

The project treats this as a process-improvement problem: move from informal, inconsistent AI use to a defined, risk-based and auditable AI governance process.

## 2. Project objective

Design and demonstrate an AI governance operating model that enables proportionate business use of AI while protecting personal information, confidential business information, intellectual property and the security of TAVO's technology environment.

The project will:

1. establish an AI inventory and approval workflow;
2. define an AI Acceptable Use Policy and AI Data Handling Standard;
3. screen AI use cases for POPIA and information-security risks;
4. maintain an AI risk register and control matrix;
5. assess AI suppliers and tool configurations before approval;
6. implement a small Wazuh lab to collect endpoint security evidence; and
7. test selected controls and document gaps, exceptions and remediation.

## 3. Case study organisation

TAVO is a fictional South African fintech providing digital payment services, merchant payment processing, digital wallets and SME financial products. Its assumed operating environment includes customer onboarding, support, software development, transaction operations, fraud monitoring and finance.

The scenario includes developer and productivity use of Claude and Cursor. Tool names are case-study scope choices, not evidence that either product has been approved by TAVO.

See [Company Profile](docs/01-company-profile.md) and [Project Charter](docs/02-project-charter.md).

## 4. Repository map

| Area | Purpose |
|---|---|
| [Business context](docs/01-company-profile.md) | Fictional company, services, data and technology assumptions |
| [Project charter](docs/02-project-charter.md) | Problem, objectives, scope, deliverables and success measures |
| [Current-state assessment](docs/03-current-state-gap-assessment.md) | Assumed process gaps and target-state process |
| [AI governance policy](governance/01-ai-acceptable-use-policy.md) | Rules for approved AI use, prohibited data and human review |
| [Data handling standard](governance/02-ai-data-handling-standard.md) | Data classification and prompt/output handling rules |
| [Approval procedure](governance/03-ai-use-case-approval-procedure.md) | Intake, privacy/security review, approval and exception process |
| [Roles and RACI](governance/04-roles-and-raci.md) | Accountability and decision rights |
| [POPIA screening](privacy/01-popia-screening-assessment.md) | Initial privacy screening and legal reference points |
| [AI risk register](risk/ai-risk-register.csv) | Illustrative risks, inherent/residual ratings and treatments |
| [Control matrix](controls/ai-control-matrix.csv) | Control objectives, owners, evidence and framework mapping |
| [Vendor due diligence](vendors/ai-tool-vendor-due-diligence.md) | Supplier review questions for Claude and Cursor |
| [Wazuh lab](wazuh/README.md) | Lab architecture, scope and realistic monitoring boundaries |
| [Wazuh test plan](wazuh/lab-test-plan.md) | Practical endpoint monitoring test cases |
| [Assurance plan](assurance/control-testing-plan.md) | Control test approach, evidence and reporting |
| [Framework references](references/frameworks-and-sources.md) | Primary legislation, standards and product documentation |

## 5. Framework and legal reference points

The case study uses the following as reference points:

- **Protection of Personal Information Act 4 of 2013 (POPIA):** particularly accountability, lawful processing, purpose limitation, openness, security safeguards, operator arrangements, compromise notification, data-subject participation, automated decision-making and transborder information flows.
- **ISO/IEC 42001:2023:** AI management system reference.
- **ISO/IEC 27001:2022:** information security management system reference.
- **NIST AI Risk Management Framework (AI RMF) 1.0:** Govern, Map, Measure and Manage functions. NIST has indicated that AI RMF 1.0 is under revision; the project records it as a baseline reference and will review updates.
- **Wazuh:** open-source security monitoring platform used for the technical lab.

Mappings are indicative and must be checked against the licensed standard text and legal advice before operational use. A control mapping, Wazuh alert or completed lab test does **not** establish legal compliance or certification.

## 6. Wazuh: what it will and will not demonstrate

Wazuh will support endpoint security assurance through capabilities such as log collection, File Integrity Monitoring (FIM), Security Configuration Assessment (SCA), system inventory and vulnerability detection.

The lab will use synthetic data and a controlled endpoint. It will test whether selected endpoint events and configuration changes generate useful evidence.

**Important limitation:** Wazuh does not, by itself, inspect every prompt submitted to cloud-based Claude or Cursor, determine whether personal information was pasted into a prompt, or enforce the AI policy inside those services. Those risks require complementary controls such as approved enterprise configurations, supplier due diligence, identity and access controls, user training, data-loss prevention or a suitably governed gateway, plus provider audit logs where available.

See [Wazuh Lab Design](wazuh/README.md).

## 7. Delivery approach

| Stage | Outcome |
|---|---|
| 1. Establish context | Fictional organisation, process map, stakeholders and assumptions |
| 2. Assess gaps | Document current-state weaknesses and target-state controls |
| 3. Design governance | Draft policy, data standard, approval process and RACI |
| 4. Assess risk and privacy | POPIA screening, AI risk register and supplier due diligence |
| 5. Implement lab controls | Wazuh deployment, endpoint onboarding and test configuration |
| 6. Test and evidence | Control tests, evidence register, exceptions and findings |
| 7. Report and improve | Management report, prioritised remediation and policy review |

## 8. Ground rules

- Use only fictional or synthetic data in prompts, test files, screenshots and evidence.
- Never commit credentials, API keys, personal information, customer records or confidential employer material.
- Do not connect real Claude or Cursor accounts to the lab using business data.
- Do not treat AI-generated output as approved advice, code or a control conclusion without human review.
- Record assumptions, evidence, test limitations and unresolved findings honestly.
- Keep draft, approved, implemented and tested states distinct.
- Re-check legislation, supplier terms, product settings and framework versions before relying on them.

## 9. Initial project status

This first repository baseline establishes the fictional business context and draft governance artefacts. No Wazuh installation, endpoint onboarding, control operation, supplier approval or compliance assessment is claimed as completed.

The next practical activity is to review the draft policy and data classification with the case-study stakeholders, then build the Wazuh lab and capture synthetic test evidence.

## 10. Disclaimer

This is an educational portfolio project. TAVO FinTech is fictional. The material is not legal advice, an official POPIA assessment, a formal audit, an ISO implementation claim, a certification, or a production-ready security design. Any real organisation must obtain appropriate legal, privacy, security and procurement review before adopting similar documents.

---

*Maintained as a learning and assurance portfolio. Changes should be version-controlled and supported by rationale and evidence.*
