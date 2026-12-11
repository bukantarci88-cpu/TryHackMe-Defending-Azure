 # ☁️ TryHackMe – Defending Azure

A hands-on cybersecurity repository documenting practical labs, exercises, investigation techniques, and defensive security concepts from the **TryHackMe Defending Azure** learning path.

This repository focuses on Microsoft Azure security, cloud threat detection, security monitoring, incident investigation, and defensive operations using Microsoft Sentinel, Kusto Query Language (KQL), and Microsoft Defender XDR.

## 🎯 Repository Objectives

- Understand Microsoft Azure security monitoring and defense mechanisms.
- Deploy and configure Microsoft Sentinel.
- Ingest and analyze security data from different sources.
- Develop detection queries using Kusto Query Language (KQL).
- Investigate suspicious activities and security incidents.
- Understand attacker techniques and defensive strategies through Microsoft Defender XDR.
- Identify defense evasion, privilege escalation, lateral movement, execution, and credential access techniques.
- Apply cloud security principles through practical Azure security challenges.
- Strengthen cloud threat detection and incident response skills.

## 📚 Table of Contents

### 🛡️ Section 1 – Microsoft Sentinel

Learn how to deploy, configure, and use Microsoft Sentinel as a cloud-native SIEM solution for security monitoring, threat detection, and incident investigation.

| Lab | Topic |
|---|---|
| 1 | MS Sentinel: Introduction |
| 2 | MS Sentinel: Deploy |
| 3 | MS Sentinel: Ingest Data |
| 4 | MS Sentinel: Detect |
| 5 | MS Sentinel: Investigate |

**Key Skills:**
- Microsoft Sentinel architecture and capabilities.
- Workspace deployment and configuration.
- Data connectors and log ingestion.
- Analytics rules and detection engineering.
- Incident management and investigation.
- Security monitoring and threat detection.

### 🔎 Section 2 – KQL (Kusto Query Language)

Understand KQL and its application in querying, filtering, correlating, and analyzing security telemetry across Microsoft security platforms.

| Lab | Topic |
|---|---|
| 6 | KQL (Kusto): Introduction |
| 7 | KQL (Kusto): Basic Queries |
| 8 | KQL (Kusto): Advanced Queries |

**Key Skills:**
- KQL syntax and fundamentals.
- Filtering and searching security events.
- Data aggregation and summarization.
- Sorting, grouping, and projecting results.
- Advanced query techniques.
- Security log analysis and threat hunting.

### 🧩 Section 3 – Microsoft Defender XDR

Understand Microsoft Defender XDR and its role in identifying, investigating, and responding to threats across enterprise environments.

| Lab | Topic |
|---|---|
| 9 | XDR: Introduction |
| 10 | XDR: Defense Evasion |
| 11 | XDR: Privilege Escalation |
| 12 | XDR: Lateral Movement |
| 13 | XDR: Execution |
| 14 | XDR: Credential Access |

**Key Skills:**
- Microsoft Defender XDR architecture.
- Cross-domain threat detection.
- MITRE ATT&CK tactics and techniques.
- Defense evasion detection.
- Privilege escalation monitoring.
- Lateral movement identification.
- Malicious execution detection.
- Credential access detection.

### ☁️ Section 4 – Azure Security Challenges

Apply cloud security knowledge through practical challenges involving Microsoft Sentinel, Azure DevSecOps, and Azure security monitoring.

| Lab | Challenge |
|---|---|
| 15 | MS Sentinel: Just Looking |
| 16 | Azure DevSecOps |
| 17 | Azure: Eyes Wide Shut |
| 18 | Azure: Hoppity Hop |
| 19 | Azure: Tapper |

**Key Skills:**
- Microsoft Sentinel investigation scenarios.
- Azure DevSecOps security practices.
- Cloud security misconfiguration detection.
- Azure threat detection and monitoring.
- Practical cloud security analysis.

---

## 🧰 Technologies and Tools

| Category | Technologies / Tools |
|---|---|
| Cloud Platform | Microsoft Azure |
| SIEM | Microsoft Sentinel |
| Query Language | KQL (Kusto Query Language) |
| XDR | Microsoft Defender XDR |
| Threat Detection | Analytics Rules, Detection Queries |
| Threat Hunting | KQL, Security Telemetry |
| Incident Response | Sentinel Incidents, Defender XDR |
| Security Framework | MITRE ATT&CK |
| Cloud Security | Azure Security, DevSecOps |
| Monitoring | Log Analytics Workspace, Data Connectors |

## 🧠 MITRE ATT&CK Techniques

The Defender XDR section addresses several important adversary tactics:

| MITRE ATT&CK Tactic | Defensive Objective |
|---|---|
| Defense Evasion | Identify attempts to bypass security controls and detection mechanisms. |
| Privilege Escalation | Detect unauthorized attempts to obtain higher privileges. |
| Lateral Movement | Identify suspicious access and movement between systems. |
| Execution | Detect potentially malicious code and command execution. |
| Credential Access | Identify attempts to obtain or misuse authentication credentials. |

## 🎯 Learning Outcomes

By working through these labs, this repository aims to build practical skills in:

- Cloud security monitoring and administration.
- Microsoft Sentinel deployment and configuration.
- KQL query development and security analytics.
- Threat hunting and security event correlation.
- Microsoft Defender XDR investigation capabilities.
- MITRE ATT&CK-based threat detection.
- Azure security monitoring and incident response.
- Cloud security posture and DevSecOps fundamentals.

## 📂 Repository Structure

```text
TryHackMe-Defending-Azure/
│
├── Section-01-Microsoft-Sentinel/
│   ├── MS-Sentinel-Introduction/
│   ├── MS-Sentinel-Deploy/
│   ├── MS-Sentinel-Ingest-Data/
│   ├── MS-Sentinel-Detect/
│   └── MS-Sentinel-Investigate/
│
├── Section-02-KQL/
│   ├── KQL-Introduction/
│   ├── KQL-Basic-Queries/
│   └── KQL-Advanced-Queries/
│
├── Section-03-Microsoft-Defender-XDR/
│   ├── XDR-Introduction/
│   ├── XDR-Defense-Evasion/
│   ├── XDR-Privilege-Escalation/
│   ├── XDR-Lateral-Movement/
│   ├── XDR-Execution/
│   └── XDR-Credential-Access/
│
└── Section-04-Azure-Security-Challenges/
    ├── MS-Sentinel-Just-Looking/
    ├── Azure-DevSecOps/
    ├── Azure-Eyes-Wide-Shut/
    ├── Azure-Hoppity-Hop/
    └── Azure-Tapper/
```

## ⚠️ Disclaimer

This repository is intended for educational purposes, cloud security training, and authorized lab environments. All exercises and security testing activities should be performed within TryHackMe labs or environments where proper authorization has been granted.

---

**📌 Continuous Learning | Cloud Security | Microsoft Sentinel | KQL | Defender XDR | Threat Hunting | Incident Response**
