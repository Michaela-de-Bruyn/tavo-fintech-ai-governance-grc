# Target Operating Model — AI Use-Case Governance

**Status:** Proposed target process | **Version:** 0.1  
**Process owner:** GRC / AI Governance Coordinator  
**Accountable executive:** CIO or delegated executive (scenario role)

## 1. Purpose

Establish one repeatable process for requesting, assessing, approving, using, monitoring and retiring AI tools and use cases. The process aims to enable low-risk activity without bypassing privacy, security, supplier and accountability controls.

## 2. Current-state and target-state comparison

| Process element | Assumed current state | Proposed target state |
|---|---|---|
| Tool selection | Employee selects a tool independently | Tool must be listed and assessed |
| Business purpose | Informal / not recorded | Intake form identifies purpose, owner and benefit |
| Data handling | Employee decides what to submit | Classification and minimum-data rules apply |
| Privacy | No consistent screening | POPIA screening before personal information processing |
| Supplier review | Not consistently evidenced | Supplier due diligence and contract review |
| Approval | Manager review may be informal | Named approver, conditions and expiry recorded |
| Output validation | Depends on individual | Human review, testing and accountability required |
| Monitoring | Limited visibility | Approved logs and endpoint/security evidence |
| Exceptions | No central record | Time-limited exception with risk owner and expiry |
| Reassessment | Ad hoc | Annual and event-driven review |

The current state is an invented case-study assumption. It must not be described as an observed fact about a real organisation.

## 3. Target process

~~~mermaid
flowchart TD
 A[Employee identifies business need] --> B[Submit AI use-case request]
 B --> C[Business owner validates purpose and necessity]
 C --> D[Classify inputs, outputs and data subjects]
 D --> E{Personal, confidential or restricted data?}
 E -- Yes --> F[Privacy, Legal and Data Owner review]
 E -- No --> G[Security and supplier review]
 F --> G
 G --> H[Rate risk and define controls]
 H --> I{Residual risk acceptable?}
 I -- No --> J[Reject, redesign or executive escalation]
 I -- Yes --> K[Authorised approval with scope and conditions]
 K --> L[Configure tool and onboard approved users]
 L --> M[Human review, logging and control monitoring]
 M --> N[Periodic review and renewal]
 N --> O{Material change or incident?}
 O -- Yes --> B
 O -- No --> M
~~~

## 4. Process stages, inputs and outputs

| Stage | Responsible role | Key activity | Required record / output |
|---|---|---|---|
| 1. Request | Requester | Describe purpose, tool, users, inputs and outputs | AI use-case intake |
| 2. Business assessment | Business owner | Confirm need, benefit, alternatives and owner | Business justification |
| 3. Data assessment | Data owner | Classify information and confirm permitted use | Data classification |
| 4. Privacy assessment | IO / Privacy / Legal | Assess POPIA questions, data subjects, purpose, transfers and decisions | Privacy screening / impact assessment |
| 5. Security assessment | Information Security | Review access, integrations, endpoints, secrets, logging and incident controls | Security assessment |
| 6. Supplier assessment | Procurement / Legal | Review terms, subprocessors, locations, security and exit | Vendor due-diligence record |
| 7. Risk decision | Delegated approver | Review residual risk and conditions | Approval / rejection / deferral |
| 8. Enablement | Tool administrator / Engineering | Configure approved tier, access and safeguards | Access and configuration evidence |
| 9. Operation | Business owner / users | Use within scope; validate material outputs | Review and usage evidence |
| 10. Assurance | GRC / Security / Privacy | Monitor, sample, test, manage incidents and review | Control tests, findings and actions |
| 11. Renewal or retirement | Business owner / approver | Renew, amend, suspend or decommission use | Renewal or closure record |

## 5. Decision gates

- **Gate 1 — Business need:** no clear owner or purpose means return or reject the request.
- **Gate 2 — Data permissibility:** no personal or confidential information enters an AI service until the specific workflow, provider and protections are approved.
- **Gate 3 — Privacy and legal:** personal information use requires appropriate POPIA review; section 71 and section 72 questions are escalated where relevant.
- **Gate 4 — Supplier and security:** unresolved critical supplier or security gaps prevent approval.
- **Gate 5 — Residual risk:** approval must come from a person with delegated authority; requesters cannot approve their own requests.
- **Gate 6 — Ongoing assurance:** material changes, incidents or control failures trigger reassessment or suspension.

## 6. Service targets and performance measures

Proposed internal targets for this fictional case study:
- Acknowledge a complete standard request within 3 business days.
- Complete a low-risk assessment within 10 business days after complete information is received.
- Report suspected AI-related data exposure immediately through the incident process.
- Review approved use cases at least annually and on material change.
- Remove or amend access when approval expires or a user leaves.

These are proposed internal targets, not statutory time limits. Legal notification requirements must be assessed independently.

Track:
- percentage of known use cases in the register;
- percentage approved before use;
- percentage with current supplier review;
- overdue privacy/security actions;
- policy training completion and assessment results;
- overdue exceptions and use-case reviews;
- Wazuh agent health and executed lab tests; and
- incidents, near misses and repeat findings.

## 7. Required registers and records

- AI tool register
- AI use-case register
- AI risk register
- AI control matrix
- Supplier due-diligence register / evidence
- Privacy screening and impact assessment
- Approval and exception register
- Training and acknowledgement record
- Monitoring and incident evidence
- Control testing and remediation log

## 8. Wazuh's place in the process

Wazuh supports the monitoring and assurance stages by collecting selected endpoint events and producing evidence from FIM, SCA, inventory and vulnerability capabilities. It does not replace use-case approval, POPIA assessment, supplier due diligence, prompt-level DLP or provider-side audit logs.

## 9. Process ownership and review

The GRC Coordinator maintains the procedure and registers. Business owners remain accountable for the use cases they sponsor. Privacy / Legal and Information Security review matters within their mandates. The delegated executive accepts material residual risk. Review the operating model annually and after a material incident, legal change, supplier change or control failure.
