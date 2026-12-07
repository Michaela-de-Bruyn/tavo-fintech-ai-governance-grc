# Project Charter — AI Governance Process Improvement

**Status:** Draft | **Version:** 0.1 | **Sponsor:** Fictional TAVO Executive Committee

## Problem
TAVO employees are adopting generative AI for coding, analysis and drafting faster than governance is developing. There is no consistent process for defining permitted information, approving tools and use cases, assessing suppliers, assigning accountability, monitoring use or responding to accidental disclosure.

## Objective
Design a proportionate AI governance process that enables legitimate productivity benefits while managing privacy, security, legal, supplier and operational risks.

## Deliverables

| Deliverable | Acceptance indicator |
|---|---|
| Current-state assessment | Assumed workflow and gaps documented |
| AI Acceptable Use Policy | Scope, roles, prohibited data, review and escalation defined |
| Data handling standard | Classification and prompt/output rules defined |
| Approval procedure | Intake, review, decision, exceptions and reapproval defined |
| POPIA screening | Relevant provisions and legal questions identified |
| AI risk register | Owner, cause, impact, rating and treatment recorded |
| Control matrix | Risks mapped to controls, evidence and tests |
| Supplier review | Claude/Cursor evidence gaps visible |
| Wazuh lab | Synthetic endpoint tests produce reviewable evidence |
| Assurance report | Conclusions distinguish evidence, assumptions and limitations |

## Scope
In scope: employee AI use, Claude and Cursor as candidate tools, development/analysis/documentation, data handling, POPIA screening, supplier due diligence, output review, Wazuh endpoint monitoring and control testing.

Out of scope initially: production AI deployment, real personal information in prompts, live credit/fraud decisions, actual vendor approval, legal opinion, certification and production SOC implementation.

## Success measures
All discovered use cases recorded; no business use before approval; supplier review before approval; users pass data classification scenarios; exceptions have owners/due dates; Wazuh lab endpoint reports; tests have date, source, result, reviewer and limitations. These are design targets, not measured performance.

## Stages
1. Define context and current-state assumptions.
2. Draft policy and data standard.
3. Design approval workflow and RACI.
4. Complete privacy screening, risks and supplier review.
5. Deploy Wazuh lab.
6. Test and capture evidence.
7. Report findings and remediation.

No requester may approve their own use case. Legal interpretation and operational adoption require qualified review.
