# Linux File Integrity Monitoring (FIM) Detection Report

## 1. Overview

**Project:** Enterprise SOC & SIEM Monitoring Lab  
**SIEM Platform:** Wazuh  
**Endpoint:** Ubuntu Linux VM  
**Detection Category:** File Integrity Monitoring (FIM)  
**Evidence Date:** December 9, 2026  
**Status:** Previously confirmed

## 2. Objective

The objective of this test was to verify that Wazuh could monitor critical Linux directories and detect unauthorized file-system changes, including file creation, modification, and deletion.

## 3. Lab Environment

| Component | Details |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Endpoint | Ubuntu Linux VM |
| Wazuh Manager | 192.168.56.1 |
| Ubuntu Agent | 192.168.56.11 |
| Monitoring Component | Wazuh Syscheck |
| Detection Type | File Integrity Monitoring |

## 4. Test Description

The FIM test involved changes to monitored Linux files and directories.

The activities included:

- Creating a test file in a monitored directory.
- Modifying an existing monitored file.
- Deleting a monitored file.
- Monitoring file integrity changes through Wazuh.

Wazuh Syscheck collected the file-system events and generated security alerts.

## 5. Detection Results

The following alerts were visible in the Wazuh Dashboard's historical event records.

| Rule ID | Severity | Alert Description |
|---|---|---|
| 554 | Level 5 | File added to the system |
| 550 | Level 7 | Integrity checksum changed |
| 553 | Level 7 | File deleted |

### Alert Analysis

**Rule 554 – File Added to the System**

Wazuh detected the creation of a new file in a monitored location. This can indicate unauthorized file creation or an unexpected change to the system.

**Rule 550 – Integrity Checksum Changed**

Wazuh detected a change in the integrity checksum of a monitored file. This indicates that the file's contents or relevant integrity attributes changed.

**Rule 553 – File Deleted**

Wazuh detected the deletion of a monitored file. Unexpected deletion can indicate tampering or an attempt to remove system evidence.

## 6. Security Significance

File Integrity Monitoring helps SOC analysts identify:

- Unauthorized file modifications.
- Suspicious file creation.
- Deletion of important files.
- Potential system tampering.
- Changes to sensitive configuration files.

These detections support endpoint monitoring and incident investigation.

## 7. MITRE ATT&CK Relevance

Potential investigative relevance:

- **T1565 – Data Manipulation:** Relevant when unauthorized changes manipulate data or system information.
- **T1070 – Indicator Removal:** Relevant when deletion is intended to remove evidence or indicators.

These are potential investigative mappings, not confirmed attacker techniques based on the FIM alerts alone.

## 8. Evidence

Historical Wazuh Dashboard records from December 9, 2026, showed:

- Rule 554 – File added to the system.
- Rule 550 – Integrity checksum changed.
- Rule 553 – File deleted.

**Suggested screenshot:** `screenshots/File Integrity Monitoring/01-historical-fim-alerts.png`

The screenshot should show the alert timestamps, Ubuntu agent name, rule IDs, severity levels, and descriptions.

## 9. Conclusion

The historical Wazuh records confirm that Ubuntu previously communicated with the Wazuh Manager and generated File Integrity Monitoring alerts.

Wazuh successfully detected file creation, modification, and deletion events on the Ubuntu endpoint.

The current Ubuntu agent connectivity issue is a separate operational problem and does not invalidate these historical detections.

**Result:** Historical FIM detection successfully demonstrated.
