# AI-01 — Acceptable Use of Generative AI Policy

**Organisation:** TAVO FinTech (Pty) Ltd — fictional  
**Owner:** Information Security Lead, with Privacy / Legal review  
**Approver:** Executive Committee (scenario role)  
**Version:** 0.1 — Draft for review  
**Effective date:** Not effective; pending approval  
**Review:** At least annually and on material legal, supplier, technology or risk changes

## 1. Purpose
Set minimum requirements for responsible use of generative AI tools at TAVO while protecting personal information, customer and merchant data, confidential information, intellectual property and systems.

## 2. Scope
Applies to employees, contractors, temporary staff and third parties acting for TAVO who use generative AI or AI-enabled features for TAVO business. It covers browser services, desktop apps, IDE extensions, APIs, plugins, connectors and agents.

Claude and Cursor are candidate tools in this case study. Their mention does not mean either is approved. Approval must be specific to product, account tier, configuration, use case, data types, contract and user group.

## 3. Principles
- **Business purpose:** a defined, legitimate purpose is required.
- **Data minimisation:** supply the least information needed.
- **Privacy by design:** identify personal information and assess applicable POPIA requirements before processing.
- **Security by design:** use approved accounts and safeguards.
- **Human accountability:** a named person remains responsible for work products and decisions.
- **Transparency:** do not misrepresent AI-generated content where disclosure is required.
- **Traceability:** retain approval, risk, exception and review evidence.
- **Proportionality:** higher-risk use requires stronger review and monitoring.

## 4. Approved use only
Employees may use only tools and use cases recorded as approved in the AI Use-Case Register. Approval may be limited to named users, tasks, data classes and settings.

Until approved, employees may use public information or invented examples for personal learning only, provided other organisational rules are followed. They may not upload TAVO information or perform TAVO work on real data through an unapproved tool.

Potentially approvable low-risk examples:
- explain public programming concepts;
- draft generic documentation from synthetic examples;
- generate tests using invented data;
- suggest refactoring on synthetic code; and
- improve non-confidential text.

## 5. Prohibited information
Do not submit the following to public or otherwise unapproved AI tools:
- customer, merchant, employee or other data-subject personal information;
- account identifiers linked to a person, transaction histories or payment information;
- passwords, API keys, private keys, tokens, certificates or recovery codes;
- payment card security data or regulated payment credentials;
- special personal information or children's personal information;
- confidential source code, unreleased product designs, security architecture, vulnerability details or proprietary algorithms;
- non-public contracts, legal advice, board materials, internal financial information or strategy; and
- information subject to legal, client or contractual disclosure restrictions.

Removing a name does not necessarily anonymise information. Pseudonymised, masked or redacted data may remain personal information if a person can be identified using other information.

Restricted or confidential data may only be processed in a specifically approved controlled environment after documented necessity, lawful basis, privacy and security review, supplier and contractual review, transfer analysis and executive risk approval where required. This policy does not itself grant approval.

## 6. Tool and account requirements
Users must:
- use only approved product, account type and configuration;
- use TAVO-managed identities where required and available;
- enable MFA where supported;
- keep apps and extensions updated;
- review connected repositories, files, plugins, agents and permissions;
- avoid personal accounts for TAVO business unless authorised; and
- never bypass safeguards or use another person's account.

Do not assume that privacy modes, no-training settings, enterprise plans or vendor assurances eliminate all retention, processing, security or transfer risk. Verify actual terms, settings, exceptions, logs and contract commitments.

## 7. Prompt and context controls
Before prompting, check the business purpose, approved tool, classification, personal information, secrets, data minimisation and potential effect on a person or customer. Use synthetic or public examples wherever possible. Do not connect an AI tool to entire repositories, drives, mailboxes or datasets when a smaller approved scope is sufficient.

## 8. Output review
AI output is untrusted until reviewed. Users must verify facts against reliable sources; review code for security, correctness, licensing and maintainability; test queries and scripts safely; check for confidential or personal information; assess bias and harmful consequences where relevant; and obtain normal approval before use.

AI output must not independently approve transactions, change entitlements, determine credit eligibility, make a fraud finding, reject a customer or take another consequential action. Proposed automated or AI-assisted decisions affecting people require a separate legal, privacy, fairness and human-oversight assessment, including POPIA section 71 analysis where applicable.

## 9. Software development
AI-assisted code follows normal secure development and change-management controls. Do not submit proprietary code, secrets, production configurations, customer data or security-sensitive details to unapproved services. All AI-generated code requires competent peer review, testing, dependency/licence checks and security review appropriate to the change. AI must not approve or deploy its own code.

## 10. Records and monitoring
Maintain an AI tool register, use-case register, approvals, risk assessments, supplier reviews, exceptions, training records and evidence. Monitoring must be proportionate and lawful, with defined purposes, access restrictions and retention.

Wazuh may provide endpoint evidence, such as file changes, security configuration results and system events. It does not automatically inspect all prompts or outputs submitted to cloud AI services. Provider audit logs, identity controls, DLP or other controls may be needed.

## 11. Incident reporting
Immediately report suspected submission or disclosure of personal information, secrets, source code or restricted information to the Information Security incident channel and manager. Do not conceal, delete or independently investigate the event. Preserve details of tool, account, time, information type and affected records through the approved process.

The Information Officer / Privacy Lead and Information Security Lead assess containment, legal obligations, supplier notification and evidence. They determine whether POPIA section 22 notification is triggered. This policy does not replace the incident response plan.

## 12. Exceptions
Document exceptions before activity starts unless emergency procedures apply. State business need, rule, data, tool, users, duration, risk, controls, residual risk owner and expiry. Privacy, Security, Legal and data owners review as relevant. High or critical residual risk is escalated to the authorised executive. No exception can override law.

## 13. Non-compliance
Breaches may lead to access suspension, investigation, remediation or disciplinary action consistent with applicable law and TAVO procedures. Third-party breaches may trigger contractual remedies.

## 14. Approval record
| Version | Date | Change | Status |
|---|---|---|---|
| 0.1 | 7 December 2026 | Initial portfolio draft | Pending review |

**Approval status: Draft only. This policy is not approved or effective.**
