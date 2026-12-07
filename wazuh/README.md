# Wazuh Lab — Endpoint Security Evidence for AI Governance

**Platform:** Wazuh (free and open source)  
**Status:** Planned; not installed or tested yet  
**Purpose:** Demonstrate selected endpoint monitoring controls using synthetic data.

## 1. Why Wazuh
TAVO's governance process needs evidence that selected security controls operate on endpoints used for development and business work. Wazuh documentation describes log collection, File Integrity Monitoring (FIM), Security Configuration Assessment (SCA), system inventory and vulnerability detection.

Official docs: https://documentation.wazuh.com/current/

## 2. Lab objective
Demonstrate a controlled endpoint enrolment, event collection, change detection, selected configuration assessment, software/vulnerability inventory review, alert triage and proportionate evidence capture. Use only synthetic information. Do not ingest real customer data, employee content, production logs, credentials or confidential source code.

## 3. Architecture

~~~mermaid
flowchart LR
 A[Windows 11 test endpoint] -->|Wazuh agent| B[Wazuh server]
 B --> C[Wazuh indexer]
 C --> D[Wazuh dashboard]
 D --> E[Analyst review and evidence register]
 F[Synthetic test files and events] --> A
~~~

The central stack contains the Wazuh server, indexer and dashboard. A Wazuh agent runs on the monitored endpoint. See https://documentation.wazuh.com/current/getting-started/components/index.html.

## 4. Hardware decision
Wazuh's current quickstart recommends **4 vCPU, 8 GiB RAM and 50 GB storage** for a single-host small deployment (1–25 agents and an indicative 90-day indexed alert retention target). The official Docker single-node instructions also specify at least 4 CPU cores, 8 GB host RAM and 50 GB disk.

The project author's laptop has 8 GB total RAM. Running the full central stack locally alongside Windows and other tools is not a good fit and may create resource pressure.

Preferred options:
1. Host the central stack on a separate appropriately sized Linux machine or cloud VM; install only the agent on the laptop.
2. Use a spare machine with sufficient memory, CPU and storage.
3. Use a time-limited hosted environment only after checking current charges, network exposure and account security.

Do not assume an always-free cloud VM is available. Check pricing and stop resources when not in use. A full Docker stack on the 8 GB laptop is not the recommended starting point.

Official sizing:
- Quickstart: https://documentation.wazuh.com/current/quickstart.html
- Docker requirements: https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html

## 5. Lab scope

| Item | Decision |
|---|---|
| Endpoint | One controlled Windows 11 endpoint initially |
| Data | Synthetic files and harmless test events |
| Central stack | Separate appropriately sized Linux host / VM |
| Agent | Install on the Windows test endpoint |
| FIM | Dedicated test directory and selected config files |
| SCA | Review an applicable baseline and selected checks |
| Inventory | Review installed software and endpoint inventory |
| Logs | Collect selected system/security logs only |
| Prompt inspection | Out of scope; Wazuh is not universal cloud AI prompt DLP |
| Production systems | Prohibited |
| Evidence | Redacted screenshots, alert exports and test notes |

## 6. What Wazuh can evidence
- A controlled endpoint is enrolled and reporting.
- FIM detects changes in configured files and directories.
- Selected endpoint configuration checks return results.
- System inventory and vulnerability findings can be reviewed.
- Alerts can be triaged and recorded.

FIM monitors configured paths and detects changes by comparing checksums and attributes. SCA checks endpoint configuration against policy rules. References:
- https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html
- https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html

## 7. What Wazuh cannot prove
Wazuh alone cannot prove what an employee typed into Claude or Cursor; whether the provider used content for model improvement; provider retention, deletion or cross-border processing; that every prompt is free of personal information; supplier approval; POPIA compliance; or overall organisational security.

Those questions require supplier evidence, settings review, access controls, training, privacy controls and potentially DLP or provider audit logs.

## 8. Lab safeguards
- Restrict dashboard access; do not expose it publicly without appropriate protection.
- Change default credentials and use unique strong secrets.
- Protect keys and certificates; never commit them.
- Limit manager, indexer and agent network access to required ports and trusted systems.
- Keep clocks synchronised; patch components and record versions.
- Protect exported logs and configurations.
- Use a dedicated test account and synthetic data.
- Shut down cloud resources when not in use.

## 9. Deployment steps
1. Confirm host CPU, RAM, disk and supported Linux version.
2. Select current official quickstart or Docker deployment method.
3. Follow current official instructions; do not rely on stale copied commands.
4. Secure the stack and change default credentials.
5. Enrol one controlled endpoint with the appropriate official agent guide.
6. Confirm connectivity and inventory.
7. Configure the test directory for FIM.
8. Run safe tests in lab-test-plan.md.
9. Capture evidence and record actual outcomes.
10. Remove test data and shut down infrastructure safely.

## 10. Completion criteria
Central services secured; one endpoint enrolled; at least one FIM event captured; SCA results reviewed; vulnerability inventory reviewed; evidence timestamped and redacted; limitations and findings documented.

At initialisation, all lab activities remain planned. No installation or test success is claimed.
