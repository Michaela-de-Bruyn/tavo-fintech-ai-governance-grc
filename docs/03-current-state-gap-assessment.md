# Current-State Gap Assessment — AI Use at TAVO

**Status:** Initial scenario assessment; assumptions to validate | **Version:** 0.1

This is an assumed fictional workflow, not a result of interviews, audit or technical review.

## Assumed process
1. Employee identifies a task suitable for AI.
2. Employee independently chooses a tool.
3. Employee chooses context, code or information to submit.
4. Output is used in a work product.
5. A manager may review work, but no consistent AI-specific approval/evidence trail exists.

## Gap assessment

| ID | Area | Assumed gap | Risk | Improvement |
|---|---|---|---|---|
| G-01 | Inventory | No central AI tool register | Shadow AI | Central tool/use-case register |
| G-02 | Purpose | No required intake | Unsuitable use | Document purpose and owner |
| G-03 | Classification | No prompt data rules | Data disclosure | Data standard and training |
| G-04 | Privacy | No consistent POPIA screen | Unlawful/incompatible processing | Purpose, legal basis, rights and transfer review |
| G-05 | Supplier | No standard review | Unknown retention/location/security | Due diligence and contracts |
| G-06 | Access | Tool access may be unmanaged | Excessive access | Managed identity, MFA and review |
| G-07 | Output | No AI-specific validation | Errors/insecure code | Human review and testing |
| G-08 | Monitoring | Limited AI/endpoint evidence | Weak detection | Define logs, Wazuh scope and provider evidence |
| G-09 | Incidents | No AI exposure route | Delayed containment | Update incident response |
| G-10 | Accountability | Unclear decision ownership | Unapproved risk | RACI and escalation |

## Target state
Requester submits use case. Business owner confirms purpose and necessity. Data classes, inputs, outputs and downstream decisions are identified. Privacy, Legal, Security, Procurement and data owners review according to risk. Authorised approver records the decision and conditions. Approved use is monitored and periodically reviewed.

## Validation
In a real engagement, validate with interviews, policies, inventories, supplier agreements, configuration, training records and tests. Record “not evidenced” where evidence is absent; do not infer absence solely from missing documents.
