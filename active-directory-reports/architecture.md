# Network Architecture & Lab Infrastructure

## 1. Overview

This document describes the network architecture and virtual infrastructure of the Active Directory Security Monitoring & Threat Detection Lab. The environment was built using Oracle VirtualBox and consists of four virtual machines connected through an isolated internal network. Each machine has a specific role within the lab, supporting Active Directory administration, security testing, and centralized event monitoring through Wazuh.

## 2. Virtual Infrastructure

The laboratory consists of the following virtual machines:

| Virtual Machine | Operating System | IP Address | Primary Function |
|---|---|---|---|
| Wazuh | Ubuntu Server | 192.168.50.10 | SIEM and Wazuh Manager |
| Kali Linux | Kali Linux | 192.168.50.40 | Security testing and attack simulation |
| DC01 | Windows Server 2022 | 192.168.50.20 | Active Directory Domain Controller and DNS |
| WIN11-CLIENT | Windows 11 Enterprise | 192.168.50.30 | Domain-joined workstation |

Wazuh and Kali Linux have additional NAT interfaces, providing a separate network path for external connectivity.

| Virtual Machine | Interface | Network | IP Address |
|---|---|---|---|
| Wazuh | enp0s8 | adlab | 192.168.50.10 |
| Wazuh | enp0s3 | NAT | 10.0.2.15 |
| Kali Linux | eth1 | adlab | 192.168.50.40 |
| Kali Linux | eth0 | NAT | 10.0.2.15 |

<p align="left">
  <img src="architecture-images/wazuh-machine.png" width="80%">
</p>

*Figure 1 — Wazuh machine installed on Oracle VirtualBox*

<p align="left">
  <img src="architecture-images/kali-machine.png" width="80%">
</p>

*Figure 2 — Kali Linux machine installed on Oracle VirtualBox*

<p align="left">
  <img src="architecture-images/windows-server-machine.png" width="80%">
</p>

*Figure 3 — Windows Server 2022 machine installed on Oracle VirtualBox*

<p align="left">
  <img src="architecture-images/windows11-machine.png" width="80%">
</p>

*Figure 4 — Windows 11 Enterprise installed on Oracle VirtualBox*

## 3. Network Configuration

The primary laboratory network is configured as a VirtualBox Internal Network named `adlab`.

| Parameter | Configuration |
|---|---|
| Network | adlab |
| Network Address | 192.168.50.0/24 |
| Subnet Mask | 255.255.255.0 |
| Active Directory Domain | ad.lab |
| DNS Server | 192.168.50.20 |

The Domain Controller provides Active Directory Domain Services and DNS for the domain environment. The Windows client uses DC01 as its DNS server for domain-related name resolution.

Wazuh and Kali Linux use their internal interfaces to communicate with the laboratory machines. Their additional NAT interfaces use the VirtualBox NAT gateway (`10.0.2.2`) as the default route.

DC01 and WIN11-CLIENT do not have a default gateway configured, as their communication takes place within the internal laboratory network.

## 4. System Communication

The main communication paths within the environment are:

- **WIN11-CLIENT <-> DC01:** Active Directory domain services and DNS communication.
- **Kali Linux -> DC01:** LDAP queries and Kerberos service ticket requests during security testing.
- **DC01 -> Wazuh Manager:** Windows Security events forwarded through the Wazuh Agent for centralized monitoring.

This architecture allows security activities to be simulated from Kali Linux while Windows security events are collected and analyzed centrally through Wazuh.

## 5. Architecture Diagram

<p align="left">
  <img src="architecture-images/adlab-network-diagram.png" width="70%">
</p>
