# Wazuh Lab Test Plan

**Status:** Planned — record actual results only after execution  
**Environment:** One synthetic Windows endpoint and Wazuh central host

## Safety
Use a dedicated test directory, dummy accounts, harmless configuration changes and synthetic files. Do not run malware or exploit code, alter production configuration or collect real personal information. Never include passwords, API keys or private keys in evidence.

## Test cases

| ID | Objective | Procedure | Expected evidence | Initial status |
|---|---|---|---|---|
| WZ-01 | Endpoint enrolment | Install agent and confirm it appears active | Agent inventory and timestamp | Not run |
| WZ-02 | FIM baseline | Configure test folder and allow initial scan | Baseline / monitored path evidence | Not run |
| WZ-03 | File creation | Create harmless text file in test folder | File-added event | Not run |
| WZ-04 | File modification | Edit harmless test file | Modification alert and checksum/metadata | Not run |
| WZ-05 | File deletion | Delete test file | Deletion alert | Not run |
| WZ-06 | SCA posture | Run selected SCA policy | Policy and check results | Not run |
| WZ-07 | Software inventory | Inspect endpoint software inventory | Inventory export or dashboard evidence | Not run |
| WZ-08 | Vulnerability review | Inspect applicable endpoint vulnerability data | Findings with assessment date | Not run |
| WZ-09 | Alert triage | Select a benign generated alert and document triage | Analyst note, classification and disposition | Not run |
| WZ-10 | Evidence minimisation | Review exports for secrets/personal information | Redacted evidence and review sign-off | Not run |

## Test record template
Capture test ID, date/time/timezone, tester, environment, Wazuh and agent versions, preconditions, exact safe steps, expected and actual results, alert ID, evidence path, Pass/Fail/Blocked/Not run, limitation, follow-up and reviewer.

## Pass criteria
A test passes only when the expected result is observed and evidence supports it. A missing alert is a failure or blocked test, not an omitted result. A screenshot alone may be insufficient; capture configuration and alert details needed for reproduction.

## Evidence handling
Before committing screenshots or exports, redact usernames, hostnames, IPs, emails, tokens and personal information where not required. Do not export raw logs when a minimal excerpt supports the test. Remove secrets, label synthetic evidence and record source/date/custodian. Do not fabricate evidence.
