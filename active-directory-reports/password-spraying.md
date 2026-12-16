# Password Spraying Detection

## 1. Objective

This scenario focuses on detecting Password Spraying activity against an Active Directory environment using Wazuh SIEM. The simulation generates failed NTLM authentication attempts against multiple domain accounts from a single source. Windows Security events are collected and analyzed to develop custom detection rules capable of identifying suspicious authentication patterns through event correlation.

## 2. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Brute Force: Password Spraying | T1110.003 | Attempts to authenticate against multiple accounts using commonly guessed passwords. |

## 3. Attack Simulation

The simulation was performed from a Kali Linux machine connected to the internal lab network. The Domain Controller (DC01) was targeted through its SMB service using the `smbclient` utility.

Five different Active Directory accounts were used: `user01`, `user02`, `user03`, `user04`, and `user05`. Each account received one intentionally incorrect password attempt, with all attempts originating from the Kali workstation within a 120-second window.

The following command was used, repeated for each test account:

```bash
smbclient -L //192.168.50.20 -W AD -U user*
```

The authentication attempts resulted in the following error:

```text
NT_STATUS_LOGON_FAILURE
```

This confirmed that the SMB authentication requests were rejected by the target system.

<p align="left">
  <img src="password-spraying-images/kali.png" width="100%">
</p>

*Figure 1 — Failed SMB authentication attempts against multiple Active Directory accounts from Kali Linux.*

## 4. Windows Event Analysis

The Domain Controller recorded the authentication failures through Windows Security Event ID **4776**, associated with NTLM credential validation.

The collected events provided the following information:

| Field | Observed value |
|---|---|
| Event ID | 4776 |
| Reporting agent | DC01 |
| Agent ip | 192.168.50.20 |
| Target accounts | user01–user05 |
| Workstation | KALI |
| Authentication package | MICROSOFT_AUTHENTICATION_PACKAGE_V1_0 |
| Failure status | 0xc000006a |

The status code `0xc000006a` indicates that the authentication failed because of an incorrect password.

The Wazuh Agent installed on DC01 collected these events and forwarded them to the Wazuh Manager for analysis. The original events were also available through Wazuh Archives, allowing individual authentication attempts to be examined independently of generated alerts.

<p align="left">
  <img src="password-spraying-images/4776-wazuh.png" width="80%">
</p>

*Figure 2 — Collected Event ID 4776 records showing the target accounts, originating workstation, and authentication failure status.*

## 5. Wazuh Detection Rules

Two custom Wazuh rules were developed to identify and correlate the authentication failures.

Both rules were added at `/var/ossec/etc/rules/local_rules.xml` file using the Nano text editor.

### Rule 100120 — NTLM Authentication Failure

The first rule identifies failed NTLM credential validations originating from the Kali workstation.

Its detection conditions include:

- Windows Security Event ID 4776.
- Failure status `0xc000006a`.
- Workstation name matching `KALI`.
- A target username present in the event.

The rule inherits from the native Wazuh Windows audit failure rule (60104). PCRE2 matching is used for the workstation and username fields to ensure the expected values are correctly identified.

The `no_log` option suppresses individual alerts while allowing matching events to be used by the correlation rule.

<p align="left">
  <img src="password-spraying-images/100120-rule.png" width="80%">
</p>

*Figure 3 — Rule 100120 configured to identify failed NTLM authentication attempts from the Kali workstation.*

### Rule 100121 — Password Spraying Correlation

The second rule correlates events previously matched by rule 100120.

| Parameter | Configuration |
|---|---|
| Rule ID | 100121 |
| Severity | Level 12 |
| Parent rule | 100120 |
| Frequency | 5 |
| Timeframe | 120 seconds |
| Field comparison | `win.eventdata.targetUserName` |
| MITRE ATT&CK | T1110.003 |

The `different_field` condition evaluates differences in the target account name across matched events. The rule is configured to generate an alert when the specified frequency threshold is reached within the configured time window.

<p align="left">
  <img src="password-spraying-images/100121-rule.png" width="80%">
</p>

*Figure 4 — Password Spraying correlation rule using event frequency, timeframe, and target account comparison.*

## 6. Alert Generation and Investigation

The simulation successfully triggered the custom Wazuh correlation rule 100121.

The generated alert identified the activity as a possible Password Spraying attempt and was recorded by the Domain Controller agent.

The resulting alert contained the following information:

| Field | Result |
|---|---|
| Reporting agent | DC01 |
| Rule ID | 100121 |
| Agent ip | 192.168.50.20 |
| Severity | Level 12 |
| Detection | Possible Password Spraying |
| MITRE ATT&CK | T1110.003 |

The alert confirmed that the configured detection logic identified the tested authentication pattern involving multiple domain accounts within the specified time window.

<p align="left">
  <img src="password-spraying-images/100121-wazuh.png" width="80%">
</p>

*Figure 5 — Wazuh alert generated by rule 100121, identifying the simulated Password Spraying activity.*

## 7. Results

The scenario successfully demonstrated the collection, analysis, and correlation of failed NTLM authentication events within an Active Directory environment.

The custom detection rules identified the tested pattern involving five different domain accounts originating from the Kali workstation within a 120-second window, generating a Level 12 Wazuh alert.

This scenario demonstrates the practical application of Windows security auditing, SIEM monitoring, custom detection rule development, and event correlation for identity-related threat detection.

The detection was validated within the controlled lab environment. It uses the workstation name reported by Event ID 4776 rather than a source IP address. Its current configuration is also scoped to NTLM authentication failures originating from the Kali workstation; additional tuning and validation would be required for broader production environments.
