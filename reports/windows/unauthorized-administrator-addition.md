# Windows Unauthorized Administrator Group Addition Detection

## 1. Overview

This lab simulated a potentially unauthorized privilege escalation scenario on a Windows 10 endpoint by creating a test account and adding it to the local Administrators group.

**Objective:** Detect unauthorized changes to privileged group membership using Windows Security auditing and a custom Wazuh detection rule.

## 2. Environment

- Operating System: Windows 10
- SIEM: Wazuh 4.14.11
- Log Source: Windows Security Event Log
- Test Account: `soc_admin_test`
- Target Group: `Administrators`

## 3. Attack Simulation

A test account named `soc_admin_test` was created and added to the local Administrators group.

This activity simulated an unauthorized administrator addition scenario.

The test account was used for lab validation and cleanup was performed after the test.

## 4. Windows Security Event

| Field | Value |
|---|---|
| Event ID | 4732 |
| Event description | A member was added to a security-enabled local group |
| Target Group | Administrators |
| Test Account | `soc_admin_test` |

Event ID 4732 records the addition of a member to a security-enabled local group.

## 5. Custom Wazuh Detection Rule

A custom Wazuh rule was configured to identify administrator group membership changes.

| Field | Value |
|---|---|
| Rule ID | 100102 |
| Alert Level | 15 – Critical |
| Detection | Windows administrator group addition |
| Event ID | 4732 |

The rule generated a critical alert when the administrator group membership change was detected.

## 6. Security Significance

Unauthorized administrator additions can provide an account with elevated privileges.

A SOC analyst should investigate:

- Which account performed the group modification.
- Which user was added.
- Whether the change was authorized.
- The originating workstation and account context.
- Whether additional suspicious activity followed the privilege change.

## 7. MITRE ATT&CK Mapping

- **T1098 – Account Manipulation**

This technique covers adversary manipulation of accounts, including changes that can provide or maintain unauthorized access.

## 8. Result

**Status: Successful**

Windows generated Event ID 4732 after the test account was added to the local Administrators group. Wazuh detected the event through custom Rule 100102 and generated a Level 15 Critical alert.

The test account was used only for controlled lab validation.

## 9. Screenshots and Evidence

All screenshots are stored in:

`screenshots/Unauthorized Administrator Addition/`

| Screenshot | Evidence |
|---|---|
| `AddingUserCommand.png` | Command used to create/add the test account |
| `AddRule.png` | Custom Wazuh rule configuration |
| `myownrule_editRule.png` | Editing the custom detection rule |
| `Log_addingAdmin.png` | Windows administrator group modification event |
| `critical.png` | Critical Wazuh alert |


