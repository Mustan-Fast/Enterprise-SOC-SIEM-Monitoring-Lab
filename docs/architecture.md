# SOC Lab Architecture

## 1. Overview

This project uses an all-in-one Wazuh deployment to build a small Security Operations Center (SOC) monitoring environment.

The Wazuh server is installed on a physical Ubuntu machine. Ubuntu and Windows virtual machines are connected as monitored endpoints. Kali Linux is used as a security testing machine to generate controlled activity for detection and investigation.

The lab demonstrates endpoint monitoring, security event collection, threat detection, and basic incident investigation.

## 2. Lab Components

| Component | Operating System | Role |
|---|---|---|
| Wazuh Server | Ubuntu 24.04.5 LTS | Central security monitoring and management |
| Ubuntu Endpoint | Ubuntu 22.04 | Linux endpoint monitoring |
| Windows Endpoint | Windows 10 | Windows event and security monitoring |
| Testing Machine | Kali Linux 2026.1 | Controlled security testing |

## 3. Wazuh Server Components

The Wazuh server uses an all-in-one deployment with the following components:

- **Wazuh Manager:** Receives and analyzes security events from connected agents.
- **Wazuh Indexer:** Stores and indexes security alerts and event data.
- **Wazuh Dashboard:** Provides a graphical interface for monitoring and investigating security events.
- **Filebeat:** Forwards Wazuh alert data to the Wazuh Indexer.

## 4. Network Architecture

The lab uses Oracle VirtualBox with two network adapters for the virtual machines:

- **Adapter 1 – NAT:** Provides internet connectivity to virtual machines.
- **Adapter 2 – Host-only:** Allows communication between the physical Ubuntu host and virtual machines.

The host-only network uses the `192.168.56.0/24` subnet.

### IP Address Allocation

| Machine | Network Interface | IP Address |
|---|---|---|
| Physical Ubuntu / Wazuh Server | Host-only | 192.168.56.1 |
| Kali Linux VM | Host-only | 192.168.56.10 |
| Ubuntu VM | Host-only | 192.168.56.11 |
| Windows 10 VM | Host-only | 192.168.56.12 |

The virtual machines also use NAT networking for internet access.

## 5. Communication Flow

1. Ubuntu and Windows endpoints run the Wazuh agent.
2. Agents communicate with the Wazuh Manager over the host-only network.
3. Agent registration uses TCP port `1515`.
4. Security event communication uses TCP port `1514`.
5. The Wazuh Manager analyzes collected events and generates alerts.
6. Filebeat forwards alert data to the Wazuh Indexer.
7. The Wazuh Dashboard displays the collected security information for monitoring and investigation.

## 6. Security Testing Workflow

Kali Linux is used to generate controlled security activity against the lab endpoints.

Examples include:

- Invalid SSH login attempts against the Ubuntu endpoint.
- Authentication and privilege-related activity.
- Controlled testing of endpoint security monitoring.

Windows testing includes controlled activities such as scheduled task creation, service installation, and antivirus detection using the harmless EICAR test file.

These activities help validate whether Wazuh can collect and detect relevant security events.

## 7. Architecture Diagram

The logical architecture is:

```text
                 SECURITY TESTING
                   Kali Linux VM
                  192.168.56.10
                         |
                         | Controlled activity
                         v
              +----------------------+
              |   Monitored Endpoints|
              |                      |
              | Ubuntu VM            |
              | 192.168.56.11        |
              |                      |
              | Windows 10 VM        |
              | 192.168.56.12        |
              +----------+-----------+
                         |
                  Wazuh Agent
                  TCP 1514/1515
                         |
                         v
              +----------------------+
              | Physical Ubuntu Host |
              | 192.168.56.1         |
              |                      |
              |    Wazuh Manager     |
              |          |           |
              |     Filebeat         |
              |          |           |
              |    Wazuh Indexer     |
              |          |           |
              |    Wazuh Dashboard   |
              +----------------------+
```

*Note: Kali Linux is used as the testing machine. It is not represented as a currently active monitored Wazuh agent.*

## 8. Project Objective

The architecture provides a controlled environment for practicing SOC Analyst tasks, including:

- Endpoint monitoring.
- Centralized security event collection.
- Alert analysis and investigation.
- Custom detection rule development.
- MITRE ATT&CK mapping.
- Basic incident response and documentation.

## 9. Conclusion

This lab architecture provides a centralized monitoring environment using Wazuh and multiple virtual machines. It allows security events generated on Linux and Windows endpoints to be collected, analyzed, and investigated from a single dashboard.
