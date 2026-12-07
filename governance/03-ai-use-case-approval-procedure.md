# AI-03 — AI Use-Case Approval and Change Procedure

**Owner:** GRC / AI Governance Coordinator | **Version:** 0.1 — Draft

## 1. Objective
Ensure every business AI use case receives proportionate review before use, has a named owner and is periodically reassessed.

## 2. Workflow

~~~mermaid
flowchart TD
 A[Requester identifies AI use case] --> B[Submit intake and business purpose]
 B --> C[Business owner confirms necessity]
 C --> D[Classify inputs and outputs]
 D --> E{Personal or sensitive data?}
 E -- Yes --> F[Privacy and Legal screening]
 E -- No --> G[Security and supplier assessment]
 F --> G
 G --> H[Risk rating and control design]
 H --> I{Residual risk within appetite?}
 I -- No --> J[Escalate redesign or reject]
 I -- Yes --> K[Authorised approver records conditions]
 K --> L[Configure tool and onboard users]
 L --> M[Monitor and periodically review]
 M --> N{Material change or incident?}
 N -- Yes --> B
 N -- No --> M
~~~

## 3. Intake requirements
Requester records:
- business owner, purpose, necessity and expected benefit;
- tool, provider, product tier, account, integrations and settings;
- users, source systems, data subjects, data classes and approximate volume;
- prompts, files, code, logs and other context to be shared;
- outputs and where they will be stored or used;
- whether outputs affect people, payments, fraud, credit or customer outcomes;
- human review, escalation, retention and monitoring;
- requested start date, review date and exit plan.

## 4. Review stages
1. **Business owner:** confirm legitimate purpose, necessity, alternatives, scope and accountability.
2. **Data owner:** confirm classification, permitted use, access and minimisation.
3. **Privacy / Legal:** where personal information may be processed, assess lawful basis, purpose compatibility, transparency, rights, provider role, operator agreement, safeguards, section 72 transfers, section 71 automated decisions and section 57 prior authorisation where relevant. Record questions requiring specialist advice.
4. **Information Security:** review identity, access, endpoint posture, encryption, integrations, plugin/agent permissions, repository scope, secrets, logs, incident handling and exit.
5. **Procurement:** obtain current product terms, privacy information, security evidence, subprocessors, processing locations, retention/deletion, incident terms and audit rights. Unanswered items remain open.
6. **Risk owner / approver:** accept, reject, defer or escalate; record conditions and residual risk.

## 5. Decision outcomes
- **Approved:** defined tool, users, purpose, data and settings may be used.
- **Approved with conditions:** access starts only after conditions are completed and evidenced.
- **Deferred:** more information or controls are required.
- **Rejected:** legal or residual risk makes the use unacceptable.
- **Expired / suspended:** approval lapses, changes materially, or an incident/control failure requires suspension.

## 6. Reassessment triggers
Provider, model, product tier, settings, subprocessor, data type, user group, integration, purpose, output use, location, contract or regulatory change; incident; or missed review date.

## 7. Exception pathway
Identify the exact rule, business need, data, tool, users, period, control, residual risk and exit plan. Privacy and Information Security review exceptions involving personal or confidential information. An exception cannot authorise unlawful processing or override legal restrictions.
