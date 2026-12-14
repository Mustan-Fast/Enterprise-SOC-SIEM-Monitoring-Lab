# Wazuh SOC Lab – Detection Use Cases

## 1. Introduction

This document describes the security detection use cases implemented and tested in the Wazuh SOC home lab.

The objective was to simulate controlled security activities on Linux and Windows endpoints, collect the resulting security events, and verify whether Wazuh generated alerts.

The exercises cover authentication monitoring, file integrity monitoring, privilege escalation indicators, Windows Defender events, and persistence-related activities.

## 2. Detection Use Case Summary

| No. | Detection Use Case | Endpoint | Wazuh Rule ID | Severity |
|---|---|---|---|---|
| 1 | Invalid SSH Login Attempt | Ubuntu | 5710 | 5 – Medium |
| 2 | File Added or Modified | Ubuntu | 554 / 550 | 5 / 7 |
| 3 | Unauthorized Administrator Addition | Windows 10 | 100102 (Custom) | 15 – Custom Critical |
| 4 | Windows Defender Malware Detection | Windows 10 | 62123 | 12 – High |
| 5 | Windows Defender Quarantine Event | Windows 10 | 62124 | 3 – Low |
| 6 | Windows Failed Login Attempt | Windows 10 | 60122 | 5 – Medium |
| 7 | Windows Scheduled Task Creation | Windows 10 | 60228 | 4 – Low |
| 8 | Windows Service Installation | Windows 10 | 61138 | 5 – Medium |

*Severity levels are Wazuh rule levels. Rule 100102 is a custom lab rule with a manually assigned level of 15; it does not establish that a real compromise occurred.*

## 3. Linux Detection Use Cases

### 3.1 Invalid SSH Login Attempt

**Objective:** Detect attempts to authenticate using a non-existent Linux account.

**Testing activity:**

Repeated SSH login attempts were performed from the Kali Linux machine against the Ubuntu endpoint using a non-existent username.

**Source and destination:**
- Source: Kali Linux – `192.168.56.10`
- Destination: Ubuntu VM – `192.168.56.11`

**Detection result:**
- Rule ID: `5710`
- Description: `sshd: Attempt to login using a non-existent user`
- Severity: Level 5

**Security relevance:**

Repeated invalid login attempts may indicate username enumeration, brute-force activity, or unauthorized access attempts.

### 3.2 File Integrity Monitoring (FIM)

**Objective:** Detect unauthorized file creation and modification in a monitored Linux directory.

**Testing activity:**

A test directory was monitored using Wazuh File Integrity Monitoring:

`/etc/soc-fim-lab`

A test file named `unauthorized-test.txt` was created and modified.

**Detection result:**
- Rule ID: `554` – File added.
- Rule ID: `550` – File modified.

**Security relevance:**

File integrity monitoring helps identify unexpected changes to important system files and directories.

## 4. Windows Detection Use Cases

### 4.1 Unauthorized Administrator Addition

**Objective:** Detect a user being added to the local Windows Administrators group.

**Testing activity:**

A controlled test account named `soc_admin_test` was created and added to the local Administrators group.

Windows Security Event ID `4732` recorded the group membership change.

**Custom Wazuh detection:**
- Rule ID: `100102`
- Severity: Level 15
- Description: `CRITICAL: A user was added to the local Administrators security group. Possible unauthorized privilege escalation.`
- MITRE ATT&CK: `T1098 – Account Manipulation`

**Security relevance:**

Unexpected administrator group membership changes may indicate privilege escalation or unauthorized account manipulation.

**Cleanup:** The test account was removed from the Administrators group and deleted after testing.

### 4.2 Windows Defender Malware Detection Simulation

**Objective:** Validate whether Wazuh can collect and detect Windows Defender security events.

**Testing activity:**

The harmless EICAR antivirus test file was used to trigger Windows Defender detection.

EICAR is a standardized antivirus test signature. It is not real malware.

**Detection result:**
- Windows Event ID: `1116`
- Wazuh Rule ID: `62123`
- Severity: Level 12 – High
- Event: Malware detection.

A subsequent Defender quarantine event was also observed:

- Windows Event ID: `1117`
- Wazuh Rule ID: `62124`
- Severity: Level 3
- Event: Malware action or quarantine.

**Security relevance:**

This exercise validates the collection of antivirus detection and remediation events through Wazuh.

### 4.3 Windows Failed Login Attempt

**Objective:** Monitor unsuccessful Windows authentication attempts.

**Testing activity:**

Windows failed logon auditing was enabled, and a controlled unsuccessful login attempt was performed.

**Detection result:**
- Windows Event ID: `4625`
- Wazuh Rule ID: `60122`
- Severity: Level 5

**Security relevance:**

Repeated failed logins can indicate password guessing, brute-force attempts, or unauthorized access.

### 4.4 Windows Scheduled Task Creation

**Objective:** Detect the creation of a scheduled task that could potentially be used for persistence.

**Testing activity:**

A controlled scheduled task named `SOC_Lab_Persistence_Test` was created on the Windows endpoint.

**Detection result:**
- Windows Event ID: `4698`
- Wazuh Rule ID: `60228`
- Description: `A scheduled task was created`
- Severity: Level 4
- MITRE ATT&CK: `T1053 – Scheduled Task/Job`

**Security relevance:**

Attackers may use scheduled tasks to execute programs automatically or maintain persistence on a compromised endpoint.

### 4.5 Windows Service Installation

**Objective:** Detect the installation of a new Windows service.

**Testing activity:**

A controlled service named `SOC_Lab_Service` was created using the Windows Service Control utility.

Command used:

```cmd
sc.exe create SOC_Lab_Service binPath= "C:\Windows\System32\cmd.exe /c exit" start= demand
```

Windows System Event ID `7045` recorded the service installation.

**Detection result:**
- Windows Event ID: `7045`
- Wazuh Rule ID: `61138`
- Description: `New Windows Service Created`
- Severity: Level 5
- MITRE ATT&CK: `T1543.003 – Windows Service`

**Security relevance:**

Unexpected service installation may indicate an attempt to establish persistence or execute programs with elevated privileges.

## 5. Detection Validation Process

The following process was used to validate detection use cases:

1. Prepare the monitored endpoint.
2. Perform a controlled security test.
3. Generate the corresponding operating system event.
4. Confirm that the Wazuh agent collects the event.
5. Search for the event in Wazuh alerts.
6. Verify the rule ID, severity, endpoint, and event details.
7. Capture screenshots as supporting evidence.
8. Document the detection and its security relevance.

Example command used on the Wazuh server to search for a specific service installation alert:

```bash
sudo grep -aF 'SOC_Lab_Service' /var/ossec/logs/alerts/alerts.json | tail -5
```

## 6. Detection Evidence

Screenshots are stored in the project's `screenshots/` directory.

Evidence folders include:

- `invalid SSH login attempt/`
- `Unauthorized Administrator Addition/`
- `Unauthorized sudo attempt/`
- `Windows Defender Malware Detection and Quarantine Simulation (EICAR Test File)/`
- `Scheduled Task Created/`
- ` Windows Service Installation Detection/`

These screenshots provide evidence of the test activities and the resulting Wazuh detections.

## 7. Limitations and Future Improvements

The lab demonstrates several working detection scenarios, but not every simulated activity has a confirmed dedicated alert.

Future improvements include:

- Validate and refine custom rules for persistence detection.
- Develop additional Linux audit-based detections.
- Investigate cron job persistence events.
- Improve alert severity and false-positive handling.
- Add incident investigation reports for high-severity alerts.
- Map additional detections to the MITRE ATT&CK framework.

## 8. Conclusion

The detection exercises demonstrate how Wazuh can monitor Linux and Windows endpoints and identify security-relevant activity.

The lab provides practical experience in authentication monitoring, file integrity monitoring, Windows security event analysis, antivirus event collection, and persistence detection.

These use cases form the foundation of the project's SOC monitoring and detection capabilities.
