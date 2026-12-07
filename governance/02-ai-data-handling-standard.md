# AI-02 — AI Data Handling and Classification Standard

**Owner:** Privacy / Information Governance Lead  
**Approver:** Information Security and Privacy governance forum (scenario role)  
**Version:** 0.1 — Draft

## 1. Purpose
Translate TAVO's data classifications into handling rules for prompts, context files, source code, attachments, outputs, integrations and AI-generated records.

## 2. Core requirements
- Classify information before using an AI tool.
- Use the least sensitive information that achieves the purpose.
- Do not use real restricted information in this portfolio or in unapproved tools.
- Treat prompts, attachments, outputs, history, embeddings, agent memory, telemetry, logs and backups as potential copies of supplied information.
- Review where information may be processed, stored, accessed, retained or transferred.
- Record approved tool, account, purpose, data classes, settings and review date.

## 3. Classification rules

| Classification | Examples | AI handling |
|---|---|---|
| Public | Published content, public product pages | May be used where tool terms, copyright and accuracy are respected |
| Internal | General procedures and non-sensitive guidance | Only in approved business account and use case; minimise input |
| Confidential | Non-public code, architecture, contracts, financial data, security design | No public or unapproved tool. A controlled environment requires specific approval after privacy, security, legal and supplier review |
| Restricted | Personal information, customer records, credentials, payment data, special personal information, children's information | Prohibited for prompts, attachments and context in the initial project. Any future controlled use requires a separate approved architecture, lawful basis, necessity and safeguards; legal restrictions remain absolute |

Data owners may impose stricter requirements. A product setting does not downgrade data classification.

## 4. Personal information screening
Where information relates to an identified or identifiable natural person, assess whether it is personal information under POPIA. Consider indirect identification, metadata, combinations of fields and unique identifiers. Replacing a name with a code does not automatically anonymise data.

Before an AI workflow processes personal information, document:
- purpose and lawful justification;
- relevant POPIA conditions and data-subject expectations;
- compatibility with the original collection purpose;
- minimum information required;
- source, accuracy and retention;
- provider role and operator agreement;
- safeguards and compromise escalation;
- data-subject rights and transparency;
- cross-border access or storage under section 72; and
- whether section 71 automated decision-making or section 57 prior authorisation may be relevant.

Privacy / Legal review is required for any new or changed personal-information use case.

## 5. Prompt construction
Replace real names and values with invented examples; remove secrets entirely; share only the smallest relevant code excerpt; avoid full logs, tickets, email threads, datasets or repository uploads; inspect metadata and comments; check IDE indexing and agent scope; and retain the approval reference rather than unnecessary raw prompt content.

Synthetic data must be invented and must not reproduce real customer records.

## 6. Outputs
Treat outputs at least as sensitively as inputs until reviewed and classified. AI output may contain inaccurate facts, insecure code, bias, copyrighted material or fragments of input data. Store approved work only in authorised repositories. Do not send customer communications or deploy code without suitable validation and approval.

## 7. Retention and model improvement
Before approval, determine provider handling of prompts, outputs, telemetry, feedback, abuse-monitoring data, backups and support records. Record retention, deletion, training, opt-out, region and subprocessor controls. Distinguish provider statements from binding contract terms. A user-side deletion action does not prove every provider copy, backup or log has been deleted.

## 8. Suppliers and international transfers
Assess provider role, processing instructions, confidentiality, security safeguards, incident notification, subprocessors, audit rights, deletion/return, location and international transfers. Consider POPIA sections 20, 21 and 72 where relevant. Procurement and Legal review the actual agreement.

## 9. Disposal and incident response
Follow approved retention and supplier deletion arrangements. Immediately report suspected accidental disclosure or unauthorised access. Do not independently delete evidence or contact a provider outside the incident procedure.

## 10. Minimum evidence
Approved use-case record; classification; privacy and security assessment; supplier review; configuration snapshot; user training; access review; relevant logs; output review; exception record.
