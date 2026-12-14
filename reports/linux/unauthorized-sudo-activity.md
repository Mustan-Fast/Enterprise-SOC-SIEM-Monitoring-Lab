# Linux Unauthorized Sudo Attempt Detection Report

## 1. Overview

**Project:** Enterprise SOC & SIEM Monitoring Lab  
**SIEM Platform:** Wazuh 4.14.11  
**Endpoint:** Ubuntu Linux VM  
**Detection Category:** Privilege Escalation Monitoring  
**Test Account:** SOC lab test user  
**Evidence Folder:** `screenshots/Unauthorized sudo attempt/`

## 2. Objective

The objective was to investigate whether Wazuh could monitor suspicious or unauthorized attempts to execute commands with elevated privileges on a Linux endpoint.

## 3. Lab Environment

| Component | Details |
|---|---|
| Wazuh Manager | 192.168.56.1 |
| Ubuntu Agent | 192.168.56.11 |
| Log Source | /var/log/auth.log |
| Monitoring Component | Wazuh Logcollector |
| Detection Type | Sudo authentication and execution events |

## 4. Test Description

A controlled sudo activity was performed on the Ubuntu endpoint using a non-root account.

The test involved attempting to execute a privileged command and observing the resulting authentication and authorization events.

Example command:

    sudo -k
    sudo id

The `sudo -k` command invalidates cached sudo credentials so that authentication can be requested again.

## 5. Detection Results

Historical Wazuh records included the following related event types:

| Rule ID | Severity | Description |
|---|---:|---|
| 5402 | Level 3 | Successful sudo to ROOT executed |
| 5501 | Not established | PAM login session opened |
| 5502 | Not established | PAM login session closed |

**Important:** Rule 5402 represents successful sudo execution. It does not establish that an unauthorized attempt was denied.

A denied sudo attempt must be supported by the corresponding authentication log entry and its Wazuh alert before being reported as a confirmed detection.

## 6. Security Significance

Monitoring sudo activity helps SOC analysts investigate:

- Unauthorized administrative access attempts.
- Suspicious privilege escalation.
- Unexpected execution of privileged commands.
- Misuse of administrative accounts.
- Changes in privilege usage patterns.

## 7. MITRE ATT&CK Relevance

**T1548.003 – Sudo and Sudo Caching**

Relevant when an attacker abuses sudo permissions to elevate privileges.

This is a potential investigative mapping, not proof of malicious activity.

## 8. Evidence

Evidence should be collected from:

- Wazuh Dashboard authentication events.
- Ubuntu `/var/log/auth.log`.
- The `Unauthorized sudo attempt` screenshot folder.

Suggested screenshot:

    screenshots/Unauthorized sudo attempt/01-sudo-activity-alert.png

Capture the complete event details, including the rule ID, severity, username, and event description.

## 9. Conclusion

The lab provides evidence of sudo activity monitoring on the Ubuntu endpoint. Historical Rule 5402 confirms successful sudo execution.

A denied unauthorized sudo attempt has not yet been independently verified from the available historical records.

**Result:** Sudo activity monitoring demonstrated; denied unauthorized attempt requires further verification.
