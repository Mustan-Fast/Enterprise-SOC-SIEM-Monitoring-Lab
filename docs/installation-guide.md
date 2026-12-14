# Wazuh Host Installation Guide

## 1. Introduction

This document describes the installation and initial configuration of the Wazuh SIEM platform on the physical Ubuntu host.

The deployment uses Wazuh's all-in-one architecture, with the central components installed on one machine:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat

The host acts as the central security monitoring server for the virtual machines used in this SOC laboratory.

## 2. Host Environment

| Component | Specification |
|---|---|
| Host machine | Dell Latitude E6440 |
| Operating system | Ubuntu 24.04.5 LTS |
| Processor | Intel Core i7, 4th Generation |
| CPU cores | 4 |
| RAM | 8 GB |
| Storage | 256 GB SSD |
| Wazuh version | 4.14.11 |
| Filebeat version | 7.10.2 |

## 3. Wazuh Architecture

The all-in-one installation places the central Wazuh components on the physical Ubuntu host.

| Component | Responsibility |
|---|---|
| Wazuh Manager | Receives and analyses endpoint security events |
| Wazuh Indexer | Stores and indexes security alert data |
| Wazuh Dashboard | Provides the web-based monitoring interface |
| Filebeat | Forwards Wazuh alert data to the Indexer |

## 4. System Preparation

Before installing Wazuh, update the Ubuntu package information and installed packages.

```bash
sudo apt update
sudo apt upgrade -y
```

Install the required utilities:

```bash
sudo apt install curl gnupg apt-transport-https -y
```

Verify the operating system:

```bash
lsb_release -a
```

Check available system resources:

```bash
free -h
df -h
nproc
```

## 5. Wazuh Installation

Wazuh provides an installation assistant for deploying the central components on a single host.

The following is the documented Wazuh 4.14 all-in-one installation procedure:

Download the installation assistant:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

Run the all-in-one installation:

```bash
sudo bash ./wazuh-install.sh -a
```

The installation assistant deploys the Wazuh central components and configures their initial communication.

**Note:** These are the official reproducible installation commands. Confirm them against the original installation history before presenting them as the exact commands used during the initial deployment.

## 6. Verify Installed Components

After installation, verify the central services.

### Wazuh Manager

```bash
sudo systemctl status wazuh-manager
```

### Wazuh Indexer

```bash
sudo systemctl status wazuh-indexer
```

### Wazuh Dashboard

```bash
sudo systemctl status wazuh-dashboard
```

### Filebeat

```bash
sudo systemctl status filebeat
```

All four services were subsequently verified as active in this laboratory.

## 7. Indexer Verification

The Wazuh Indexer stores and makes security alert data searchable.

The laboratory indexer configuration was verified with:

- Cluster name: `wazuh-cluster`
- Node name: `node-1`
- OpenSearch version: `7.10.2`
- Cluster health: `GREEN`

The cluster health was checked through the Indexer API.

Example verification command:

```bash
curl -k -u admin https://127.0.0.1:9200/_cluster/health?pretty
```

Enter the appropriate Indexer password when prompted.

A GREEN health status indicates that the cluster's primary and replica shards are allocated successfully.

## 8. Filebeat Configuration and Troubleshooting

Filebeat forwards Wazuh alert data to the Indexer.

The configured output endpoint on this laboratory host was:

```text
https://127.0.0.1:9200
```

During configuration, an authentication issue was encountered. Filebeat initially received an HTTP `401 Unauthorized` response.

The issue was investigated by checking the credentials stored in the Filebeat keystore and correcting the Indexer authentication configuration.

The output connection was subsequently verified successfully.

Verification command:

```bash
sudo filebeat test output
```

Expected successful connection:

```text
talk to server... OK
```

## 9. Dashboard Access

After verifying the central services, the Wazuh Dashboard was accessed through a web browser.

The dashboard address follows this format:

```text
https://<WAZUH_HOST_IP>
```

The administrator account created during installation was used to log in.

The dashboard login was successfully tested.

The dashboard provides access to:

- Security events
- Threat hunting
- Agent management
- File Integrity Monitoring
- Vulnerability Detection
- MITRE ATT&CK
- Security monitoring and investigation

## 10. Installation Verification Summary

| Component | Verification result |
|---|---|
| Wazuh Manager | Active |
| Wazuh Indexer | Active |
| Wazuh Dashboard | Active |
| Filebeat | Active |
| Indexer cluster | GREEN |
| Filebeat output connection | Successful |
| Dashboard login | Successful |

## 11. Troubleshooting

### Filebeat authentication failure

**Problem:** Filebeat returned `401 Unauthorized` while connecting to the Indexer.

**Investigation:** The Indexer authentication credentials were checked against the Filebeat keystore configuration.

**Resolution:** The stored credentials were corrected and Filebeat was restarted. The connection test subsequently succeeded.

### Wazuh Dashboard not ready

**Problem:** The dashboard initially reported that the server was not ready.

**Investigation:** The Indexer service and dashboard authentication configuration were checked.

**Resolution:** The Indexer and dashboard authentication configuration was corrected, and dashboard access was restored.

## 12. Evidence and Screenshots

The following screenshots should be stored in the project repository:

```text
screenshots/
└── 01-installation/
    ├── ubuntu-host-information.png
    ├── wazuh-services-status.png
    ├── indexer-cluster-health.png
    ├── filebeat-output-test.png
    └── wazuh-dashboard-login.png
```

Only include screenshots that have actually been captured and verified.

## 13. Conclusion

The Wazuh central monitoring platform was successfully deployed on the physical Ubuntu host.

The Wazuh Manager, Indexer, Dashboard and Filebeat components were verified. The Indexer cluster reported GREEN health, Filebeat successfully connected to the Indexer, and the Dashboard login was confirmed.

This deployment established the central SIEM infrastructure for the laboratory's subsequent Windows and Linux endpoint monitoring exercises.

## References

- [Wazuh 4.14 Quickstart](https://documentation.wazuh.com/4.14/quickstart.html)
- [Wazuh Installation Guide](https://documentation.wazuh.com/4.14/installation-guide/index.html)
- [Wazuh Documentation](https://documentation.wazuh.com/)

