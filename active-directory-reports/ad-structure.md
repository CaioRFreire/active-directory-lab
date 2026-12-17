# Active Directory Structure & Administration

## 1. Objective

Document the Active Directory structure and identity organization implemented in the `ad.lab` domain. This includes Organizational Units (OUs), user accounts, privileged accounts, service accounts, security groups, and domain-joined computers.

The objective is to demonstrate the domain organization and the separation of identities and administrative roles within the laboratory environment.

## 2. Domain Overview

| Component | Configuration |
|---|---|
| Domain Name | ad.lab |
| Domain Controller | DC01 |
| Operating System | Windows Server 2022 |
| Domain Controller IP | 192.168.50.20 |
| DNS Server | 192.168.50.20 |
| Directory Service | Active Directory Domain Services |

## 3. Organizational Unit Structure

The domain uses Organizational Units to separate users, privileged identities, service accounts, security groups, and computers.

The main structure is organized as follows:

<p align="left">
  <img src="ad-structure-images/ad-lab.png" width="70%">
</p>

*Figure 1 — Active Directory Organizational Units*

## 4. User and Privileged Accounts

The domain contains standard user accounts for laboratory activities and a separate privileged account for administrative operations.

### 4.1 User Accounts

Five standard domain accounts were created under the `User Accounts` OU. These accounts are used for authentication, security testing, and detection scenarios.

<p align="left">
  <img src="ad-structure-images/user-accounts.png" width="70%">
</p>

*Figure 2 — User Accounts OU*

### 4.2 Privileged Accounts

A dedicated administrative account, adm.labadmin, was created under the `Privileged Accounts` OU.

This account is separated from standard user identities and is used for administrative activities within the laboratory.

<p align="left">
  <img src="ad-structure-images/privileged-accounts.png" width="70%">
</p>

*Figure 3 — Privileged Accounts OU*

## 5. Service Accounts

Three dedicated service accounts were created under the `Service Accounts` OU. Each account was associated with a Service Principal Name (SPN) and used in the Kerberoasting detection scenario.

| Account | Service Principal Name |
|---|---|
| svc_sql | MSSQLSvc/sql01.ad.lab:1433 |
| svc_web | HTTP/web01.ad.lab |
| svc_backup | CIFS/backup01.ad.lab |

The accounts were enabled and created without Domain Admin privileges. Their SPNs allowed Kerberos service ticket requests to be generated and monitored during the security testing scenario.

<p align="left">
  <img src="ad-structure-images/service-accounts.png" width="70%">
</p>

*Figure 4 — Service Accounts OU*

## 6. Security Groups

Three custom global security groups were created under the `Security Groups` OU to organize the laboratory's administrative and support identities.

| Group | Scope | Category | Member |
|---|---|---|---|
| GG-WS-Admins | Global | Security | user05 |
| GG-IT-Support | Global | Security | adm.labadmin |
| GG-LAPS-Readers | Global | Security | adm.labadmin |

The groups provide separate identity containers for workstation administration, IT support, and LAPS-related access management.

<p align="left">
  <img src="ad-structure-images/security-groups.png" width="70%">
</p>

*Figure 5 — Security Groups OU*

### 6.1 Group Membership

The membership of each custom security group was verified through Active Directory Users and Computers.

<p align="left">
  <img src="ad-structure-images/ws-admins.png" width="35%">
</p>

*Figure 6 — GG-WS-Admins*

<p align="left">
  <img src="ad-structure-images/it-support.png" width="35%">
</p>

*Figure 7 — GG-IT-Support*

<p align="left">
  <img src="ad-structure-images/laps-readers.png" width="35%">
</p>

*Figure 8 — GG-LAPS-Readers*

### 6.2 Domain Admins

The built-in `Domain Admins` group is maintained separately from the custom security groups. Its membership is restricted to the built-in `Administrator` account, keeping domain-level administrative privileges separate from standard user and support accounts.

<p align="left">
  <img src="ad-structure-images/domain-joined-computers.png" width="70%">
</p>

*Figure 9 — Domain Admins membership*

## 7. Domain-Joined Computers

The laboratory contains two computer accounts registered in Active Directory.

| Computer | Operating System | Organizational Unit | DNS Hostname |
|---|---|---|---|
| DC01 | Windows Server 2022 | Domain Controllers | DC01.ad.lab |
| WIN11-CLIENT | Windows 11 Enterprise | Workstations | WIN11-CLIENT.ad.lab |

Both computers are enabled and joined to the `ad.lab` domain.

<p align="left">
  <img src="ad-structure-images/domain-controllers.png" width="70%">
</p>

*Figure 10 — Domain Controller*

<p align="left">
  <img src="ad-structure-images/workstations.png" width="70%">
</p>

*Figure 11 — Workstations*
