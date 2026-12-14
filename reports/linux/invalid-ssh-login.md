# Incident Report: Repeated Failed SSH Login Attempts

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident Name | Repeated Failed SSH Login Attempts |
| Category | SSH Authentication Attack Simulation |
| Severity | Level 5 (Primary Wazuh Detection) |
| Source Machine | Kali Linux |
| Source IP | `192.168.56.10` |
| Target Machine | Ubuntu Linux |
| Target IP | `192.168.56.11` |
| Attempted Username | `wronguser` |
| Date Observed | December 7, 2026 |
| Primary Wazuh Rule ID | `5710` |
| Additional Wazuh Rule ID | `2502` |
| Result | Authentication attempts rejected |

## 2. Objective

The objective of this lab exercise was to simulate repeated SSH login attempts against an Ubuntu endpoint using a nonexistent username.

The purpose was to:

- Generate failed SSH authentication events.
- Identify the source IP address and attempted username.
- Investigate authentication logs on Ubuntu.
- Verify that Wazuh detects the suspicious authentication activity.
- Practice investigating security alerts from a SOC Analyst perspective.

## 3. Lab Environment

The test was performed in an isolated VirtualBox host-only network.

| Component | Details |
|---|---|
| SIEM Platform | Wazuh |
| Attack Simulation Machine | Kali Linux |
| Monitored Endpoint | Ubuntu Linux |
| Kali IP Address | `192.168.56.10` |
| Ubuntu IP Address | `192.168.56.11` |
| Network | VirtualBox Host-Only Network |
| Log Source | `/var/log/auth.log` |

## 4. Attack Simulation

### 4.1 SSH Login Attempts from Kali

From the Kali Linux machine, repeated SSH connection attempts were made using a nonexistent username:

```bash
ssh wronguser@192.168.56.11
```

The SSH server requested authentication but rejected the attempts.

The terminal displayed:

```text
Permission denied, please try again.
Permission denied, please try again.
wronguser@192.168.56.11: Permission denied (publickey,password).
```

These results indicate that authentication was unsuccessful.

### 4.2 Ubuntu Authentication Log Investigation

After generating the failed login attempts, the Ubuntu authentication log was inspected:

```bash
sudo grep -i "Failed password" /var/log/auth.log | tail -10
```

The output contained entries similar to:

```text
Dec  7 12:46:03 Ubuntu sshd[11604]: Failed password for invalid user wronguser from 192.168.56.10
Dec  7 12:46:07 Ubuntu sshd[11604]: Failed password for invalid user wronguser from 192.168.56.10
Dec  7 12:46:12 Ubuntu sshd[11604]: Failed password for invalid user wronguser from 192.168.56.10
Dec  7 12:46:18 Ubuntu sshd[11604]: Failed password for invalid user wronguser from 192.168.56.10
```

The authentication logs confirmed:

- The attempted username was `wronguser`.
- The username was identified as an invalid user.
- The source IP was `192.168.56.10`.
- The target SSH service was running on Ubuntu.
- Multiple authentication attempts were unsuccessful.

## 5. Wazuh Detection and Alert Analysis

Wazuh successfully identified the invalid-user SSH authentication activity on the Ubuntu endpoint.

### 5.1 Primary Detection — Rule 5710

| Field | Value |
|---|---|
| Agent Name | `Ubuntu-VM` |
| Rule ID | `5710` |
| Rule Description | Attempt to login using a non-existent user |
| Severity Level | 5 |
| Source IP | `192.168.56.10` |
| Attempted Username | `wronguser` |
| Event Type | SSH Authentication Failure |

The Wazuh Threat Hunting dashboard displayed the following event:

```text
Agent: Ubuntu-VM
Rule Description: sshd: Attempt to login using a non-existent user
Rule Level: 5
Rule ID: 5710
```

This confirms that Wazuh received and detected the invalid-user SSH authentication event from the Ubuntu agent.

### 5.2 Additional Detection — Rule 2502

The Wazuh dashboard also displayed another authentication-related alert in the selected investigation time window.

| Field | Value |
|---|---|
| Agent Name | `Ubuntu-VM` |
| Rule ID | `2502` |
| Rule Description | User missed the password more than one time |
| Severity Level | 10 |
| Event Category | Authentication Failure |

This alert indicates repeated password failures.

**Correlation note:** Rule 2502 appeared in the same selected time window as the invalid-user SSH detection. The available overview screenshot does not establish that both alerts originated from the exact same SSH connection attempts. Individual event details should be examined before treating them as one incident.

## 6. Investigation Findings

The investigation established the following:

1. SSH connection attempts originated from the Kali Linux machine.
2. The source IP address was `192.168.56.10`.
3. The target was the Ubuntu endpoint at `192.168.56.11`.
4. The attempted username, `wronguser`, did not exist on the target system.
5. Ubuntu recorded repeated failed authentication events in `/var/log/auth.log`.
6. Wazuh generated Rule 5710, Level 5, for the invalid-user login activity.
7. Wazuh also displayed Rule 2502, Level 10, for repeated password failures in the selected time window.
8. The SSH authentication attempts shown in the terminal were rejected.

No successful login or system compromise is demonstrated by the collected evidence.

## 7. MITRE ATT&CK Mapping

| Field | Details |
|---|---|
| Tactic | Credential Access |
| Technique | T1110 – Brute Force |
| Activity | Repeated SSH authentication attempts |

This mapping describes the simulated authentication activity. It does not establish that an attacker obtained valid credentials.

## 8. SOC Analyst Response and Recommendations

A SOC Analyst investigating similar activity should:

1. Identify the source IP address and affected endpoint.
2. Review authentication logs for repeated failures.
3. Check whether the attempted username exists on the target system.
4. Examine related successful and failed authentication events.
5. Investigate whether the source IP is authorized.
6. If the activity is unauthorized, follow the organization's incident-response process and consider restricting the source.
7. Continue monitoring the endpoint for additional suspicious authentication activity.

## 9. Evidence and Screenshots

The following screenshots provide evidence for this investigation.

**Evidence directory:**

```text
screenshots/invalid SSH login attempt/
```

| Screenshot | Description |
|---|---|
| `kali-ssh-failed-login.png` | Repeated SSH login attempts from Kali Linux |
| `ubuntu-auth-log-failed-login.png` | Failed authentication entries in Ubuntu `/var/log/auth.log` |
| `wazuh-invalid-ssh-detection.png` | Wazuh Threat Hunting dashboard showing Rule 5710 and related authentication alerts |

## 10. Conclusion

This exercise demonstrated the detection and investigation of repeated SSH login attempts against a nonexistent user account.

The Kali machine generated the authentication attempts, Ubuntu recorded the failures in its authentication log, and Wazuh detected the invalid-user activity through Rule 5710.

The additional Rule 2502 alert provided further authentication-related context for investigation.

This exercise provided practical experience with SSH security monitoring, Linux authentication logs, SIEM alert analysis, source IP identification, and basic incident investigation workflows.

**Lab Status:** Completed — primary Wazuh detection confirmed.
