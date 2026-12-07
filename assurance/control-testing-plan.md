# AI Governance Control Testing Plan

**Status:** Draft | **Version:** 0.1 | **Owner:** GRC Coordinator

## Objective
Evaluate whether controls are suitably designed and, after implementation, operate as intended. Distinguish design assessment, operating effectiveness and inability to conclude due to insufficient evidence. A drafted policy is not proof of an operating control.

## Initial test programme

| Test | Control | Design question | Operating test | Evidence |
|---|---|---|---|---|
| AT-01 | C-01 | Does policy define restricted inputs? | Sample users and training acknowledgements | Policy, training log, interview |
| AT-02 | C-02 | Is approval required before use? | Trace use cases to decisions and conditions | Register and approvals |
| AT-03 | C-03 | Are supplier requirements defined? | Inspect supplier evidence and open issues | Due diligence and contracts |
| AT-04 | C-04 | Are access rights restricted? | Sample users and repository permissions | Access exports, MFA, review |
| AT-05 | C-06 | Does privacy screening identify POPIA questions? | Sample personal-information use cases | Screening and decision |
| AT-06 | C-07 | Is human review required? | Sample outputs and approval evidence | Review records and tests |
| AT-07 | C-11 | Is AI disclosure included in response? | Run tabletop and trace escalation | Exercise and incident procedure |
| AT-08 | C-12 | Is monitoring proportionate? | Inspect Wazuh sources, logs, access and retention | Configuration and log sample |
| AT-09 | C-13 | Are monitoring claims accurate? | Compare report claims with executed tests | Lab results |

## Sampling
For the portfolio, use a small, clearly labelled synthetic sample. A real engagement must define the population, period, selection method and sample size based on risk and control frequency. Do not present a convenience sample as statistically representative.

## Finding severity
- **Critical:** immediate severe exposure or failure requiring urgent escalation.
- **High:** material risk requiring prompt management action.
- **Medium:** meaningful weakness requiring planned remediation.
- **Low:** limited weakness or improvement opportunity.
- **Observation:** improvement suggestion without confirmed control failure.

Severity should consider impact, likelihood, scope, existing safeguards and exposure duration.

## Reporting
Each finding should include condition, criteria, cause (where evidenced), consequence/risk, evidence, owner, agreed action, due date and status. Distinguish facts from assumptions. Do not claim a POPIA breach without a supported legal assessment.

## Test record template
| Field | Entry |
|---|---|
| Test / control ID | |
| Period / population | |
| Sample | |
| Tester / date | |
| Procedure | |
| Expected result | |
| Actual result | |
| Evidence references | |
| Conclusion | Not tested / Effective / Partially effective / Ineffective / Unable to conclude |
| Limitation | |
| Reviewer | |
