# Notable Security Events – Active Directory Brute Force Detection

This document summarizes the key security-relevant events identified during a
controlled Active Directory brute-force attack simulation.

The objective of this analysis was to validate:
- Endpoint log visibility
- Identity-based detection
- Attacker attribution
- Incident response readiness

All activity occurred in an isolated lab environment and was analyzed using
Splunk Enterprise.

---

## Lab Context

- **Domain:** MEM.LOCAL  
- **Domain Controller:** Windows Server 2022  
- **Endpoint:** Windows 10 (domain-joined)  
- **SIEM:** Splunk Enterprise (Ubuntu Server)  
- **Attacker VM:** Kali Linux  
- **Network:** 192.168.10.0/24 (VirtualBox NAT Network)

---

## Event 1: Repeated Failed Authentication Attempts

- **Event ID:** 4625 (Failed Logon)
- **Log Source:** WinEventLog:Security
- **Target Host:** target-PC
- **Target Account:** Jsmith
- **Account Domain:** MEM
- **Source IP Address:** 192.168.10.250
- **Authentication Package:** NTLM

### Description
Multiple failed authentication attempts were detected against the domain user
`Jsmith` within a short time window. The failures originated from a single
external source and targeted the same endpoint repeatedly.

This pattern is consistent with brute-force or password-guessing activity
rather than normal user behavior.

---

## Event 2: Successful Authentication After Failures

- **Event ID:** 4624 (Successful Logon)
- **Log Source:** WinEventLog:Security
- **Target Host:** target-PC
- **Target Account:** Jsmith
- **Source IP Address:** 192.168.10.250

### Description
Following multiple failed authentication attempts, a successful logon event
was recorded for the same user account and source IP address.

A successful authentication occurring after repeated failures significantly
increases the likelihood of credential compromise and requires immediate
security review.

---

## Event 3: Attacker Source Attribution

- **Source Workstation Name:** kali
- **Source IP Address:** 192.168.10.250
- **Attack Vector:** Remote authentication (RDP)
- **Log Evidence:** WinEventLog:Security (Event IDs 4624, 4625)

### Description
Correlation of Windows Security logs confirmed that all failed and successful
authentication attempts originated from a Kali Linux attacker VM.

The consistent source IP address and workstation name enabled confident
attribution of the attack activity to a single malicious host.

---

## Event Correlation Summary

| Indicator | Value |
|--------|------|
| Targeted User | Jsmith |
| Target System | target-PC |
| Attack Type | Credential brute-force |
| Source IP | 192.168.10.250 |
| Source Host | kali |
| Detection Method | Log correlation in Splunk |
| Risk Level | Medium–High |

---

## Security Impact Assessment

- **Confidentiality Risk:** Medium  
- **Integrity Risk:** Medium  
- **Availability Risk:** Low  

A compromised domain user account could be leveraged for lateral movement,
privilege escalation, or persistence within an enterprise environment.

---

## Recommended Incident Response Actions

### Containment
- Disable or lock the affected user account
- Block the source IP address at the network boundary
- Monitor for additional authentication attempts

### Eradication
- Reset user credentials
- Review group memberships and delegated privileges
- Audit recent authentication activity for related accounts

### Recovery
- Re-enable the account with enforced password reset
- Enforce stronger password policies or account lockout thresholds
- Continue heightened monitoring for repeat activity

### Lessons Learned
- Implement account lockout policies for repeated failures
- Enable MFA for remote authentication where possible
- Create alert thresholds for excessive Event ID 4625 occurrences

---

## Framework Alignment

This detection and response activity aligns with the following NIST CSF functions:

- **PR.AC (Protect – Access Control):** Identity and authentication management
- **DE.CM (Detect – Continuous Monitoring):** Log-based monitoring and correlation
- **RS.AN (Respond – Analysis):** Event investigation and impact assessment
- **RS.MI (Respond – Mitigation):** Containment and remediation planning

---

## Conclusion

This analysis demonstrates the ability to:
- Detect authentication-based attacks using SIEM telemetry
- Perform identity-focused investigations
- Attribute malicious activity to a specific source
- Develop actionable incident response recommendations

The workflow mirrors real-world SOC investigation processes and highlights
practical defensive security skills rather than tool-only usage.
