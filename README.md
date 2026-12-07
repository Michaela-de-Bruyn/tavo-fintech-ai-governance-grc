# TAVO FinTech | AI Governance, Privacy & Security Assurance

A practical Governance, Risk and Compliance (GRC) case study for a fictional South African fintech. The project designs an organisational process for the safe use of generative AI tools such as **Claude** and **Cursor**, with **POPIA** and security assurance at its centre.

> **Case study:** TAVO FinTech (Pty) Ltd — fictional organisation  
> **Project status:** Initial governance baseline — draft for review  
> **Version:** 0.2  
> **Last updated:** 7 December 2026  
> **Security monitoring platform:** Wazuh

All company details, systems, staff, risks, records and test evidence are fictional or synthetic. Nothing here represents a real organisation, legal opinion, audit, certification assessment or claim that TAVO complies with POPIA or any standard.

## The business problem

TAVO employees are adopting generative AI to speed up software development, analysis, documentation and day-to-day work. The case study assumes the organisation has not yet established consistent rules for:

- what information employees may submit to AI tools;
- whether personal information, customer transaction data or confidential source code may be shared;
- how tools and suppliers are assessed before use;
- how prompts, outputs, retention, training settings and cross-border processing are governed;
- who approves use cases and accepts residual risk; and
- how the organisation monitors, evidences and tests controls.

The project treats this as a process-improvement problem: move from informal, inconsistent AI use to a defined, risk-based and auditable governance process.

## Project objective

Design and demonstrate an AI governance operating model that enables proportionate business use of AI while protecting personal information, confidential business information, intellectual property and TAVO's technology environment.

The project will establish an AI inventory and approval workflow; define an AI Acceptable Use Policy and data-handling standard; screen use cases for POPIA and security risks; maintain risk and control registers; assess suppliers; deploy a small Wazuh lab; and test selected controls.

## The fictional organisation

TAVO is a fictional South African fintech providing digital payment services, merchant payment processing, digital wallets and SME financial products. Its assumed operations include customer onboarding, support, software development, transaction operations, fraud monitoring and finance.

Claude and Cursor are candidate tools in the case study, not approved suppliers. No real customer information or confidential business data will be used.

See [Company Profile](docs/01-company-profile.md) and [Project Charter](docs/02-project-charter.md).

## Repository map

| Area | Purpose |
|---|---|
| [Company profile](docs/01-company-profile.md) | Fictional company, services, data and technology assumptions |
| [Project charter](docs/02-project-charter.md) | Problem, objectives, scope, deliverables and success measures |
| [Current-state gap assessment](docs/03-current-state-gap-assessment.md) | Assumed process gaps and target-state improvements |
| [Target operating model](docs/04-target-operating-model.md) | Future-state AI approval and monitoring workflow |
| [Process improvement measures](docs/05-process-improvement-measures.md) | Proposed metrics and continual improvement cycle |
| [AI Acceptable Use Policy](governance/01-ai-acceptable-use-policy.md) | Permitted use, prohibited data, human review and incidents |
| [AI Data Handling Standard](governance/02-ai-data-handling-standard.md) | Classification and prompt/output handling rules |
| [AI Use-Case Approval Procedure](governance/03-ai-use-case-approval-procedure.md) | Intake, privacy/security review, approval and exceptions |
| [Roles and RACI](governance/04-roles-and-raci.md) | Accountability and decision rights |
| [Employee pre-flight checklist](governance/05-ai-employee-checklist.md) | Practical prompts and output safety check |
| [POPIA screening assessment](privacy/01-popia-screening-assessment.md) | Preliminary privacy issue-spotting and next steps |
| [AI risk register](risk/ai-risk-register.csv) | Illustrative risks, ratings, owners and treatments |
| [AI control matrix](controls/ai-control-matrix.csv) | Control objectives, owners, evidence and tests |
| [AI use-case register](registers/ai-use-case-register.csv) | Candidate tools and use cases with approval status |
| [AI tool register](registers/ai-tool-register.csv) | Tool inventory and review status |
| [Exception register](registers/exception-register.csv) | Policy exception tracking |
| [Evidence register](registers/evidence-register.csv) | Evidence references and status |
| [Claude and Cursor supplier due diligence](vendors/ai-tool-vendor-due-diligence.md) | Product-specific privacy/security evidence requests |
| [Wazuh lab design](wazuh/README.md) | Architecture, hosting options and monitoring limitations |
| [Wazuh lab test plan](wazuh/lab-test-plan.md) | Practical endpoint monitoring test cases |
| [Control testing plan](assurance/control-testing-plan.md) | Design and operating-effectiveness test approach |
| [Frameworks and sources](references/frameworks-and-sources.md) | POPIA, ISO, NIST and official Wazuh references |

## Framework and legal reference points

- **Protection of Personal Information Act 4 of 2013 (POPIA):** accountability, lawful processing, purpose limitation, openness, security safeguards, operator arrangements, security compromises, data-subject rights, automated decision-making and transborder information flows.
- **ISO/IEC 42001:2023:** AI management system reference.
- **ISO/IEC 27001:2022:** information security management system reference.
- **NIST AI Risk Management Framework 1.0:** Govern, Map, Measure and Manage functions.
- **Wazuh:** open-source endpoint security monitoring platform used for the technical lab.

Mappings are indicative and must be checked against licensed standard text and legal advice before formal use. A mapping does not demonstrate compliance or certification.

## Wazuh: practical monitoring scope

Wazuh will support endpoint security assurance through log collection, File Integrity Monitoring (FIM), Security Configuration Assessment (SCA), system inventory and vulnerability detection.

The first lab will monitor a controlled Windows endpoint using synthetic test data. The central Wazuh stack should run on separate, appropriately sized Linux infrastructure. The project author's laptop has 8 GB total RAM, while Wazuh recommends 4 vCPU, 8 GiB RAM and 50 GB storage for its small all-in-one quickstart. The full stack is therefore not the recommended local setup.

Wazuh Cloud offers a temporary 14-day trial, while the self-hosted platform is free and open source. The cloud trial is not a permanent free tier; check trial and billing terms before activation.

**Important limitation:** Wazuh does not, by itself, inspect every prompt submitted to cloud-based Claude or Cursor, determine whether information was pasted into a prompt, or prove provider-side retention, training or cross-border processing. Those risks need complementary supplier, identity, DLP and provider-side controls.

See [Wazuh Lab Design](wazuh/README.md).

## Delivery approach

1. Establish business context, roles and process assumptions.
2. Assess current-state gaps and define the target process.
3. Draft the policy, data standard, approval procedure and RACI.
4. Complete POPIA screening, supplier due diligence and risk assessment.
5. Deploy and configure the Wazuh lab.
6. Test controls and capture synthetic evidence.
7. Report findings, remediation and management recommendations.

## Ground rules

- Use only fictional or synthetic data in prompts, test files, screenshots and evidence.
- Never commit credentials, API keys, personal information, customer records or confidential employer material.
- Do not connect real Claude or Cursor accounts to the lab using business data.
- Do not treat AI-generated output as approved advice, code or a control conclusion without human review.
- Record assumptions, evidence, test limitations and unresolved findings honestly.
- Keep draft, approved, implemented and tested states distinct.
- Re-check legislation, supplier terms, product settings and framework versions before relying on them.

## Initial project status

This is the initial governance baseline. The policy, data standard, approval workflow, risk register, control matrix, supplier due-diligence checklist and Wazuh lab plan are draft artefacts. No Wazuh installation, endpoint onboarding, supplier approval, control operation or POPIA compliance assessment is claimed as completed.

The next practical stage is to review the draft policy and data classification, select the Wazuh hosting option, then build the lab and capture synthetic test evidence.

## Disclaimer

This is an educational portfolio project. TAVO FinTech is fictional. The material is not legal advice, an official POPIA assessment, formal audit, ISO implementation claim, certification or production-ready security design. A real organisation must obtain appropriate legal, privacy, security and procurement review before adopting similar documents.

---

*Maintain version history and support material changes with rationale, review and evidence.*
