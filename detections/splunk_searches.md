# Splunk Detection Searches – Active Directory Brute Force Lab

This document contains the primary Splunk searches used to detect and investigate
authentication-based attack activity against an Active Directory environment.

All detections were validated in a controlled lab environment using:
- Windows Server 2022 (Domain Controller)
- Windows 10 domain-joined endpoint
- Ubuntu Splunk Server
- Kali Linux attacker VM

---

## 1. User-Centric Authentication Investigation

### Purpose
Identify authentication activity associated with a specific domain user during a suspected attack window.

### SPL Query
```spl
index="endpoint" Account_Name="Jsmith"
