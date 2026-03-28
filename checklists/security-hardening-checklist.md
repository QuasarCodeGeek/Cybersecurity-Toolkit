

| ORGANIZATION NAME |
| :---: |
| **Security Hardening Checklist** |

| Checklist Information |  |
| :---- | :---- |
| System Name: *(enter system name here)* |  |
| Host Name/Asset ID: *(enter host name/asset id)* | OS/Platform: *(Windows / Linux / MacOS)* |
| Version: *(enter platform/OS version)* | Environment: *(Prod / Dev / Testing)* |
| Prepared by: *(signature over printed name)* | Date:                                              *(enter time)* |

| 1\. System Baseline Configuration |  |
| :---- | :---- |
|  | Apply secure baseline (CIS Benchmark or equivalent) |
|  | Remove or disable unnecessary services |
|  | Remove default accounts or rename them |
|  | Change all default credentials |
|  | Configure system time synchronization (NTP) |

| 2\. Authentication & Access Control |  |
| :---- | :---- |
|  | Enforce strong password policy (length, complexity) |
|  | Enable Multi-Factor Authentication (MFA) |
|  | Implement account lockout policy |
|  | Restrict administrative privileges (least privilege) |
|  | Use sudo (Linux) or role-based admin access |
|  | Disable direct root/admin login |

| 3\. Network Hardening |  |
| :---- | :---- |
|  | Configure host-based firewall (iptables, ufw, Windows Firewall) |
|  | Close unused ports |
|  | Restrict inbound/outbound traffic |
|  | Limit SSH/RDP access (IP allowlist or VPN only) |
|  | Disable insecure protocols (Telnet, FTP, SMBv1) |
|  | Enable network intrusion detection/prevention (if applicable) |

| 4\. Patch & Update Management |  |
| :---- | :---- |
|  | Install latest OS security patches |
|  | Enable automatic updates (if appropriate) |
|  | Remove unsupported or end-of-life software |
|  | Maintain patching schedule |

| 5\. Logging & Monitoring |  |
| :---- | :---- |
|  | Enable system and security logs |
|  | Configure centralized logging (SIEM/syslog) |
|  | Monitor failed login attempts |
|  | Set alerts for suspicious activity |
|  | Protect log integrity (restrict access) |

| 6\. File System Security |  |
| :---- | :---- |
|  | Apply least privilege file permissions |
|  | Secure sensitive files (encryption if needed) |
|  | Disable execution in temporary directories |
|  | Monitor critical file changes (file integrity monitoring) |

| 7\. Application Hardening |  |
| :---- | :---- |
|  | Remove unused applications/services |
|  | Keep applications updated |
|  | Secure configuration of web/app servers |
|  | Disable debug or verbose error messages |
|  | Validate application dependencies |

| 8\. Malware Protection |  |
| :---- | :---- |
|  | Install anti-malware / EDR solution |
|  | Enable real-time protection |
|  | Schedule regular scans |
|  | Keep signatures updated |

| 9\. Backup & Recovery |  |
| :---- | :---- |
|  | Configure regular backups |
|  | Test backup restoration |
|  | Secure backup storage (offsite or isolated) |
|  | Define backup retention policy |

| 10\. Physical Security (if applicable) |  |
| :---- | :---- |
|  | Restrict physical access to servers |
|  | Secure server room/data center |
|  | Monitor access logs (CCTV, badge access) |

| Remarks / Findings: |
| :---- |
| *(Write observations here)*   |

| Risk Level | (Low / Medium / High) |
| :---- | ----: |
| **Status** | (Compliant / Partially Compliant / Non-Compliant) |

| Recommended Actions: |
| :---- |
| (List remediation steps)   |

| *For security personnel only* |  |  |
| :---- | :---- | :---- |
| *Document Title: Security Hardening Checklist* | *Document ID: CSC-002* | *Version: 1.0* |
| *Prepared by: (signature over printed name)* | *Reviewed by: (signature over printed name)* | *Approved by: (signature over printed name)* |
| *Classification: Internal Use Only/Confidential* | *Effective Date: (enter date)* | *Next Review Date: (enter date)* |

