

| ORGANIZATION NAME |
| :---: |
| **Phishing Incident Response Playbook** |

| Document Information |  |  |
| :---- | :---- | :---- |
| *Incident Type: Phishing Attack* | *Document ID: IRPB-001* | *Version: 1.0* |
| *Prepared by: (signature over printed name)* | *Reviewed by: (signature over printed name)* | *Approved by: (signature over printed name)* |
| *Classification: Internal Use Only/Confidential* | *Effective Date: (enter date)* | *Next Review Date: (enter date)* |

**1\. Purpose**  
This playbook provides a structured response procedure for handling phishing incidents to minimize impact and prevent account compromise.

**2\. Scope**  
Applies to all users, email systems, and endpoints within the organization.

**3\. Trigger Conditions**  
Initiate this playbook when:

* A user reports a suspicious email  
* Suspicious email activity is detected  
* Multiple users receive similar emails  
* Alerts from email security tools are triggered

**4\. Roles & Responsibilities**

* **User** \- Reports suspicious email  
* **IT/SOC Analyst** \- Investigates and responds  
* **Security Team** \- Leads containment and remediation  
* **Management** \- Decision-making (if high severity)

**5\. Response Procedure**  
Step 1: Identification

* Collect reported email (headers, attachments, links)  
* Verify sender domain and email authenticity  
* Analyze email content for phishing indicators


Step 2: Validation

* Check if email is malicious or false positive  
* Use threat intelligence tools (URL/file scan)  
* Correlate with known phishing campaigns

Step 3: Containment

* Block sender email/domain at mail gateway  
* Remove email from affected inboxes (if possible)  
* Disable or isolate affected accounts (if compromised)

Step 4: Eradication

* Delete malicious emails across environment  
* Remove any downloaded malware  
* Reset compromised credentials  
* Revoke active sessions/tokens

Step 5: Recovery

* Restore affected systems if needed  
* Re-enable user accounts securely  
* Monitor for suspicious activity

Step 6: User Awareness

* Notify affected users  
* Provide guidance on phishing identification  
* Reinforce security awareness

Step 7: Documentation

* Record incident details  
* Document timeline of events  
* Capture indicators of compromise (IOCs)

Step 8: Post-Incident Review

* Analyze root cause  
* Identify gaps in controls  
* Update security policies and playbooks

6\. Indicators of Compromise (IOCs)

* Suspicious email domains  
* Malicious URLs  
* Unexpected attachments  
* Credential harvesting pages

7\. Tools (Optional)

* Email security gateway  
* SIEM / logging tools  
* Endpoint protection tools  
* Threat intelligence platforms

8\. Escalation Criteria  
Escalate if:

* Multiple users affected  
* Privileged account compromised  
* Data exfiltration suspected

9\. Severity Levels

* Low → Suspicious email, no interaction  
* Medium → User clicked link  
* High → Credentials entered  
* Critical → Account takeover or data breach

10\. References

* OWASP Top 10  
* NIST Incident Response Guidelines

