# Incident Response – Eradication and Recovery  
Active Directory Brute Force Attack

This document describes the steps required to fully remove the attacker’s
presence from the environment and restore normal operations after containment.

---

## Eradication Objectives

- Remove any attacker access or persistence
- Eliminate compromised credentials
- Reduce likelihood of attack recurrence

---

## Eradication Steps

### 1. Reset Affected Credentials

**Action:**
- Force password reset for user `Jsmith`
- Invalidate any cached credentials or active sessions

**Rationale:**
- Ensures compromised credentials can no longer be used
- Eliminates attacker access gained through brute-force success

---

### 2. Review Group Memberships and Privileges

**Action:**
- Audit group memberships for the affected user
- Verify no unauthorized elevation of privileges occurred

**Rationale:**
- Prevents attackers from maintaining elevated access
- Ensures least privilege enforcement

---

### 3. Inspect Target System for Signs of Persistence

**Action:**
- Review system logs for abnormal activity
- Check for unauthorized scheduled tasks, services, or registry changes

**Rationale:**
- Ensures attacker did not establish persistence mechanisms
- Confirms system integrity

---

## Recovery Steps

### 1. Re-enable User Account (If Appropriate)

**Action:**
- Re-enable the user account after password reset
- Require user authentication with new credentials

**Rationale:**
- Restores legitimate access while maintaining security controls

---

### 2. Strengthen Authentication Policies

**Action:**
- Enforce account lockout policies for repeated failed logons
- Increase password complexity requirements

**Rationale:**
- Reduces effectiveness of brute-force attacks
- Improves overall authentication resilience

---

### 3. Increase Monitoring and Alerting

**Action:**
- Configure alerts for excessive Event ID 4625 activity
- Monitor for failed-to-successful authentication patterns

**Rationale:**
- Enables faster detection of future attacks
- Improves SOC response time

---

## Recovery Validation

| Validation Check | Status |
|----------------|--------|
| Credential Reset | Required |
| Privilege Review | Required |
| System Integrity | Required |
| Monitoring Enhanced | Required |

---

## Conclusion

Eradication and recovery restore trust in the identity environment and ensure
that attacker access has been fully removed. These steps also strengthen
controls to prevent similar attacks in the future.
