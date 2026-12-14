# Wazuh Agent Deployment Guide

## 1. Introduction

This document explains how Windows and Linux endpoints were connected to the central Wazuh Manager in the Enterprise SOC and SIEM Monitoring Lab.

Wazuh agents collect endpoint security information and forward events to the Wazuh Manager for analysis.

The laboratory uses VirtualBox virtual machines and a physical Ubuntu host running the Wazuh central components.

## 2. Laboratory Environment

| System | Operating system | Role | IP address |
|---|---|---|---|
| Physical host | Ubuntu 24.04.5 | Wazuh Manager, Indexer and Dashboard | `192.168.56.1` |
| Linux endpoint | Ubuntu 22.04 | Wazuh agent | `192.168.56.11` |
| Testing endpoint | Kali Linux | Security testing machine | `192.168.56.10` |
| Windows endpoint | Windows 10 | Wazuh agent | `192.168.56.12` (Host-only) |

The Windows VM also uses NAT with IP address `10.0.2.15` for internet connectivity.

**Note:** Kali was used as a testing machine and should not be described as a registered Wazuh agent unless its registration is verified.

## 3. VirtualBox Network Configuration

### 3.1 Network Architecture

The virtual machines use two VirtualBox network adapters:

- Adapter 1: NAT — provides internet connectivity.
- Adapter 2: Host-only Adapter — enables communication between the virtual machines and the physical Ubuntu host.

The host-only network uses the following configuration:

| Network component | IP address |
|---|---|
| Network | `192.168.56.0/24` |
| Wazuh Host | `192.168.56.1` |
| Ubuntu VM | `192.168.56.11` |
| Kali VM | `192.168.56.10` |
| Windows VM | `192.168.56.12` |

This isolated host-only network allows the laboratory endpoints to communicate with the Wazuh Manager without relying on their NAT interfaces.

### 3.2 Windows Network Configuration

The Windows 10 virtual machine was configured with two network adapters.

**Adapter 1 — NAT**

| Property | Value |
|---|---|
| IPv4 address | `10.0.2.15` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.0.2.2` |
| Purpose | Internet connectivity |

**Adapter 2 — Host-only**

| Property | Value |
|---|---|
| IPv4 address | `192.168.56.12` |
| Subnet mask | `255.255.255.0` |
| Default gateway | Not configured |
| Purpose | Communication with the Wazuh host and laboratory VMs |

The Windows network configuration was inspected using:

```cmd
ipconfig
```

The host-only adapter initially received an APIPA address (`169.254.172.194`). This was corrected by assigning the intended host-only IPv4 address manually.

### 3.3 Windows Host-only Connectivity Test

The Windows VM was tested against the physical Ubuntu Wazuh host.

Command executed on Windows CMD:

```cmd
ping 192.168.56.1
```

Observed result:

```text
Pinging 192.168.56.1 with 32 bytes of data:

Reply from 192.168.56.1: bytes=32 time<1ms TTL=127
Reply from 192.168.56.1: bytes=32 time<1ms TTL=127
Reply from 192.168.56.1: bytes=32 time<1ms TTL=127

Packets: Sent = 3, Received = 3, Lost = 0 (0% loss)
```

**Result:** Successful host-only network connectivity between Windows 10 and the physical Ubuntu Wazuh host.

## 4. Wazuh Agent Communication

Wazuh agents communicate with the Wazuh Manager using the following ports:

| Port | Purpose |
|---|---|
| TCP 1514 | Agent event communication |
| TCP 1515 | Agent enrollment and registration |

The Wazuh Manager host-only address is:

```text
192.168.56.1
```

The Linux and Windows endpoints use the host-only network to communicate with the central monitoring infrastructure.

## 5. Ubuntu Agent Deployment

### 5.1 Configure the Manager Address

The Ubuntu endpoint uses the Wazuh Manager address:

```text
192.168.56.1
```

The agent configuration file is:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

The Manager connection configuration used in the lab was:

```xml
<client>
  <server>
    <address>192.168.56.1</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

Do not replace the complete configuration file with this snippet. Update the existing client configuration while preserving the other agent settings.

### 5.2 Register the Ubuntu Agent

The agent was enrolled using:

```bash
sudo /var/ossec/bin/agent-auth -m 192.168.56.1 -p 1515 -A Ubuntu-VM
```

This command requests enrollment with the Wazuh Manager and assigns the agent the name `Ubuntu-VM`.

### 5.3 Restart the Agent

```bash
sudo systemctl restart wazuh-agent
```

Check the service:

```bash
sudo systemctl status wazuh-agent
```

### 5.4 Verify Agent Connectivity

On the Wazuh Manager:

```bash
sudo /var/ossec/bin/agent_control -lc
```

This displays the registered agents and their connection status.

The Ubuntu endpoint was previously observed as active when its virtual machine was running. Its current status depends on whether the VM is powered on.

## 6. Windows Agent Deployment

The Windows 10 virtual machine was configured as a monitored endpoint.

The Wazuh agent was registered with the Manager and appeared in the agent list as:

```text
Agent ID: 005
Agent Name: Windows-10
```

### 6.1 Verify the Windows Agent Service

Open PowerShell as Administrator:

```powershell
Get-Service WazuhSvc
```

This command checks the Windows Wazuh agent service.

### 6.2 Restart the Windows Agent

```powershell
Restart-Service WazuhSvc
```

### 6.3 Verify the Agent on the Manager

On the Ubuntu Wazuh host:

```bash
sudo /var/ossec/bin/agent_control -lc
```

The Windows agent was observed as:

```text
ID: 005
Name: Windows-10
Status: Active
```

The Windows endpoint was subsequently used for security monitoring exercises, including Defender events, account changes, scheduled task creation and Windows service installation.

## 7. Agent Connectivity Troubleshooting

### 7.1 Check Manager Listening Ports

On the Wazuh host:

```bash
sudo ss -lntp | grep -E ':1514|:1515'
```

### 7.2 Test Connectivity from Ubuntu

```bash
nc -zv 192.168.56.1 1514
nc -zv 192.168.56.1 1515
```

### 7.3 Check Ubuntu Agent Logs

```bash
sudo tail -50 /var/ossec/logs/ossec.log
```

These logs help identify connection errors, enrollment problems and communication issues.

### 7.4 Check Windows Network Configuration

On Windows CMD:

```cmd
ipconfig
route print -4
```

These commands help identify the NAT and host-only interfaces, assigned IP addresses and routing configuration.

## 8. Agent Deployment Verification

The Manager's agent list was used to verify endpoint registration.

Command:

```bash
sudo /var/ossec/bin/agent_control -lc
```

Previously observed agent states included:

| Endpoint | Observed status |
|---|---|
| Ubuntu physical host | Active / Local |
| Windows-10 | Active |
| Ubuntu VM | Active when powered on |

The Ubuntu VM may appear disconnected when powered off. This is expected and does not by itself indicate an agent configuration failure.

Windows host-only connectivity was separately verified through a successful ping to `192.168.56.1`.

## 9. Security Monitoring After Deployment

After endpoint deployment, the systems were used for controlled security monitoring exercises.

### Ubuntu endpoint

- Authentication and SSH monitoring
- File Integrity Monitoring
- Sudo activity monitoring
- Linux account changes
- Audit log collection
- Scheduled task and persistence testing

### Windows endpoint

- Windows Defender event monitoring
- Failed logon monitoring
- Local administrator group changes
- Scheduled task creation
- Windows service installation

## 10. Evidence and Screenshots

Recommended evidence structure:

```text
screenshots/
└── 02-agent-deployment/
    ├── wazuh-agent-list.png
    ├── ubuntu-agent-active.png
    ├── windows-agent-active.png
    ├── windows-ipconfig.png
    ├── windows-host-only-ping.png
    ├── virtualbox-network-settings.png
    └── agent-service-status.png
```

Only include screenshots that have actually been captured and verified.

## 11. Conclusion

The Wazuh Manager was configured to monitor Windows and Linux endpoints.

The Windows 10 agent was registered as agent ID 005 and was observed in an active state. Its NAT interface used `10.0.2.15`, while its host-only interface was configured with `192.168.56.12`.

Successful ping responses confirmed connectivity between Windows and the physical Ubuntu Wazuh host at `192.168.56.1`, with zero packet loss.

The Ubuntu virtual machine was also successfully connected and observed as active when running.

This endpoint deployment established the foundation for centralized security monitoring, event collection, alert generation and SOC investigation exercises.
