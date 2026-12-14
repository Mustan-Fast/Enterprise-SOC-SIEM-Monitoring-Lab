# Windows Failed Login Attempt Detection

## 1. Overview

This lab simulated an unsuccessful Windows authentication attempt to test whether Windows Security logs and Wazuh could detect suspicious login activity.

**Objective:** Detect failed authentication attempts and monitor Windows Event ID 4625 through Wazuh SIEM.

## 2. Environment

- Operating System: Windows 10
- SIEM: Wazuh 4.14.11
- Log Source: Windows Security Event Log
- Event ID: 4625

## 3. Attack Simulation

An incorrect login attempt was performed on the Windows endpoint using invalid authentication credentials.

The failed attempt generated a Windows Security event.

## 4. Windows Event Evidence

| Field | Value |
|---|---|
| Event ID | 4625 |
| Event description | An account failed to log on |
| Event category | Logon |
| Result | Failed authentication |

Event ID 4625 is generated when a logon attempt fails. The exact account name, logon type, source address, and failure reason should be taken from the event details when available.

## 5. Wazuh Detection

| Wazuh Rule ID | Level | Description |
|---|---:|---|
| 60122 | 5 | Windows failed login attempt |

Wazuh received the Windows security event and generated an alert for the failed authentication attempt.

## 6. Security Significance

Repeated failed login attempts may indicate:

- Password guessing.
- Brute-force activity.
- Unauthorized access attempts.
- Misconfigured applications or users entering incorrect credentials.

A SOC analyst should review the source address, target account, logon type, failure reason, and frequency before classifying the activity as malicious.

## 7. MITRE ATT&CK Mapping

- **T1110 – Brute Force:** Relevant when multiple attempts indicate password-guessing or brute-force behavior.

A single failed login does not independently prove a brute-force attack.

## 8. Result

**Status: Successful**

The Windows endpoint generated Event ID 4625 after an unsuccessful login attempt. Wazuh detected the event and generated Rule 60122, Level 5.

## 9. Screenshots and Evidence

Screenshots are stored in:

`screenshots/Window_Fall_Login/`

| Screenshot | Evidence |
|---|---|
| `Wrong_login_attempt.png` | Simulated incorrect Windows login |
| `alert_logs.png` | Wazuh alert logs for the failed login |


