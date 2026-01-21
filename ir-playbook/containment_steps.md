# Incident Response – Containment Steps  
Active Directory Brute Force Attack

This document outlines the immediate containment actions that should be taken
after detecting a credential brute-force attack against an Active Directory
environment.

The goal of containment is to **limit attacker impact**, **prevent further
access**, and **preserve evidence** for analysis.

---

## Incident Summary

- **Attack Type:** Credential brute-force
- **Target Account:** Jsmith
- **Target Host:** target-PC
- **Source IP:** 192.168.10.250
- **Source Host:** kali
- **Detection Method:** Splunk (Windows Security Event correlation)

---

## Containment Objectives

- Stop ongoing malicious authentication attempts
- Prevent attacker persistence or lateral movement
- Preserve logs and forensic evidence
- Minimize disruption to business operations

---

## Immediate Containment Actions

### 1. Disable or Lock the Affected User Account

**Action:**
- Temporarily disable or lock the user account `Jsmith` in Active Directory

**Rationale:**
- Prevents further unauthorized authentication attempts
- Stops potential lateral movement using compromised credentials

---

### 2. Block the Attacker Source IP Address

**Action:**
- Block source IP address `192.168.10.250` at:
  - Host-based firewall (Windows Defender Firewall)
  - Network boundary controls (if applicable)

**Rationale:**
- Prevents additional attack traffic from the identified source
- Limits attacker access while investigation continues

---

### 3. Monitor for Additional Affected Accounts

**Action:**
- Search for additional Event ID 4625 and 4624 activity targeting other users
- Identify any secondary accounts showing abnormal behavior

**Rationale:**
- Brute-force attacks often target multiple accounts
- Early detection reduces blast radius

---

### 4. Preserve Log Evidence

**Action:**
- Retain relevant Splunk logs
- Avoid clearing Windows Security logs on impacted systems

**Rationale:**
- Ensures evidence is available for root cause analysis
- Supports post-incident review and reporting

---

## Containment Status

| Control | Status |
|------|-------|
| Account Lock | Recommended |
| IP Blocking | Recommended |
| Log Preservation | Required |
| Additional Monitoring | Required |

---

## Conclusion

Containment actions focus on rapidly stopping attacker activity while maintaining
visibility into the environment. These steps provide the foundation for effective
eradication and recovery.
