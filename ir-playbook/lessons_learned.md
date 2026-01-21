# Lessons Learned – Active Directory Brute Force Incident

This document captures key lessons learned from the detection and response
to a credential brute-force attack in an Active Directory environment.

The purpose is to improve security posture, detection capabilities, and
response effectiveness.

---

## What Worked Well

- Centralized logging via Splunk enabled rapid detection
- Identity-focused investigation quickly identified the targeted user
- Source IP and workstation attribution were clearly observable
- Logs provided sufficient detail for response planning

---

## Identified Gaps

- No account lockout policy was enforced prior to the attack
- Authentication alerts were not automated
- Single-factor authentication increased credential risk

---

## Improvements and Recommendations

### 1. Implement Account Lockout Policies

**Recommendation:**
- Lock accounts after a defined number of failed attempts

**Benefit:**
- Limits brute-force effectiveness
- Reduces attack window

---

### 2. Enable Multi-Factor Authentication (MFA)

**Recommendation:**
- Require MFA for remote authentication where possible

**Benefit:**
- Prevents credential-based attacks even if passwords are compromised

---

### 3. Automate Detection and Alerting

**Recommendation:**
- Create Splunk alerts for excessive 4625 events
- Trigger alerts when failures are followed by a successful logon

**Benefit:**
- Reduces mean time to detect (MTTD)
- Improves SOC efficiency

---

### 4. Expand Logging Coverage

**Recommendation:**
- Extend Sysmon and Security logging to additional endpoints

**Benefit:**
- Improves visibility and forensic capabilities
- Enhances detection accuracy

---

## Framework Alignment

- **NIST CSF – DE.CM:** Improved monitoring and alerting
- **NIST CSF – RS.IM:** Continuous improvement of response processes
- **NIST CSF – PR.AC:** Strengthened access control policies

---

## Conclusion

This incident highlights the importance of:
- Strong authentication controls
- Centralized monitoring
- Rapid, structured response processes

Applying these lessons strengthens the organization’s defensive posture and
reduces risk from credential-based attacks.
