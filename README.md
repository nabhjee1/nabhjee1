<div align="center">

# Nabeel Hussain

**Cybersecurity Analyst | CompTIA Security+ | Microsoft Sentinel · KQL · Wazuh · Huntress EDR**  
Queens, NY

[![LinkedIn](https://img.shields.io/badge/LinkedIn-nabhussain-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/nabhussain)
[![Email](https://img.shields.io/badge/Email-nabeel%40welltecDefense.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:nabeel@welltecDefense.com)
[![GitHub](https://img.shields.io/badge/GitHub-SOC%20Portfolio-181717?style=flat-square&logo=github)](https://github.com/nabhjee1)

</div>

---

> ### About this portfolio
>
> Modern security operations rely on turning raw telemetry into fast, accurate decisions—separating benign noise from real attacker behavior before damage spreads.
>
> I investigate alerts, write KQL threat-hunting queries, deploy SIEM/XDR and NAC tooling, and document end-to-end incident timelines. Every completed lab includes the **exact queries, log evidence, false-positive triage, and remediation steps**.

---

## Experience

| Role | Organization | Dates | Focus |
| :--- | :--- | :--- | :--- |
| **Cybersecurity Analyst** *(Part-time)* | Welltec Defense | Dec 2025 – Present | Lead Huntress EDR monitoring & threat triage, IAM/badge onboarding-offboarding, firewall & switch port hardening, M365 anti-phishing policies, and client incident reporting. |
| **Cybersecurity & Network Integration Analyst** | Optum | Jan 2023 – Present | Enterprise network integration & cutover validation across acquired healthcare orgs, ForeScout NAC profiling/segmentation, ServiceNow auth/drift investigations (HIPAA), and Windows 11 security-baselined deployments. |
| **Desktop Support & Systems Engineer** | HP | Jan 2020 – Jun 2023 | Executed VDI migrations (500+ users, VMware Horizon Client) and on-site endpoint remediation in regulated financial/retail environments (Bank of America, Wells Fargo, Nordstrom). |
| **IT Support Specialist** | Whisk - ShareRide App | Dec 2012 – Jul 2016 | Managed mobile device enrollment (iOS/Android via MaaS360 MDM), endpoint support, and fleet QA testing workflows. |

---

## Threat Hunting & SOC Projects

| Project | What it does | Stack | Proof | Status |
| :--- | :--- | :--- | :--- | :---: |
| [**1. Sentinel KQL Threat Hunting Lab**](https://github.com/nabhjee1/sentinel-kql-threat-hunting) | Investigates an `Event ID 1102` log wipe on `win11a`, rules out `4698` Windows Update false positives, surfaces an 18,163-event `4625` brute-force storm, and pivots to CrowdStrike EDR to reconstruct the full kill chain (`T1204.002` → `T1003.001` → `T1071.001` → `T1005`). | Microsoft Sentinel · Defender · KQL · CrowdStrike EDR | [Write-up, `.kql` queries, screenshots & CSV](https://github.com/nabhjee1/sentinel-kql-threat-hunting) | ![Complete](https://img.shields.io/badge/Complete-2ea44f?style=flat-square) |
| [**2. Wazuh SIEM & XDR Home Lab**](https://github.com/nabhjee1/wazuh-siem-home-lab ) | Deployed and configured a Wazuh manager/indexer/dashboard environment with **3 connected endpoint agents**, real-time log ingestion, file integrity monitoring, vulnerability assessment, and MITRE ATT&CK-mapped alerting. | Wazuh · Linux · Endpoint Agents · SIEM/XDR | 3 active agents connected | ![Complete](https://img.shields.io/badge/Complete-2ea44f?style=flat-square) |
| **3. Automated Phishing & IOC Triage** | *Modular Python CLI tool that ingests suspicious IPs, domains, and file hashes, queries VirusTotal and AbuseIPDB APIs, and generates markdown triage reports for Tier-2 escalation.* | Python · VirusTotal API · AbuseIPDB API | Planned | ![Planned](https://img.shields.io/badge/Planned-6e7681?style=flat-square) |
| **4. Entra ID Sign-In Anomaly Detection** | *Will detect impossible travel, legacy auth abuse, and password-spray patterns in cloud identity logs.* | Microsoft Sentinel · Entra ID · KQL | Planned | ![Planned](https://img.shields.io/badge/Planned-6e7681?style=flat-square) |

---

## Skills

| Area | Tools and topics |
| :--- | :--- |
| **SIEM & Threat Hunting** | Microsoft Sentinel · Kusto Query Language (KQL) · Wazuh · Splunk · Log Analysis · Alert Triage |
| **EDR, NAC & IR** | Huntress EDR · Microsoft Defender · CrowdStrike EDR · ForeScout NAC · MITRE ATT&CK · Kill Chain Reconstruction · ServiceNow |
| **Identity, Cloud & Network** | Active Directory · Microsoft Entra ID · Azure · M365 / Outlook Security · Firewall & Switch Port Hardening · HIPAA Compliance |
| **Automation & Systems** | Python · PowerShell · Linux · VMware Horizon VDI · MaaS360 MDM · Git / GitHub |

---

## Certifications & Education

- **CompTIA Security+ ce Certification (SY0-701)** — CompTIA *(Issued Nov 2026 · Expires Nov 2029)*
- **Introduction to Microsoft Azure Cloud Services** — Microsoft *(Issued Dec 2021 · Credential ID: `90IUGO961KZ5`)*
- **Google Automate IT with Python** — Google *(Issued Jun 2022)*
- **Google IT Support Professional Certificate** — Google *(Issued Jun 2021)*
- **Associate's degree, Science** — Queensborough Community College, CUNY *(Jan 2017 – Sep 2019 · GPA: 3.4)*
