# Windows Scheduled Task Creation Detection

## 1. Overview

This lab simulated the creation of a Windows scheduled task to demonstrate how a SOC analyst can monitor potential persistence mechanisms.

**Objective:** Detect scheduled task creation through Windows Security auditing and Wazuh SIEM.

## 2. Environment

- Operating System: Windows 10
- SIEM: Wazuh 4.14.11
- Log Source: Windows Security Event Log
- Windows Event ID: 4698
- Test Activity: Scheduled task creation

## 3. Activity Simulation

A scheduled task was created on the Windows endpoint as part of a controlled security monitoring exercise.

Scheduled tasks can be abused by attackers to execute programs automatically at specified times or system events.

## 4. Windows Security Event Evidence

| Field | Value |
|---|---|
| Event ID | 4698 |
| Event description | A scheduled task was created |
| Log Source | Microsoft-Windows-Security-Auditing |
| Activity | Scheduled task creation |

Event ID 4698 records the creation of a scheduled task. The task name and creator account should be reviewed in the event details.

## 5. Wazuh Detection

| Field | Value |
|---|---|
| Wazuh Rule ID | 60228 |
| Alert Level | 4 |
| Detection | Scheduled task created |

Wazuh detected the Windows scheduled task creation event and generated an alert using Rule 60228.

The proposed custom Rule 100103 was not validated, so this report records the confirmed built-in detection only.

## 6. Security Significance

Scheduled tasks can be used for legitimate administration, but unauthorized task creation may indicate persistence or suspicious automated execution.

A SOC analyst should investigate:

- Task name and configured action.
- Creator account.
- Execution command and program path.
- Trigger and schedule.
- Whether the task was authorized.
- Related process and authentication events.

## 7. MITRE ATT&CK Mapping

- **T1053 – Scheduled Task/Job**

This technique describes the abuse of scheduled task mechanisms for execution or persistence.

The lab validates monitoring of the activity; it does not prove malicious intent.

## 8. Result

**Status: Successful**

Windows generated Event ID 4698 after scheduled task creation. Wazuh detected the event and generated Rule 60228, Level 4.

## 9. Screenshots and Evidence

All screenshots are stored in:

`screenshots/Scheduled Task Created/`

| Screenshot | Evidence |
|---|---|
| `CreateTask.png` | Creation of the Windows scheduled task |
| `WazhuDetection.png` | Wazuh detection alert for scheduled task creation |


