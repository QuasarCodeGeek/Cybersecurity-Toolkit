

| ORGANIZATION NAME |
| :---: |
| **Cloud Security Checklist** |

| Checklist Information |  |
| :---- | :---- |
| Title: *(enter title here)* |  |
| Date:                                               *(enter date)* | Time:                                              *(enter time)* |
| Prepared by: *(signature over printed name)* | Reviewed by: *(signature over printed name)* |

| 1\. Identity & Access Management (IAM) |  |
| :---- | :---- |
|  |  Enforce least privilege access |
|  | Use role-based access control (RBAC) |
|  | Enable multi-factor authentication (MFA) for all users |
|  | Disable root account usage (or restrict heavily) |
|  | Rotate access keys regularly |
|  | Remove inactive users and credentials |
|  | Use service accounts instead of user accounts for applications |

| 2\. Network Security |  |
| :---- | :---- |
|  | Configure Virtual Private Cloud (VPC) properly |
|  | Restrict inbound/outbound traffic via security groups/firewalls |
|  | Close unused ports |
|  | Use private subnets for sensitive resources |
|  | Enable network logging (VPC Flow Logs) |
|  | Use Web Application Firewall (WAF) |

| 3\. Data Protection |  |
| :---- | :---- |
|  | Encrypt data at rest |
|  | Encrypt data in transit (TLS/HTTPS) |
|  | Use managed key services (KMS) |
|  | Rotate encryption keys periodically |
|  | Classify sensitive data |
|  | Restrict access to storage (e.g., S3 buckets not public) |

| 4\. Logging & Monitoring |  |
| :---- | :---- |
|  | Enable audit logs (CloudTrail / equivalent) |
|  | Centralize logs (SIEM or logging service) |
|  | Set alerts for suspicious activities |
|  | Monitor failed login attempts |
|  | Retain logs based on policy |

| 5\. Compute & Resource Security |  |
| :---- | :---- |
|  | Harden VM instances (disable unnecessary services) |
|  | Use approved base images |
|  | Regularly patch systems |
|  | Scan for vulnerabilities |
|  | Restrict SSH/RDP access (IP allowlist, VPN) |

| 6\. Application Security |  |
| :---- | :---- |
|  | Validate inputs (prevent injection attacks) |
|  | Use secure APIs (authentication & authorization) |
|  | Implement rate limiting |
|  | Protect against OWASP Top 10 vulnerabilities |
|  | Conduct regular security testing |

| 7\. Backup & Recovery |  |
| :---- | :---- |
|  | Enable automated backups |
|  | Test restoration process regularly |
|  | Store backups securely (offsite or separate account) |
|  | Define RPO/RTO |

| 8\. Compliance & Governance |  |
| :---- | :---- |
|  | Align with standards (NIST, ISO 27001, CIS) |
|  | Maintain asset inventory |
|  | Conduct regular security assessments |
|  | Document security policies |

| 9\. Incident Response |  |
| :---- | :---- |
|  | Define incident response procedures |
|  | Assign roles and responsibilities |
|  | Enable alerting mechanisms |
|  | Maintain forensic readiness |

| Remarks / Findings: |
| :---- |
| *(Write observations here)*   |

| Risk Level | (Low / Medium / High) |
| :---- | ----: |

| Recommended Actions: |
| :---- |
| (List remediation steps)   |

| *For security personnel only* |  |  |
| :---- | :---- | :---- |
| *Document Title: Cloud Security Checklist* | *Document ID: CSC-001* | *Version: 1.0* |
| *Prepared by: (signature over printed name)* | *Reviewed by: (signature over printed name)* | *Approved by: (signature over printed name)* |
| *Classification: Internal Use Only/Confidential* | *Effective Date: (enter date)* | *Next Review Date: (enter date)* |

