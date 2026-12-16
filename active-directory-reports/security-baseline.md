# Security Baseline & Group Policy Management

## 1. Objective

Document the security controls implemented in the Active Directory environment through Group Policy Objects (GPOs), Windows Defender, Windows Firewall, security auditing, local administrator management, and Windows LAPS.

The objective is to demonstrate how security policies were configured and applied across domain controllers and workstations, providing a baseline for endpoint protection, identity management, and centralized security monitoring.

## 2. Group Policy Configuration

The domain uses dedicated GPOs to manage workstation security, Domain Controller auditing, and domain account policies.

| Group Policy Object | Linked Location | Purpose |
|---|---|---|
| Default Domain Policy | ad.lab | Password, account lockout, and Kerberos policies |
| Default Domain Controllers Policy | Domain Controllers | Domain Controller security settings |
| GPO-DomainController-Audit | Domain Controllers | Authentication, Kerberos, and account auditing |
| GPO-Workstations-Baseline | Workstations | Endpoint security, auditing, local administration, and LAPS |
| GPO-Domain-Account-Policy | Not linked | Separate account policy configuration |

The `GPO-Domain-Account-Policy` exists in the domain but has no configured links and is not included among the effective policies.

The Group Policy configuration was validated using Group Policy Results on both DC01 and WIN11-CLIENT.

<p align="left">
  <img src="security-baseline-images/group-policy-configuration.png" width="70%">
</p>

*Figure 1 — Group Policy Configuration*

## 3. Workstation Security Baseline

The `GPO-Workstations-Baseline` applies security configurations to computers within the `Workstations` OU.

### 3.1 Windows Firewall

Windows Firewall is enabled across all three network profiles.

| Configuration | Domain | Private | Public |
|---|---|---|---|
| Firewall State | On | On | On |
| Inbound Connections | Block | Block | Block |
| Outbound Connections | Allow | Allow | Allow |

The baseline blocks incoming connections by default while allowing outbound connections across the three profiles.

<p align="left">
  <img src="security-baseline-images/windows-firewall.png" width="70%">
</p>

*Figure 2 — Windows Firewall Configurations*

### 3.2 Microsoft Defender Antivirus

The workstation baseline includes the following Microsoft Defender configurations:

| Configuration | State |
|---|---|
| Configure detection for potentially unwanted applications | Enabled |
| Turn off Microsoft Defender Antivirus | Disabled |
| Configure monitoring for incoming and outgoing file and program activity  | Enabled |
| Monitor file and program activity on your computer | Enabled |
| Turn off real-time protection | Disabled |
| Turn on behavior monitoring | Enabled |

These settings maintain Microsoft Defender protection and enable monitoring capabilities on the Windows workstation.

<p align="left">
  <img src="security-baseline-images/microsoft-defender.png" width="70%">
</p>

*Figure 3 — General Microsoft Defender Configurations*

<p align="left">
  <img src="security-baseline-images/m-defender-real-time-protection.png" width="70%">
</p>

*Figure 4 — Microsoft Defender Real Time Protection Configuration*

### 3.3 Security Auditing

The workstation baseline also enables selected Windows audit policies.

| Audit Category | Subcategory | Configuration |
|---|---|---|
| Account Management | Audit Security Group Management | Success and Failure |
| Account Management | Audit User Account Management | Success and Failure |
| Detailed Tracking | Audit Process Creation | Success |
| Logon/Logoff | Audit Logoff | Success |
| Logon/Logoff | Audit Logon | Success and Failure |
| Logon/Logoff | Audit Other Logon/Logoff Events | Success and Failure |
| Logon/Logoff | Audit Special Logon | Success |
| Policy Change | Audit Audit Policy Change | Success and Failure |

Additional configurations include:

- Audit: Force audit policy subcategory settings (Windows Vista or later) to override category-level settings as Enabled.
- Include command-line in process creation events as Enabled.
- Interactive logon: Machine inactivity limit in 600 seconds.

These settings provide additional visibility into authentication, account management, process creation, and policy changes.

<p align="left">
  <img src="security-baseline-images/account-management.png" width="70%">
</p>

*Figure 5 — Account Management Configurations*

<p align="left">
  <img src="security-baseline-images/detailed-tracking.png" width="70%">
</p>

*Figure 6 — Detailed Tracking Configurations*

<p align="left">
  <img src="security-baseline-images/logon-logoff.png" width="70%">
</p>

*Figure 7 — Log on and Log off Configurations*

<p align="left">
  <img src="security-baseline-images/policy-change.png" width="70%">
</p>

*Figure 8 — Policy Change Configuration*

<p align="left">
  <img src="security-baseline-images/security-options.png" width="70%">
</p>

*Figure 9 — Force audit policy subcategory settings to override category-level settings*

<p align="left">
  <img src="security-baseline-images/audit-process-creation.png" width="70%">
</p>

*Figure 10 — Include command-line in process creation event*

<p align="left">
  <img src="security-baseline-images/inactivity-limit.png" width="70%">
</p>

*Figure 11 — Machine time inactivity*

### 3.4 Local Administrators Management

Group Policy Preferences are used to manage membership of the local `Administrators` group on workstations.

The `GG-WS-Admins` Active Directory group is added to the local Administrators group using the Update action.

Existing local users and groups are not automatically removed by this configuration.

The effective membership was verified on WIN11-CLIENT and included:

- `AD\Domain Admins`
- `AD\GG-WS-Admins`
- Local `Administrator`
- Local `Cliente`

The `user05` account is a member of `GG-WS-Admins`, granting it local administrative access through group membership.

<p align="left">
  <img src="security-baseline-images/local-admin.png" width="70%">
</p>

*Figure 12 — Administrators group members*

<p align="left">
  <img src="security-baseline-images/local-admin-validation.png" width="70%">
</p>

*Figure 13 — Local Administrators members validation using WIN11-CLIENT powershell*

## 4. Domain Controller Security Auditing

The `GPO-DomainController-Audit` is linked to the `Domain Controllers` OU and enables auditing of authentication and directory-related activities.

| Audit Category | Subcategory | Configuration |
|---|---|---|
| Account Logon | Audit Credential Validation | Success and Failure |
| Account Logon | Audit Kerberos Authentication Service | Success and Failure |
| Account Logon | Audit Kerberos Service Ticket Operations | Success and Failure |
| Account Management | Audit Security Group Management | Success and Failure |
| Account Management | Audit User Account Management | Success and Failure |

The policy also enables the advanced audit policy configuration override.

The configuration was validated directly on DC01 using `auditpol`, confirming that all five subcategories were enabled for both successful and failed events.

These audit settings provide the Windows security telemetry used in the three detection scenarios developed in this project.

<p align="left">
  <img src="security-baseline-images/account-logon-2gpo.png" width="70%">
</p>

*Figure 14 — Account Logon Configurations in GPO-DomainController-Audit*

<p align="left">
  <img src="security-baseline-images/account-management-2gpo.png" width="70%">
</p>

*Figure 15 — Account Management Configurations in GPO-DomainController-Audit*

## 5. Domain Account Policies

The `Default Domain Policy` defines password, account lockout, and Kerberos settings for the domain.

### 5.1 Password Policy

| Configuration | Value |
|---|---|
| Enforce password history | 24 passwords |
| Maximum password age | 0 days |
| Minimum password age | 1 days |
| Minimum password length | 14 characters |
| Password must meet complexity requirements | Enabled |
| Store passwords using reversible encryption | Disabled |

The maximum password age is set to zero, meaning domain passwords do not have a time-based expiration requirement.

<p align="left">
  <img src="security-baseline-images/password-policy.png" width="70%">
</p>

*Figure 16 — Password Policy Configurations*

### 5.2 Account Lockout Policy

| Configuration | Value |
|---|---|
| Account lockout duration | 15 minutes |
| Account lockout threshold | 10 invalid logon attempts |
| Reset account lockout counter after | 15 minutes |

<p align="left">
  <img src="security-baseline-images/account-lockout-policy.png" width="70%">
</p>

*Figure 17 — Account Lockout Policy Configurations*

### 5.3 Kerberos Policy

| Configuration | Value |
|---|---|
| Enforce user logon restrictions | Enabled |
| Maximum lifetime for service tickets | 600 minutes |
| Maximum lifetime for user ticket | 10 hours |
| Maximum lifetime for user ticket renewal | 7 days |
| Maximum tolerance for computer clock synchronization | 5 minutes |

These settings define the domain's authentication and ticket lifetime policies.

<p align="left">
  <img src="security-baseline-images/kerberos-policy.png" width="70%">
</p>

*Figure 18 — Kerberos Policy Configurations*

## 6. Windows LAPS

Windows Local Administrator Password Solution (Windows LAPS) was implemented through `GPO-Workstations-Baseline` to manage the local Administrator password on domain-joined workstations.

### 6.1 LAPS Configuration

| Configuration | Value |
|---|---|
| Password Backup Directory | Active Directory |
| Password Encryption | Enabled |
| Authorized Password Decryptor | AD\GG-LAPS-Readers |
| Password Complexity | Uppercase, lowercase, numbers, and special characters |
| Password Length | 20 characters |
| Password Age | 30 days |

The `GG-LAPS-Readers` security group is designated as the authorized password decryptor group. The `adm.labadmin` account is a member of this group.

The permissions required to read and decrypt the managed password were also configured and validated during implementation.

<p align="left">
  <img src="security-baseline-images/laps-configurations.png" width="70%">
</p>

*Figure 19 — LAPS Configurations*

<p align="left">
  <img src="security-baseline-images/password-backup-directory.png" width="50%">
</p>

*Figure 20 — Password backup directory*

<p align="left">
  <img src="security-baseline-images/enable-password-encrpytion.png" width="50%">
</p>

*Figure 21 — Password encryption configuration*

<p align="left">
  <img src="security-baseline-images/configure-authorized-password-decryptors.png" width="50%">
</p>

*Figure 22 — Authorized password decryptors*

<p align="left">
  <img src="security-baseline-images/laps-password-settings.png" width="50%">
</p>

*Figure 23 — LAPS password settings*

### 6.2 LAPS Validation

Windows LAPS functionality was validated on WIN11-CLIENT through its operational event log and Active Directory attributes.

The following events were observed:

| Event ID | Description |
|---|---|
| 10004 | LAPS policy processing completed successfully |
| 10021 | Effective LAPS policy configuration |
| 10020 | Local Administrator password updated successfully |
| 10018 | Active Directory updated successfully with the new password |

The Active Directory computer object also contained the encrypted password attribute `msLAPS-EncryptedPassword`.

The password expiration timestamp was successfully retrieved without exposing the password itself.

These results confirmed that the workstation processed the LAPS policy, updated its local Administrator password, and backed up the encrypted password to Active Directory.

<p align="left">
  <img src="security-baseline-images/laps-validation.png" width="70%">
</p>

*Figure 24 — LAPS validation in WIN11-CLIENT*

## 7. Security Controls Validation

The implemented controls were validated through Group Policy Results, Windows audit configuration, local group membership, and Windows LAPS operational events.

| Security Control | Validation Result |
|---|---|
| Workstation GPO Application | Confirmed on WIN11-CLIENT |
| Domain Controller GPO Application | Confirmed on DC01 |
| Windows Firewall | Configured across all profiles |
| Microsoft Defender | Protection and monitoring configurations enabled |
| Local Administrator Management | GG-WS-Admins applied to local Administrators |
| Domain Controller Auditing | Five audit subcategories enabled for Success and Failure |
| Domain Account Policies | Configurations confirmed in Default Domain Policy |
| Windows LAPS | Policy processing and password backup confirmed |
| LAPS Encryption | Encrypted password attribute present in Active Directory |
| LAPS Recovery Permissions | Previously validated for GG-LAPS-Readers |

## Conclusion

The security baseline established a set of preventive and auditing controls across the Active Directory domain and its Windows workstation.

The implementation combines endpoint protection, Windows Firewall, security auditing, local administrator management, domain account policies, and encrypted local administrator password management through Windows LAPS.

These controls provide the foundation for the centralized monitoring and threat detection scenarios implemented with Wazuh in this laboratory.
