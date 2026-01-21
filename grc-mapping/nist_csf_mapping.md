# NIST Cybersecurity Framework (CSF) Mapping  
Active Directory & Splunk Detection Lab

This document maps the technical controls, detections, and investigative actions
implemented in this lab to the NIST Cybersecurity Framework (CSF).

The goal is to demonstrate governance, risk, and compliance (GRC) alignment
through practical, verifiable security controls rather than theoretical policy
statements.

---

## Overview

- **Framework:** NIST Cybersecurity Framework (CSF)
- **Environment:** Active Directory domain with centralized SIEM monitoring
- **Focus Areas:** Identity protection, continuous monitoring, detection,
  incident analysis, and mitigation

---

## PR – Protect Function

### PR.AC – Identity Management, Authentication, and Access Control

**Implemented Controls:**
- Active Directory domain enforcing centralized authentication
- Organizational Units (OUs) aligned to business roles (IT, HR, Employee)
- Group-based access control for Remote Desktop access
- Domain-joined endpoint authentication enforced via AD

**Evidence:**
- OU structure scoped by department
- Group Policy Objects (GPOs) applied at OU level
- Domain join using standard user credentials
- Controlled RDP access via domain groups

**Security Outcome:**
Ensures only authorized users can authenticate and access domain resources,
reducing the risk of unauthorized privilege escalation.

---

## DE – Detect Function

### DE.CM – Security Continuous Monitoring

**Implemented Controls:**
- Windows Security logs collected via Splunk Universal Forwarder
- Centralized log aggregation in Splunk Enterprise
- Continuous monitoring of authentication activity

**Evidence:**
- Ingestion of Event IDs 4624 (successful logon) and 4625 (failed logon)
- Endpoint telemetry visibility across domain controller and client systems
- Source IP and workstation attribution captured in logs

**Security Outcome:**
Provides continuous visibility into authentication behavior, enabling early
detection of brute-force and credential-based attacks.

---

## RS – Respond Function

### RS.AN – Analysis

**Implemented Controls:**
- User-centric investigation using Splunk searches
- Correlation of failed and successful authentication events
- Attribution of attack activity to a specific source host and IP address

**Evidence:**
- Identification of targeted domain user
- Detection of repeated authentication failures
- Successful logon following failures
- Consistent source IP (192.168.10.250) and workstation name (kali)

**Security Outcome:**
Allows analysts to determine scope, impact, and root cause of authentication
attacks quickly and accurately.

---

### RS.MI – Mitigation

**Planned Response Actions:**
- Disable or lock compromised accounts
- Reset affected credentials
- Block malicious source IP addresses
- Review group memberships and access rights

**Evidence:**
- Incident response recommendations documented in the detection analysis
- Clear containment and remediation steps defined

**Security Outcome:**
Limits attacker persistence, reduces blast radius, and prevents recurrence.

---

## Summary

This lab demonstrates alignment with the NIST CSF through:
- Enforced identity and access controls
- Continuous log-based monitoring
- Effective detection and investigation of authentication attacks
- Documented response and mitigation planning

The implementation reflects real-world GRC practices by translating technical
controls into measurable security outcomes.
