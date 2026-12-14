# Windows Service Installation Detection

## 1. Overview

This lab demonstrated how a SOC analyst can monitor Windows service installation events using Windows Event Logs and Wazuh SIEM.

**Objective:** Detect newly installed Windows services that could potentially be abused for persistence or execution.

## 2. Environment

- Operating System: Windows 10
- SIEM: Wazuh 4.14.11
- Log Source: Windows System Event Log
- Event Provider: Service Control Manager
- Windows Event ID: 7045
- Test Service: `SOC_Lab_Service`

## 3. Activity Simulation

A test Windows service named `SOC_Lab_Service` was created using PowerShell:

```powershell
sc.exe create SOC_Lab_Service binPath= "C:\Windows\System32\cmd.exe /c exit" start= demand
```

A later creation attempt returned error 1073 because the service already existed. Querying the service confirmed that it was present and stopped.

```powershell
sc.exe query SOC_Lab_Service
```

## 4. Windows Event Evidence

Windows recorded the service installation activity in the System event log.

| Field | Value |
|---|---|
| Event ID | 7045 |
| Provider | Service Control Manager |
| Event description | A service was installed in the system |
| Service name | `SOC_Lab_Service` |
| Event timestamp | December 13, 2026, 11:36:13 AM |
| Queried service state | STOPPED |

Event ID 7045 records service installation. A stopped service can still be relevant to an investigation because installation itself may be suspicious.

## 5. Wazuh Detection

| Field | Value |
|---|---|
| Wazuh Rule ID | 61138 |
| Alert Level | 5 |
| Detection | Windows service installation |
| Windows Event ID | 7045 |

Wazuh generated an alert for the service installation event.

A custom Rule 100104 was explored during the lab, but its detection was not validated. Therefore, this report records the confirmed built-in Rule 61138.

## 6. Security Significance

Attackers may install Windows services to maintain persistence or execute programs under system privileges.

A SOC analyst should investigate:

- Service name and display name.
- Service executable path.
- Service account and startup type.
- Who created the service.
- Whether the installation was authorized.
- Related process creation and system events.

## 7. MITRE ATT&CK Mapping

- **T1543.003 – Create or Modify System Process: Windows Service**

This technique covers creating or modifying Windows services to execute malicious code or maintain persistence.

The lab demonstrates detection of service installation activity, not a confirmed malicious compromise.

## 8. Result

**Status: Successful**

Windows generated Event ID 7045 for the `SOC_Lab_Service` installation. Wazuh detected the event using built-in Rule 61138, Level 5.

The service was confirmed to exist and was stopped when queried.

## 9. Screenshots and Evidence

Screenshots are stored in:

`screenshots/ Windows Service Installation Detection/`

| Screenshot | Evidence |
|---|---|
| `widowterminal.png` | Windows terminal and service-related commands |
| `Screenshot from 2026-12-13 11-40-25.png` | Service status and Windows Event ID 7045 evidence |
| `wazhualert.png` | Wazuh service installation alert |
| `CustomeRule.png` | Custom rule configuration exploration |


