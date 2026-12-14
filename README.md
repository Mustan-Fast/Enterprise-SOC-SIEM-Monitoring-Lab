# Enterprise SOC & SIEM Monitoring Lab




\


A practical **Security Operations Center (SOC) and Security Information and Event Management (SIEM) home lab** built using Wazuh.

This project demonstrates the deployment and configuration of a centralized SIEM environment, integration of Linux and Windows endpoints, security event monitoring, custom detection rules, alert analysis, and practical security investigations.

The objective is to simulate common enterprise security monitoring scenarios and develop practical SOC Analyst skills.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Technology Stack](#technology-stack)
- [Lab Architecture](#lab-architecture)
- [Network Configuration](#network-configuration)
- [Project Structure](#project-structure)
- [Implementation](#implementation)
- [Security Detection Use Cases](#security-detection-use-cases)
- [Custom Wazuh Detection Rules](#custom-wazuh-detection-rules)
- [SOC Investigation Reports](#soc-investigation-reports)
- [Screenshots and Evidence](#screenshots-and-evidence)
- [MITRE ATT&CK Mapping](#mitre-attck-mapping)
- [Key Skills Demonstrated](#key-skills-demonstrated)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Project Overview

The Enterprise SOC & SIEM Monitoring Lab is a virtualized security monitoring environment designed to demonstrate how a SOC analyst can monitor endpoints, detect suspicious activities, investigate alerts, and document security incidents.

The lab uses **Wazuh** as the centralized SIEM and XDR platform. A physical Ubuntu machine hosts the Wazuh server components, while virtual machines provide Linux and Windows endpoints for monitoring and controlled security testing.

Security events are generated on monitored endpoints, collected by Wazuh agents, analyzed by the Wazuh manager, and displayed through the Wazuh dashboard.

The project includes practical exercises involving:

- File Integrity Monitoring (FIM).
- Failed SSH authentication.
- Windows failed login attempts.
- Windows Defender malware detection simulation.
- Unauthorized administrator group membership changes.
- Scheduled task creation.
- Windows service installation.
- Linux sudo and privilege-related activity.
- Suspicious process execution.
- Cron job persistence simulation.

**Project Type:** Hands-on SOC / SIEM Home Lab
**SIEM Platform:** Wazuh 4.14.11
**Environment:** Ubuntu, Windows 10, Kali Linux, Oracle VirtualBox

---

## Objectives

The main objectives of this project are:

1. Deploy and configure a centralized Wazuh SIEM environment.
2. Integrate Linux and Windows endpoints with the Wazuh manager.
3. Collect and monitor endpoint security events.
4. Configure and test File Integrity Monitoring.
5. Detect suspicious authentication and account activities.
6. Monitor Windows Defender security events.
7. Develop and validate custom Wazuh detection rules.
8. Investigate security alerts using endpoint and SIEM logs.
9. Map relevant detection scenarios to MITRE ATT&CK.
10. Document findings using SOC investigation reports and screenshots.

---

## Technology Stack

| Technology        | Purpose                                     |
| ----------------- | ------------------------------------------- |
| Wazuh 4.14.11     | SIEM and endpoint security monitoring       |
| Wazuh Manager     | Event analysis and rule evaluation          |
| Wazuh Indexer     | Security event indexing and storage         |
| Wazuh Dashboard   | Alert visualization and investigation       |
| Filebeat          | Event forwarding to the indexer             |
| Ubuntu 24.04      | Physical host and Wazuh server              |
| Ubuntu 22.04      | Linux monitored endpoint                    |
| Windows 10        | Windows monitored endpoint                  |
| Kali Linux        | Controlled security testing                 |
| Oracle VirtualBox | Virtual machine management                  |
| PowerShell        | Windows security testing and administration |
| Bash              | Linux administration and testing            |
| Auditd            | Linux audit event collection                |
| Syscheck          | File Integrity Monitoring                   |
| MITRE ATT&CK      | Adversary technique classification          |

---

## Lab Architecture

The lab uses a centralized monitoring architecture.

- The physical Ubuntu machine hosts Wazuh.
- Ubuntu and Windows virtual machines run Wazuh agents.
- Kali Linux is used to perform controlled testing against the lab endpoints.
- VirtualBox provides NAT and host-only networking.
- Wazuh collects endpoint events and displays security alerts in its dashboard.

### Network Architecture

| System          | Role             | Host-only IP    |
| --------------- | ---------------- | --------------- |
| Physical Ubuntu | Wazuh Server     | `192.168.56.1`  |
| Kali Linux VM   | Security Testing | `192.168.56.10` |
| Ubuntu VM       | Linux Endpoint   | `192.168.56.11` |
| Windows 10 VM   | Windows Endpoint | `192.168.56.12` |

**VirtualBox networking:**

- Adapter 1: NAT
- Adapter 2: Host-only Adapter
- Host-only Network: `192.168.56.0/24`

### Architecture Diagram

```text
                 SOC ANALYST
                      |
                      |
               WAZUH DASHBOARD
                Ubuntu Host
                192.168.56.1
                      |
                WAZUH MANAGER
                      |
              WAZUH INDEXER
                      |
          -------------------------
          |                       |
     WAZUH AGENT             WAZUH AGENT
          |                       |
     UBUNTU VM                WINDOWS 10 VM
   192.168.56.11             192.168.56.12
          |
          |
     SECURITY TESTING
          |
       KALI LINUX
     192.168.56.10
```

*Note: Kali Linux is used as a testing machine and is not represented as a monitored Wazuh endpoint in this architecture.*

---

## Network Configuration

The lab uses a VirtualBox host-only network to allow communication between the physical host and virtual machines.

| Component             | Configuration     |
| --------------------- | ----------------- |
| Network               | Host-only         |
| Subnet                | `192.168.56.0/24` |
| Wazuh Agent Port      | TCP 1514          |
| Agent Enrollment Port | TCP 1515          |
| Internet Connectivity | VirtualBox NAT    |

The Wazuh manager receives endpoint events through the agent communication service.

---

## Project Structure

```text
Enterprise-SOC-SIEM-Monitoring-Lab/
│
├── README.md
├── .gitignore
│
├── configs/
│   ├── wazuh/
│   ├── linux/
│   └── windows/
│
├── docs/
│   ├── architecture.md
│   ├── installation-guide.md
│   ├── agent-deployment.md
│   ├── detection-use-cases.md
│   └── incident-investigation.md
│
├── reports/
│   ├── linux/
│   ├── windows/
│   └── monitoring/
│
└── screenshots/
    ├── 01-Installation/
    ├── 01-wazuh-overview/
    ├── 02-agent-deployment/
    ├── File Integrity Monitoring/
    ├── invalid SSH login attempt/
    ├── Scheduled Task Created/
    ├── SudoRoot/
    ├── Unauthorized Administrator Addition/
    ├── Unauthorized sudo attempt/
    ├── Window_Fall_Login/
    ├── Windows Defender Malware Detection and Quarantine Simulation (EICAR Test File)/
    └── Windows Service Installation Detection/
```

---

## Implementation

### Phase 1: Wazuh Installation

Deployed the Wazuh server components on the physical Ubuntu machine.

Components configured:

- Wazuh Manager.
- Wazuh Indexer.
- Wazuh Dashboard.
- Filebeat.

Verified the services and dashboard availability.

Documentation: [`docs/installation-guide.md`](docs/installation-guide.md)

### Phase 2: Agent Deployment

Configured Linux and Windows endpoints to communicate with the Wazuh manager.

Activities included:

- Installing Wazuh agents.
- Configuring manager addresses.
- Configuring endpoint networking.
- Enrolling agents.
- Verifying endpoint connectivity.
- Checking agent status in the dashboard.

Documentation: [`docs/agent-deployment.md`](docs/agent-deployment.md)

### Phase 3: Security Monitoring and Detection

Performed controlled security exercises on Linux and Windows endpoints.

Activities included:

- File modification and deletion monitoring.
- Authentication failure monitoring.
- Windows Defender detection testing.
- Privileged group membership monitoring.
- Scheduled task monitoring.
- Windows service installation monitoring.
- Linux process and cron activity monitoring.

Documentation: [`docs/detection-use-cases.md`](docs/detection-use-cases.md)

### Phase 4: Alert Investigation

Reviewed generated alerts using the Wazuh dashboard and endpoint logs.

Investigation activities included:

- Reviewing alert descriptions and rule IDs.
- Identifying affected endpoints.
- Checking event timestamps.
- Reviewing security event details.
- Identifying relevant MITRE ATT&CK techniques.
- Recording findings and evidence.
- Distinguishing confirmed detections from unverified activities.

Documentation: [`docs/incident-investigation.md`](docs/incident-investigation.md)

---

## Security Detection Use Cases

The following use cases were implemented and investigated during the lab.

### Linux Security Monitoring

| Use Case                                                                          | Activity                                                | Wazuh Detection / Evidence   |
| --------------------------------------------------------------------------------- | ------------------------------------------------------- | ---------------------------- |
| File Integrity Monitoring                                                         | File creation, modification and deletion                | Rules 554, 550 and 553       |
| Invalid SSH Login                                                                 | Repeated invalid SSH authentication attempts            | Rule 5710                    |
| Sudoers Configuration Tampering                                                   | Modification and deletion of sudoers test configuration | Rules 550 and 553            |
| Successful SSH Authentication                                                     | Successful SSH session activity                         | Endpoint authentication logs |
| Sudo Activitygit init git add . git commit -m "Initial commit" git branch -M main | Privilege-related command and PAM session activity      | Rules 5402, 5501 and 5502    |
| Suspicious Process Execution                                                      | Controlled script execution with auditd                 | Auditd event evidence        |
| Cron Job Persistence                                                              | Creation and execution of a test cron job               | Cron execution evidence      |

### Windows Security Monitoring

| Use Case                       | Windows Event ID | Wazuh Rule | Alert Level |
| ------------------------------ | ---------------: | ---------: | ----------: |
| Failed Login Attempt           |             4625 |      60122 |           5 |
| EICAR Malware Detection        |             1116 |      62123 |          12 |
| EICAR Remediation / Quarantine |             1117 |      62124 |           3 |
| Administrator Group Addition   |             4732 |     100102 |          15 |
| Scheduled Task Creation        |             4698 |      60228 |           4 |
| Windows Service Installation   |             7045 |      61138 |           5 |

**Important:** Alert levels and rule IDs represent the detections observed during this lab. They are not a universal severity classification for every environment.

Some Linux exercises generated endpoint audit or activity evidence without a dedicated Wazuh alert being validated. These are documented as such rather than presented as confirmed SIEM detections.

---

## Custom Wazuh Detection Rules

Custom rules were explored to improve detection of specific security events.

| Rule ID | Purpose                                                | Validation    |
| ------- | ------------------------------------------------------ | ------------- |
| 100102  | Detect Windows administrator group membership addition | Validated     |
| 100103  | Proposed scheduled task detection                      | Not validated |
| 100104  | Proposed Windows service installation detection        | Not validated |

The custom administrator group rule detected Windows Event ID 4732 and generated a Level 15 alert.

The other proposed rules are documented as experiments and should not be considered production-ready detections.

Custom rule files and configuration examples are maintained in the `configs/` directory.

---

## SOC Investigation Reports

Individual investigation reports are organized by operating system.

### Linux Reports

| Report                               | Description                                          |
| ------------------------------------ | ---------------------------------------------------- |
| `invalid-ssh-login.md`               | Investigation of invalid SSH authentication attempts |
| `file-integrity-monitoring.md`       | File creation, modification and deletion monitoring  |
| `sudoers-configuration-tampering.md` | Investigation of sudoers configuration changes       |
| `unauthorized-sudo-attempt.md`       | Investigation of sudo-related activity               |
| `suspicious-process-execution.md`    | Controlled suspicious script execution               |
| `cron-job-persistence.md`            | Scheduled cron activity simulation                   |
| `successful-ssh-authentication.md`   | Successful SSH authentication investigation          |

Location: [`reports/linux/`](reports/linux/)

### Windows Reports

| Report                                   | Description                                                 |
| ---------------------------------------- | ----------------------------------------------------------- |
| `eicar-malware-detection.md`             | Windows Defender EICAR detection and remediation monitoring |
| `failed-windows-login.md`                | Windows failed authentication investigation                 |
| `unauthorized-administrator-addition.md` | Windows administrator group membership monitoring           |
| `scheduled-task-creation.md`             | Scheduled task creation detection                           |
| `windows-service-installation.md`        | Windows service installation detection                      |

Location: [`reports/windows/`](reports/windows/)

---

## Screenshots and Evidence

Screenshots are included to demonstrate practical implementation and alert generation.

Evidence includes:

- Wazuh installation and dashboard.
- Agent deployment and connectivity.
- Linux File Integrity Monitoring.
- Linux authentication and sudo activity.
- Windows failed login attempts.
- Windows Defender EICAR detection.
- Windows administrator group addition.
- Scheduled task creation.
- Windows service installation.
- Wazuh alerts and custom rule configuration.

All evidence is organized under:

[`screenshots/`](screenshots/)

Each investigation report references its relevant screenshots.

---

## MITRE ATT&CK Mapping

The following techniques are relevant to the simulated activities.

| Technique ID | Technique                                        | Related Lab Activity                                   |
| ------------ | ------------------------------------------------ | ------------------------------------------------------ |
| T1110        | Brute Force                                      | Invalid SSH login and repeated authentication attempts |
| T1098        | Account Manipulation                             | Windows administrator group membership change          |
| T1053        | Scheduled Task/Job                               | Windows scheduled task creation                        |
| T1543.003    | Create or Modify System Process: Windows Service | Windows service installation                           |

These mappings provide investigation context. A detection of an activity does not by itself prove malicious intent or a successful attack.

---

## Key Skills Demonstrated

### SIEM and Security Monitoring

- Wazuh installation and configuration.
- Centralized endpoint monitoring.
- Security event collection and analysis.
- Alert investigation and prioritization.

### Linux Security

- Linux authentication log monitoring.
- SSH security investigation.
- File Integrity Monitoring.
- Sudo and privilege-related event analysis.
- Auditd event collection.
- Cron activity monitoring.

### Windows Security

- Windows Security Event Log analysis.
- Microsoft Defender event monitoring.
- Failed logon investigation.
- Administrator group membership monitoring.
- Scheduled task monitoring.
- Windows service installation monitoring.

### Detection Engineering

- Custom Wazuh rule development.
- Rule ID and severity analysis.
- Event-to-alert correlation.
- MITRE ATT&CK mapping.

### SOC Documentation

- Security investigation reports.
- Evidence collection.
- Screenshot documentation.
- Detection validation.
- Technical documentation.

---

## Security Considerations

This project was developed in a controlled home lab environment.

- Security testing was performed against lab virtual machines.
- EICAR is a harmless antivirus test file, not actual malware.
- Test accounts and services were created for controlled validation.
- No real organizational systems were targeted.
- Credentials, API keys, private certificates and sensitive logs should never be committed to GitHub.
- IP addresses and configuration examples should be reviewed before adapting this lab to another network.
- Custom Wazuh rules should be tested before production deployment.

---

## Future Improvements

Planned improvements include:

- Add additional custom Wazuh detection rules.
- Improve Linux auditd-based detections.
- Develop correlation rules for multiple failed authentication attempts.
- Add more Windows PowerShell and process monitoring use cases.
- Create incident response playbooks.
- Integrate threat intelligence feeds.
- Add automated alert investigation workflows.
- Improve endpoint coverage and monitoring reliability.
- Build a final SOC executive summary.

---

## Author

**Mustan Sir Hussain**

Cybersecurity | SOC Monitoring | SIEM | Full Stack Development

- LinkedIn: [Mustan Sir Hussain](https://linkedin.com/in/mustan-sir-hussain-232b03237)
- GitHub: [Mustan-Fast](https://github.com/Mustan-Fast)

---

## Disclaimer

This repository is intended for educational and cybersecurity portfolio purposes only.

All security exercises were performed in an isolated, controlled lab environment. The project demonstrates defensive security monitoring, detection engineering and investigation techniques. It does not authorize testing against systems without explicit permission.

