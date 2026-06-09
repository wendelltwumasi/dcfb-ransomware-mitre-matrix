\# 🏦 Dell Cash Flow Bank — Human-Operated Ransomware Threat Simulation \& MITRE ATT\&CK Mapping

\*\*Incident Reference:\*\* INC-2026-88412 | \*\*Target Environment:\*\* JUMBO.local (Corporate \& Branch Architecture)

\*\*Threat Profile:\*\* LockBit 3.0 Variant / Advanced Persistent Threat (APT) Simulation

\*\*Classification:\*\* Public Security Portfolio Showcase



\---



\## 📋 Executive Overview

This repository contains a deep-dive, technical post-mortem analysis and defensive engineering roadmap tracking a simulated multi-stage ransomware attack against \*\*Dell Cash Flow Bank\*\*. 



As a Defensive Security Analyst, I have mapped this incident across the \*\*MITRE ATT\&CK Framework\*\* to isolate critical control vulnerabilities, quantify technical and financial blast radiuses, and deliver concrete engineering remediations to secure the banking enterprise against advanced persistent threat actors.



\---



\## 📊 Technical Incident Metrics \& Operational Blast Radius



\### 🛠️ Infrastructure Impact

\* \*\*Workstation Compromise Rate:\*\* 114 out of 150 production endpoints completely encrypted (76% corporate fleet degradation).

\* \*\*Core Server Impact:\*\* 12 Active Directory domain-joined servers knocked offline, including `DCFB-DB-01` (Core Database Engine) and `DCFB-FS-02` (Shared Financial Drive).



\### 💾 Data Breach \& Privacy Scope

\* \*\*Exfiltration Volume:\*\* 42.5 GB of compressed relational database segments (.7z archives).

\* \*\*Compromised Records:\*\* \~14,200 unique customer profiles exposed, containing unhashed PII, active checking/savings routing numbers, and historical wire transfer logs.



\### 💰 Financial Outage Fallout

\* \*\*Ransom Extortion Demand:\*\* 4,800 Monero (XMR) (\~$1,200,000 USD equivalent). \*\*Disposition: DENIED.\*\* (Remediation executed via air-gapped backups).

\* \*\*Business Interruption Burn Rate:\*\* $185,000 USD per hour across 14 retail branches and digital banking portals due to transaction processing failures.

\* \*\*Total Systemic Downtime:\*\* 14 hours until clean bare-metal recovery completed.

\* \*\*Gross Material Loss:\*\* \*\*$2,590,000 USD\*\* in direct operational losses.



\---



\## 🛠️ The MITRE ATT\&CK Ransomware Matrix



| Tactic | Technique ID | Technique Name | Actual Incident Technical Action | Defensive Security Analyst Solution |

| :--- | :--- | :--- | :--- | :--- |

| \*\*Initial Access\*\* | \*\*T1566.001\*\* | Spearphishing Attachment | Delivery of `Q2 Core Liquidity Audit Report.pdf` containing a malicious macro payload execution vector to a standard user account. | Deploy a cloud-native Email Security Gateway utilizing automated attachment sandboxing and strict DMARC enforcement. |

| \*\*Execution\*\* | \*\*T1059.001\*\* | PowerShell | Executed an obfuscated, Base64-encoded PowerShell string to download a secondary Cobalt Strike beacon into volatile system memory. | Enforce PowerShell Constrained Language Mode via AppLocker Group Policy and enable centralized Script Block Logging (Event ID 4104). |

| \*\*Persistence\*\* | \*\*T1547.001\*\* | Registry Run Keys | Malware wrote a persistent registry key entry inside `HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run` disguised as `WindowsUpdateSvc`. | Configure Endpoint Detection \& Response (EDR) behavioral rules to block standard user profiles from modifying execution registry keys. |

| \*\*Privilege Escalation\*\*| \*\*T1003.001\*\* | LSASS Credential Dumping | Attacker ran a modified Mimikatz script to scrape plain-text Domain Admin credentials cached in local LSASS process memory. | Strip Local Admin privileges from standard domain accounts globally and activate \*\*Windows Credential Guard\*\* via GPO. |

| \*\*Defense Evasion\*\* | \*\*T1562.001\*\* | Impair Defenses: Disable Tools | Threat actor executed remote service termination commands (`net stop WinDefend`) using the stolen administrative credentials. | Enable centralized \*\*EDR Tamper Protection\*\* via the cloud management console, disallowing local administrative overrides of security tools. |

| \*\*Discovery\*\* | \*\*T1018\*\* | Remote System Discovery | Executed broad network mapping using `net view /domain` and rapid automated port scanning across internal subnets. | Disable legacy LLMNR/NetBIOS protocols and configure host firewalls to alert on rapid horizontal network scanning. |

| \*\*Lateral Movement\*\* | \*\*T1021.002\*\* | SMB/Windows Admin Shares | Lateral spread from workstation subnet to Server Infrastructure Subnet via a Pass-the-Hash (PtH) attack across Port 445. | Disable SMBv1 domain-wide, require SMB Signing, and segment server subnets behind an internal firewall jump-box array. |

| \*\*Exfiltration\*\* | \*\*T1048\*\* | Exfiltration Over Alternative Protocol | Automated scripts compressed 42.5 GB of database files and exfiltrated them to an external cloud instance via HTTPS. | Implement Network Data Loss Prevention (DLP) rules triggered to automatically log and drop outbound connections exceeding 1 GB. |

| \*\*Impact\*\* | \*\*T1486\*\* | Data Encrypted for Impact | LockBit 3.0 executable deployed via GPO, deleting local volume shadow copies (`vssadmin.exe delete shadows`) and appending `.dcfb\_locked`. | Implement an immutable, air-gapped, offline 3-2-1 backup rotation architecture; enforce automated daily integrity testing. |



\---



\## 🛡️ Hardened Defensive Security Architecture



```text

&#x20;      \[ ENEMY INFRASTRUCTURE (C2 Server) ]

&#x20;                       │

&#x20;        Email Security Gateway (Sandboxing) ──> Blocks T1566.001 (Phishing)

&#x20;                       │

&#x20;          \[ SYSTEM NETWORK FIREWALL ]

&#x20;                       │

&#x20;  ┌────────────────────┴────────────────────┐

&#x20;  │                                         │

\[ Workstation Subnet ]               \[ Server Infrastructure Subnet ]

&#x20;  │                                         │

&#x20;  ├─ EDR Tamper Protection Active           ├─ Isolated via Jump Box/MFA Only

&#x20;  ├─ Revoked Local Admin Rights             ├─ SMB Signing Required (Port 445)

&#x20;  └─ PowerShell Constrained Mode            └─ Immutable Backup Arrays (Air-Gapped)
### 2. Risk & Operational Assessment
Technical analysis of operational vectors and business impacts:
* [MITRE ATT&CK Threat Simulation](docs/mitre_attack_matrix.md) — Technical post-mortem tracking a $1.2M ransomware vector.
* [GRC Enterprise Incident Response Playbook](docs/grc_incident_playbook.md) — RACI matrices, compliance notification workflows, and audit evidence requirements.

