# Linux Successful SSH Authentication Monitoring Report

## 1. Overview

**Project:** Enterprise SOC & SIEM Monitoring Lab  
**SIEM Platform:** Wazuh 4.14.11  
**Source Endpoint:** Kali Linux VM  
**Destination Endpoint:** Ubuntu Linux VM  
**Detection Category:** SSH Authentication Monitoring  
**Activity:** Successful SSH Login  
**Status:** Historical activity observed in Wazuh.

## 2. Objective

The objective was to verify that Wazuh could monitor successful SSH authentication activity between Linux endpoints and collect relevant authentication events.

## 3. Lab Environment

| Component | Details |
|---|---|
| Wazuh Manager | 192.168.56.1 |
| Source | Kali Linux VM |
| Source IP | 192.168.56.10 |
| Destination | Ubuntu Linux VM |
| Destination IP | 192.168.56.11 |
| Log Source | /var/log/auth.log |
| Monitoring Component | Wazuh Logcollector |

## 4. Test Description

A successful SSH connection was established from the Kali VM to the Ubuntu VM.

The connection used the SSH service to authenticate to the Ubuntu endpoint.

Example command:

    ssh kali@192.168.56.11

The Ubuntu authentication log recorded the successful authentication and associated PAM session activity.

## 5. Detection Results

Historical Wazuh records included:

| Rule ID | Severity | Description |
|---|---:|---|
| 5501 | Not established | PAM login session opened |
| 5502 | Not established | PAM login session closed |
| 5402 | Level 3 | Successful sudo to ROOT executed |

These records demonstrate authentication and privilege-related monitoring. However, the available historical events do not independently establish that every listed event belonged to the same SSH session.

## 6. Security Significance

Successful SSH authentication monitoring helps SOC analysts:

- Identify remote access to Linux endpoints.
- Investigate unexpected login activity.
- Track administrative sessions.
- Correlate successful and failed authentication attempts.
- Identify potentially compromised credentials.

## 7. MITRE ATT&CK Relevance

**T1021.004 – Remote Services: SSH**

Relevant when an attacker uses SSH to access another system remotely.

The lab activity was authorized and performed for security monitoring purposes.

## 8. Evidence

Suggested screenshot location:

    screenshots/Successful SSH Authentication/

Recommended screenshots:

1. SSH connection from Kali to Ubuntu.
2. Ubuntu authentication log showing successful authentication.
3. Wazuh Dashboard showing the corresponding authentication events.

## 9. Conclusion

The lab demonstrated successful SSH remote access between two Linux virtual machines and historical monitoring of authentication and session-related events through Wazuh.

**Result:** Successful SSH authentication activity demonstrated and historical monitoring evidence identified.
