# Active Directory Security Monitoring & Threat Detection Lab

A hands-on cybersecurity lab focused on Active Directory security, Windows hardening, centralized monitoring, and threat detection using Wazuh. Developed in a virtualized environment to implement security controls, monitor Windows events, and simulate common enterprise threats.

## Technologies Used

- **Virtualization:** Oracle VirtualBox
- **Operating Systems:** Windows Server 2022, Windows 11 Enterprise, Ubuntu, Kali Linux
- **Identity & Administration:** Active Directory, Group Policy, Windows LAPS, PowerShell
- **Security Monitoring:** Wazuh 4.14.10
- **Security Testing:** Impacket
- **Framework:** MITRE ATT&CK

## Project Documentation

The following documents describe the infrastructure, security configurations, and monitoring environment:

| Document | Description |
|---|---|
| [Network Architecture](/active-directory-reports/architecture.md) | Lab infrastructure and network diagram |
| [Active Directory Structure](/active-directory-reports/ad-structure.md) | Domain organization, users, groups, and service accounts |
| [Security Baseline](/active-directory-reports/security-baseline.md) | Group Policies, Windows security controls, and LAPS |
| [Wazuh Deployment](/active-directory-reports/wazuh-deployment.md) | SIEM deployment and Windows endpoint integration |

## Detection Scenarios

Three detection scenarios were developed and validated using Wazuh:

| Scenario | MITRE ATT&CK | Report |
|---|---|---|
| Password Spraying Detection | T1110.003 | [View Report](/active-directory-reports/password-spraying.md) |
| Privileged Group Modification | T1098.007 | [View Report](/active-directory-reports/privileged-group-modification.md) |
| Kerberoasting Detection | T1558.003 | [View Report](/active-directory-reports/kerberoasting-detection.md) |

## Key Skills Demonstrated

- Active Directory Administration
- Windows Security Hardening
- Group Policy Management
- Identity and Access Management
- Windows Event Auditing
- SIEM Deployment and Integration
- Wazuh Custom Detection Rules
- Security Event Analysis and Correlation
- MITRE ATT&CK Mapping

## Acknowledgment

OpenAI ChatGPT was used as an assistance tool throughout the project to provide technical guidance, support troubleshooting, clarify concepts, and assist with the preparation of reports. All sources and technical references were reviewed and validated before being used.
