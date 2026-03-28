

| ORGANIZATION NAME |
| :---: |
| **Ransomware Incident Response Playbook** |

| Document Information |  |  |
| :---- | :---- | :---- |
| *Incident Type: Ransomware Attack* | *Document ID: IRPB-003* | *Version: 1.0* |
| *Prepared by: (signature over printed name)* | *Reviewed by: (signature over printed name)* | *Approved by: (signature over printed name)* |
| *Classification: Internal Use Only/Confidential* | *Effective Date: (enter date)* | *Next Review Date: (enter date)* |

**1\. Purpose**  
This playbook provides a structured response to ransomware incidents to contain the spread, protect data, and restore operations with minimal impact.

**2\. Scope**  
Applies to all endpoints, servers, and network systems within the organization.

**3\. Trigger Conditions**  
Initiate this playbook when:

* Files are encrypted unexpectedly  
* Ransom note is detected  
* Systems become inaccessible due to encryption  
* Alerts from endpoint protection tools indicate ransomware activity

**4\. Roles & Responsibilities**  
**User** \- Reports unusual system behavior  
**IT/SOC Analyst** \- Investigates and initiates response  
**Security Team** \- Leads containment and eradication  
**Management** \- Decision-making and communication  
**Legal/Compliance** \- Handles regulatory obligations

**5\. Response Procedure**  
Step 1: Identification

* Confirm ransomware indicators (encrypted files, ransom note)  
* Identify affected systems and scope  
* Determine type/variant (if possible)

Step 2: Immediate Containment

* Isolate affected systems from network (disconnect LAN/WiFi)  
* Disable shared drives and network access  
* Block malicious IPs/domains  
* Stop lateral movement

Step 3: Preserve Evidence

* Capture system logs and memory (if possible)  
* Preserve affected files and ransom note  
* Document timeline of events  
* Avoid shutting down systems unless necessary

Step 4: Eradication

* Remove ransomware binaries and persistence mechanisms  
* Scan all systems for malware  
* Patch vulnerabilities exploited  
* Reset credentials (especially admin accounts)

Step 5: Recovery

* Restore systems from clean backups  
* Verify integrity of restored data  
* Reconnect systems gradually  
* Monitor for reinfection

Step 6: Communication

* Notify management and stakeholders  
* Inform affected users  
* Engage legal/compliance if required  
* Coordinate with law enforcement (if applicable)

  Step 7: Impact Assessment

* Identify affected data and systems  
* Assess data loss or exfiltration  
* Evaluate business impact and downtime

Step 8: Decision on Ransom Payment

* Evaluate risks of paying vs not paying  
* Follow legal and organizational policies  
* Engage leadership for decision-making

  		(Note: Payment is generally discouraged)

Step 9: Post-Incident Review

* Conduct root cause analysis  
* Identify security gaps (patching, access, backups)  
* Update policies and controls  
* Improve detection and response

**6\. Indicators of Compromise (IOCs)**

* Encrypted files with unusual extensions  
* Presence of ransom notes  
* Suspicious processes or executables  
* Unusual network traffic  
* Disabled security tools

7\. Tools (Optional)

* Endpoint Detection & Response (EDR)  
* SIEM / logging tools  
* Backup systems  
* Forensic tools

8\. Escalation Criteria  
Escalate if:

* Critical systems affected  
* Widespread infection  
* Data exfiltration suspected  
* Operations significantly disrupted

9\. Severity Levels

* High → Limited system impact  
* Critical → Widespread encryption / business disruption

10\. References

* NIST Incident Response Guidelines  
* Ransomware Response Best Practices

