# Identity and Access Management (IAM) Controls  
Active Directory Security Implementation

This document outlines the Identity and Access Management (IAM) controls
implemented within the Active Directory environment and how they support
enterprise security and governance objectives.

---

## IAM Objectives

The IAM design in this lab focuses on:
- Centralized identity management
- Least privilege access
- Role-based access control
- Auditable authentication activity

---

## Centralized Identity Management

**Control:**
- Microsoft Active Directory used as the authoritative identity provider

**Implementation:**
- All users and computers are domain-managed
- Authentication is centralized and logged
- Domain policies apply uniformly across endpoints

**Security Benefit:**
Reduces identity sprawl and ensures consistent authentication enforcement.

---

## Organizational Unit (OU) Design

**Control:**
- Department-based Organizational Units (OUs)

**Implementation:**
- IT
- HR
- Employee

**Security Benefit:**
Allows targeted application of Group Policy Objects (GPOs) and supports
segmentation of security controls based on job function.

---

## Role-Based Access Control (RBAC)

**Control:**
- Group-based permissions instead of individual user assignments

**Implementation:**
- Domain groups used to control Remote Desktop access
- Administrative privileges separated from standard user access

**Security Benefit:**
Reduces privilege misuse and simplifies access reviews.

---

## Authentication Controls

**Control:**
- Domain authentication enforced for all domain-joined systems

**Implementation:**
- Windows 10 endpoint joined to MEM.LOCAL domain
- Authentication events logged centrally
- NTLM authentication activity monitored

**Security Benefit:**
Enables detection of abnormal authentication patterns and credential abuse.

---

## Monitoring and Auditability

**Control:**
- Centralized logging of authentication events

**Implementation:**
- Event IDs 4624 (successful logon) and 4625 (failed logon) forwarded to Splunk
- Source IP address and workstation name captured
- User activity traceable across systems

**Security Benefit:**
Provides audit-ready evidence for investigations, compliance reviews, and
incident response.

---

## Risk Reduction Summary

| Risk | Mitigation |
|----|-----------|
| Unauthorized access | Centralized authentication |
| Excessive privileges | Group-based RBAC |
| Credential attacks | Log-based detection |
| Lack of audit trails | SIEM integration |

---

## Conclusion

The IAM controls implemented in this environment demonstrate:
- Practical enforcement of least privilege
- Clear separation of roles and access rights
- Strong audit and monitoring capabilities

These controls support both operational security needs and GRC requirements,
bridging technical implementation with governance expectations.
