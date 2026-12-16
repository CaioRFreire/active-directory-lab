# Wazuh Deployment & Security Monitoring

## 1. Objective

Document the deployment and integration of Wazuh within the Active Directory environment. The platform was configured to centralize security event collection from Windows endpoints, providing visibility into authentication activities, account management, and other security-related events.

## 2. Wazuh Deployment

Wazuh Manager was deployed on an Ubuntu virtual machine connected to the internal laboratory network.

| Component | Configuration |
|---|---|
| Platform | Wazuh |
| Version | 4.14.10 |
| Operating System | Ubuntu |
| Hostname | Wazuh |
| Internal IP Address | 192.168.50.10 |
| Network Interface | enp0s8 |

The Manager provides centralized event processing and security monitoring for the connected Windows endpoints.

<p align="left">
  <img src="wazuh-deployment-images/wazuh-version.png" width="100%">
</p>

*Figure 1 — Wazuh Manager deployment and version*

## 3. Agent Integration & Event Collection

Wazuh Agents were deployed on the Windows systems and integrated with the central Manager.

| Agent | Operating System | IP Address | Monitored System |
|---|---|---|---|
| DC01 | Windows Server 2022 | 192.168.50.20 | Domain Controller |
| WIN11-CLIENT | Windows 11 Pro | 192.168.50.30 | Workstation |

The agents communicate with the Wazuh Manager over the internal `adlab` network (`192.168.50.0/24`).

Windows Security events are collected through the Windows EventChannel.

<p align="left">
  <img src="wazuh-deployment-images/wazuh-endpoints.png" width="80%">
</p>

*Figure 2 — Wazuh agents integrated with the Manager*

### 3.1 Windows Event Collection

The collection configuration includes Windows Security events used to monitor authentication activity, account management, and Kerberos operations.

The collected events provide the telemetry used in the detection scenarios developed in this project.

<p align="left">
  <img src="wazuh-deployment-images/security-event-channel.png" width="80%">
</p>

*Figure 3 — Windows EventChannel collection configuration*


## 4. Monitoring Architecture

The following diagram represents the Wazuh monitoring architecture implemented in the laboratory.

<p align="left">
  <img src="wazuh-deployment-images/wazuh-diagram.png" width="60%">
</p>

*Figure 4 — Wazuh diagram*

## 5. Detection Scenarios

The integrated Wazuh environment was used to implement and validate three security detection scenarios:

| Scenario | Detection Objective |
|---|---|
| Password Spraying Detection | Identify repeated authentication failures across multiple domain accounts |
| Privileged Group Modification Detection | Detect additions and removals of members from privileged Active Directory groups |
| Kerberoasting Detection | Identify suspicious Kerberos service ticket requests for multiple service accounts |

Each scenario includes its own implementation details, custom detection rules, test results, and supporting evidence.

The scenarios report are available below:

- [Scenario 1 — Password Spraying Detection](/password-spraying.md)
- [Scenario 2 — Privileged Group Modification Detection](/privileged-group-modification.md)
- [Scenario 3 — Kerberoasting Detection](/kerberoasting-detection.md)
