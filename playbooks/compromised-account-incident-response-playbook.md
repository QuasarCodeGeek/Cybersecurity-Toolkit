

| ORGANIZATION NAME |
| :---: |
| **Compromised Account Incident Response Playbook** |

| Document Information |  |  |
| :---- | :---- | :---- |
| *Incident Type: Account Compromise* | *Document ID: IRPB-002* | *Version: 1.0* |
| *Prepared by: (signature over printed name)* | *Reviewed by: (signature over printed name)* | *Approved by: (signature over printed name)* |
| *Classification: Internal Use Only/Confidential* | *Effective Date: (enter date)* | *Next Review Date: (enter date)* |

**1\. Purpose**  
This playbook provides a structured response for handling compromised user accounts to prevent unauthorized access, data loss, and further escalation.

**2\. Scope**  
Applies to all user accounts, including internal users, administrators, and third-party accounts.

**3\. Trigger Conditions**  
Initiate this playbook when:

* Suspicious login activity is detected (e.g., unusual location, impossible travel)  
* User reports unauthorized access  
* Multiple failed login attempts followed by success  
* Alerts from IAM or SIEM tools

**4\. Roles & Responsibilities**

* **User** \- Reports suspicious activity  
* **IT/SOC Analyst** \- Investigates and responds  
* **Security Team** \- Leads containment and remediation  
* **Management** \- Handles escalation if critical

**5\. Response Procedure**  
Step 1: Identification

* Verify alert or user report  
* Check login history (IP, location, device)  
* Identify affected account(s)  
* Determine scope of compromise

Step 2: Validation

* Confirm unauthorized access  
* Check for abnormal activities (file access, privilege changes)  
* Correlate logs across systems

Step 3: Containment

* Immediately disable or lock affected account  
* Revoke active sessions and tokens  
* Block suspicious IP addresses (if applicable)  
* Enforce password reset

Step 4: Eradication

* Remove malicious changes (e.g., new users, permissions)  
* Delete unauthorized access keys or tokens  
* Scan systems for malware (if endpoint involved)  
* Ensure MFA is enabled

Step 5: Recovery

* Restore account access securely  
* Reassign correct roles and permissions  
* Monitor account for suspicious activity  
* Verify system integrity

Step 6: Impact Assessment

* Check if sensitive data was accessed or exfiltrated  
* Identify affected systems or services  
* Determine business impact

Step 7: Communication

* Notify affected user(s)  
* Inform stakeholders (if necessary)  
* Escalate if high-risk or widespread impact

Step 8: Documentation

* Record timeline of events  
* Document indicators of compromise (IOCs)  
* Capture actions taken

Step 9: Post-Incident Review

* Identify root cause (phishing, weak password, etc.)  
* Improve IAM controls  
* Update detection rules and playbooks  
    
  


**6\. Indicators of Compromise (IOCs)**

* Unusual login locations or times  
* Multiple login attempts  
* Unauthorized password changes  
* New devices or sessions  
* Privilege escalation

**7\. Tools (Optional)**

* IAM systems  
* SIEM / logging tools  
* Endpoint Detection & Response (EDR)  
* Threat intelligence tools

**8\. Escalation Criteria**  
Escalate if:

* Privileged account compromised  
* Multiple accounts affected  
* Data access or exfiltration detected

**9\. Severity Levels**

* Low → Suspicious login attempt  
* Medium → Account accessed  
* High → Unauthorized actions performed  
* Critical → Privileged account or data breach

**10\. References**

* NIST Incident Response Guidelines  
* IAM Security Best Practices

