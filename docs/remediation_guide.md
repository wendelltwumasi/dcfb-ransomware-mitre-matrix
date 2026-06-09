\# Dell Cash Flow Bank — Technical Security Hardening Guide

\## Document Reference: DCFB-ENG-001 | Version: 1.0



This engineering manual defines the specific system configurations implemented to eliminate the security gaps exploited during Incident INC-2026-88412.



\### 1. Active Directory \& Credential Hardening (Mitigating T1003.001)

To eliminate LSASS credential scraping via Mimikatz, apply the following Windows protections:

\* \*\*Enable Windows Credential Guard:\*\* Deploy via Group Policy Object (GPO) navigating to `Computer Configuration -> Administrative Templates -> System -> Device Guard -> Turn on Virtualization-Based Security`.

\* \*\*Revoke Local Admin Privileges:\*\* Restrict standard domain users from the local administrators group on all endpoints using Restricted Groups GPOs.



\### 2. Network Isolation Parameters (Mitigating T1021.002)

\* \*\*Decommission SMBv1:\*\* Run the following PowerShell command across all infrastructure nodes:

```powershell

&#x20; Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol

