# Linux Suspicious Process Execution Monitoring Report

## 1. Overview

**Project:** Enterprise SOC & SIEM Monitoring Lab  
**SIEM Platform:** Wazuh 4.14.11  
**Endpoint:** Ubuntu Linux VM  
**Detection Category:** Suspicious Process Execution  
**Monitoring Tool:** Linux auditd  
**Audit Key:** `suspicious_script_exec`  
**Test Script:** `/tmp/suspicious_test.sh`  
**Status:** Audit event recorded; Wazuh alert not independently confirmed.

## 2. Objective

The objective was to monitor suspicious script execution on a Linux endpoint using auditd and forward the relevant audit events to Wazuh for security monitoring.

## 3. Lab Environment

| Component | Details |
|---|---|
| Wazuh Manager | 192.168.56.1 |
| Ubuntu Agent | 192.168.56.11 |
| Monitoring Tool | auditd |
| Log Source | /var/log/audit/audit.log |
| Audit Key | suspicious_script_exec |
| Test Script | /tmp/suspicious_test.sh |

## 4. Test Description

A controlled shell script was created in the Ubuntu VM:

    /tmp/suspicious_test.sh

The script was executed to generate an audit event.

An audit rule using the key `suspicious_script_exec` was configured to monitor the relevant execution activity.

The audit log was collected by the Wazuh agent through its configured audit log monitoring.

## 5. Monitoring and Detection

The following components were involved:

- Linux auditd recorded execution activity.
- The audit key identified the monitored activity.
- Wazuh Logcollector was configured to collect `/var/log/audit/audit.log`.
- The Wazuh Manager received and processed collected security events.

The audit activity was observed in the Linux audit log. However, a dedicated Wazuh alert for this specific script execution was not independently verified.

## 6. Security Significance

Monitoring process execution can help SOC analysts investigate:

- Unexpected shell script execution.
- Suspicious command execution.
- Unauthorized administrative activity.
- Potential malware execution.
- Attempts to execute scripts from temporary directories.

## 7. MITRE ATT&CK Relevance

**T1059.004 – Unix Shell**

Relevant when an attacker uses Unix shell commands or scripts to execute malicious activities.

This is a potential investigative mapping, not proof of malicious execution.

## 8. Evidence

Suggested screenshot location:

    screenshots/Suspicious Process Execution/

Recommended evidence:

1. Audit rule configuration.
2. Script creation.
3. Script execution.
4. Matching audit log entry showing `suspicious_script_exec`.

## 9. Conclusion

The lab demonstrated the use of Linux auditd to record suspicious script execution activity and the configuration of Wazuh to collect audit logs.

The audit event was recorded, but a dedicated Wazuh detection alert remains unverified.

**Result:** Audit-based process execution monitoring demonstrated; Wazuh alert validation pending.
