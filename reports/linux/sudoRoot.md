# Linux Sudoers Configuration Tampering Report

## 1. Overview

**Project:** Enterprise SOC & SIEM Monitoring Lab  
**SIEM Platform:** Wazuh 4.14.11  
**Endpoint:** Ubuntu Linux VM  
**Detection Category:** Privilege Escalation / Configuration Tampering  
**Evidence Date:** December 6, 2026  
**Status:** File modification detection confirmed

## 2. Objective

The objective was to test whether Wazuh could detect unauthorized changes to Linux sudoers configuration files.

Sudoers files control which users can execute commands with elevated privileges. Unauthorized modifications can allow an attacker to gain administrative access.

## 3. Lab Environment

| Component | Details |
|---|---|
| Wazuh Manager | 192.168.56.1 |
| Ubuntu Agent | 192.168.56.11 |
| Test User | soc_test_user |
| Monitored File | /etc/sudoers.d/soc_test_rule |
| Monitoring Component | Wazuh Syscheck |

## 4. Test Description

A dedicated sudoers configuration file was created for the controlled lab test.

The test configuration was:

    soc_test_user ALL=(ALL) NOPASSWD: /usr/bin/id

A controlled modification was then made to the file:

    echo "# SOC FIM monitoring test" >> /etc/sudoers.d/soc_test_rule

This changed the file's contents and integrity attributes.

## 5. Detection Results

Wazuh generated the following historical alerts:

| Rule ID | Severity | Description |
|---|---:|---|
| 550 | Level 7 | Integrity checksum changed |
| 553 | Level 7 | File deleted |

### Rule 550 – Integrity Checksum Changed

Wazuh detected a change to:

    /etc/sudoers.d/soc_test_rule

The historical event showed changes in file attributes, including size, modification time, MD5, SHA1 and SHA256 checksums.

The alert confirmed that Wazuh was monitoring the sudoers configuration file.

### Rule 553 – File Deleted

Wazuh also recorded a file deletion event associated with the temporary-file test.

## 6. Security Impact

Unauthorized sudoers modifications can potentially:

- Grant users additional administrative privileges.
- Allow commands to execute without password authentication.
- Enable privilege escalation.
- Weaken Linux access controls.
- Provide attackers with persistent elevated access.

## 7. MITRE ATT&CK Relevance

**T1548.003 – Sudo and Sudo Caching**

Relevant when an attacker abuses sudo permissions to elevate privileges.

This is a potential investigative mapping. The FIM alert itself confirms a configuration change, not successful attacker privilege escalation.

## 8. Evidence

Historical Wazuh Dashboard records confirmed:

- Rule 550 – Integrity checksum changed.
- Rule 553 – File deleted.
- Monitored file: `/etc/sudoers.d/soc_test_rule`.

**Suggested screenshot location:**

    screenshots/SudoRoot/01-sudoers-file-modification.png

Capture the Wazuh alert details showing the agent, file path, rule ID, severity, and timestamp.

## 9. Conclusion

The test demonstrated that Wazuh can monitor sudoers configuration changes and detect modifications to files controlling Linux administrative privileges.

The modification detection was successful. Successful execution of the test user's elevated command should be documented separately only after its output has been verified.

**Result:** Sudoers configuration tampering detection successfully demonstrated.
