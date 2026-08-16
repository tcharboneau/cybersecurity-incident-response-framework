# ENTERPRISE INCIDENT RESPONSE POLICY
**Document ID:** POL-IR-2026-003  
**Classification:** Internal Corporate Policy  
**Framework Alignment:** NIST SP 800-61 r2 / CompTIA Security+  

## 1. OBJECTIVE & SCOPE
This policy defines the organizational structure, authority lines, and mandatory response lifecycle for identifying, managing, and recovering from information security incidents. This policy applies globally across all corporate business units, operational networks, and cloud-hosted infrastructure assets.

## 2. THE INCIDENT RESPONSE LIFECYCLE
The company formally adopts the National Institute of Standards and Technology (NIST) SP 800-61 r2 incident management standard. All security events must be triaged according to the following four distinct operational phases:
1. **Preparation:** Maintaining tools, active monitoring systems, and trained personnel.
2. **Detection & Analysis:** Identifying anomalies, validating alerts, and scoping the breach.
3. **Containment, Eradication & Recovery:** Isolating affected systems, purging threats, and restoring normal operations.
4. **Post-Incident Activity:** Documenting lessons learned to harden corporate defenses against future attacks.

## 3. INCIDENT SEVERITY MATRIX
Incidents must be triaged immediately by an analyst to determine their operational severity and activate the correct communication channels.

| Severity Level | Definition / Criteria | Business Impact Examples | Authorized Responders |
| :--- | :--- | :--- | :--- |
| 🔴 **SEV-1 (CRITICAL)** | Widespread, destructive compromise affecting core infrastructure or involving massive exfiltration of regulated corporate data. | Active corporate-wide ransomware encryption; exposed customer database containing cleartext data. | CSIRT Lead, CISO, Legal Counsel, Executive Leadership Board. |
| 🟡 **SEV-2 (HIGH)** | Significant compromise isolated to a single department, production application, or high-privilege account. | Single administrative account compromised on AWS; malware outbreak on an engineering server subnet. | Cybersecurity Analyst Team, Infrastructure Lead. |
| 🔵 **SEV-3 (MEDIUM/LOW)** | Isolated security event with low potential for business disruption or lateral movement. | Single employee receiving a targeted phishing email; a blocked unauthorized port scan alert on the firewall. | Helpdesk Support, Junior Security Analyst. |

## 4. COMMUNICATIONS & INCIDENT REPORTING MANDATE
* **Internal Notification SLA:** Any event validated as a **SEV-1 Critical Incident** must be escalated to the Chief Information Security Officer (CISO) within **15 minutes** of confirmation.
* **External Regulatory Reporting:** In compliance with global data protection standard acts, if regulated corporate or customer data is confirmed to be breached, Legal Counsel must notify appropriate regulatory authorities within **72 hours**.
