# AI Governance Roles and RACI

**Version:** 0.1 — Draft | **Purpose:** Clarify accountability in the fictional TAVO case study.

## Roles
- **Executive Committee / delegated executive:** approves policy, risk appetite and material residual risks.
- **Business Use-Case Owner:** accountable for purpose, necessity and business outcomes.
- **Information Officer (IO):** information governance and applicable POPIA oversight in the scenario.
- **Privacy / Legal Lead:** privacy, lawful basis, rights, operator terms, transfer and automated decision advice.
- **Information Security Lead:** technical risk, safeguards, incident handling and monitoring.
- **Data Owner:** classifies information and approves use and access.
- **Procurement:** supplier due diligence and contract lifecycle.
- **Engineering Manager:** secure development, code review and technical deployment.
- **GRC Coordinator:** registers, evidence, approvals, exceptions and review schedule.
- **Employee / Contractor:** complies with policy, protects information and reports incidents.

A formal Information Officer or Deputy Information Officer appointment must follow the applicable legal and organisational process. This RACI does not constitute an appointment.

## RACI
R = Responsible; A = Accountable; C = Consulted; I = Informed.

| Activity | Exec | Business owner | IO / Privacy | InfoSec | Data owner | Procurement | GRC |
|---|---|---|---|---|---|---|---|
| Approve AI policy | A | C | C | R | I | I | R |
| Submit use case | I | A/R | C | C | C | I | I |
| Classify information | I | C | C | C | A/R | I | I |
| Privacy screening | I | C | A/R | C | C | C | R |
| Security review | I | C | C | A/R | C | C | I |
| Supplier review | I | C | C | C | I | A/R | C |
| Approve low/medium use case | I | A | C | C | C | C | R |
| Accept high residual risk | A | R | C | C | C | I | C |
| Monitor use and access | I | A | C | R | C | I | R |
| Incident response | I | C | C | A/R | C | C | I |
| Maintain registers | I | C | C | C | C | C | A/R |
| Annual policy review | A | C | R | R | C | C | R |

Final delegated approval limits must be set by management. Validate segregation of duties before operational adoption.
