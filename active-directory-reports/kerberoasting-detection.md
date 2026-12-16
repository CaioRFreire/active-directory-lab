# Scenario 3 — Kerberoasting Detection

## 1. Objective

Simulate and detect Kerberoasting-related activity in an Active Directory environment by requesting Kerberos service tickets (TGS) for multiple accounts associated with Service Principal Names (SPNs). Windows Security Event ID 4769 is collected by Wazuh and correlated through custom detection rules to identify multiple service ticket requests from the same account and source within a short time window. The objective is to demonstrate Kerberos monitoring, event correlation, and threat detection without performing offline password cracking.

## 2. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Kerberoasting | T1558.003 | Request service tickets for accounts associated with SPNs and potentially attempt offline password cracking to recover service account credentials. |

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | Windows Server 2022 — DC01 |
| Domain | ad.lab |
| Domain Controller IP | 192.168.50.20 |
| Testing Machine | Kali Linux |
| Kali IP | 192.168.50.40 |
| Monitoring Platform | Wazuh 4.14.10 |
| Wazuh Manager | Ubuntu |
| Domain Account | user01 |
| Windows Event ID | 4769 |

## 4. Service Accounts

Three standard Active Directory service accounts were created in the `Service Accounts` organizational unit. Each account was associated with a different Service Principal Name (SPN).

| Account | Service Principal Name |
|---|---|
| svc_sql | MSSQLSvc/sql01.ad.lab:1433 |
| svc_web | HTTP/web01.ad.lab |
| svc_backup | CIFS/backup01.ad.lab |

These accounts were created with domain administrative privileges and were used to generate Kerberos service ticket requests during the simulation.

<p align="left">
  <img src="kerberoasting-images/service-accounts.png" width="100%">
</p>

*Figure 1 — Active Directory service accounts and their registered Service Principal Names (SPNs) used in the Kerberoasting simulation.*

## 5. Kerberoasting Simulation

Kerberoasting is an Active Directory attack technique in which an authenticated domain user requests service tickets (TGS) for accounts associated with SPNs. The encrypted portion of these tickets can be obtained and subjected to offline password guessing attempts.

In this lab, the simulation was performed using Impacket's `GetUserSPNs` tool from Kali Linux, authenticating with the standard domain account `user01`.

### 5.1 SPN Enumeration

The first step was to enumerate the SPNs registered in Active Directory:

```bash
impacket-GetUserSPNs 'ad.lab/user01' -dc-ip 192.168.50.20
```

The command queried the domain for accounts associated with SPNs, allowing the configured SQL, web, and backup service accounts to be identified.

<p align="left">
  <img src="kerberoasting-images/spn-kali.png" width="100%">
</p>

*Figure 2 - SPN enumeration performed from Kali Linux using Impacket GetUserSPNs with the standard domain account user01.*

### 5.2 Service Ticket Requests

After confirming the available SPNs, individual service tickets were requested for each service account:

```bash
impacket-GetUserSPNs 'ad.lab/user01' -dc-ip 192.168.50.20 -request-user svc_sql
```

```bash
impacket-GetUserSPNs 'ad.lab/user01' -dc-ip 192.168.50.20 -request-user svc_web
```

```bash
impacket-GetUserSPNs 'ad.lab/user01' -dc-ip 192.168.50.20 -request-user svc_backup
```

The `-request-user` parameter specifies the account for which the service ticket is requested. All three requests were performed using the same domain account and source machine within the configured detection time window.

The commands returned encrypted Kerberos service ticket material. No password cracking or offline password recovery was performed, as the objective was to generate and monitor the corresponding authentication events.

<p align="left">
  <img src="kerberoasting-images/kali-sql.png" width="100%">
</p>

*Figure 3 - TGS request for the svc_sql service account using Impacket GetUserSPNs from Kali Linux.*

<p align="left">
  <img src="kerberoasting-images/kali-web.png" width="100%">
</p>

*Figure 4 - TGS request for the svc_web service account using Impacket GetUserSPNs from Kali Linux.*

<p align="left">
  <img src="kerberoasting-images/kali-backup.png" width="100%">
</p>

*Figure 5 - TGS request for the svc_backup service account using Impacket GetUserSPNs from Kali Linux.*

## 6. Windows Event Collection

The service ticket requests generated Windows Security Event ID **4769 — A Kerberos service ticket was requested** on the Domain Controller.

This event records information about the requesting account, requested service, client address, ticket encryption type, and request status.

One of the collected events contained the following values:

| Event Field | Observed Value |
|---|---|
| Event ID | 4769 |
| Account Name | user01@AD.LAB |
| Service Name | svc_sql, svc_web, svc_backup |
| Client Address | ::ffff:192.168.50.40 |
| Client Port | 58432 |
| Ticket Encryption Type | 0x17 |
| Status | 0x0 |
| Computer | DC01.ad.lab |

The event confirmed that `user01` successfully requested a service ticket for `svc_sql`,`svc_web` and `svc_backup`  from the Kali machine.

The `0x17` encryption value identifies RC4-HMAC. This was observed in the inspected SQL service ticket request. However, encryption type was not used as a mandatory condition in the custom detection rules.

The events were collected by the Wazuh agent installed on DC01 and inspected through the `wazuh-archives-*` index in the Dashboard.

<p align="left">
  <img src="kerberoasting-images/4769-wazuh.png" width="80%">
</p>

*Figure 6 - Windows Security Event ID 4769 collected by Wazuh, showing the successful service ticket request for svc_sql, svc_web and svc_backup from the Kali machine.*

## 7. Wazuh Detection Rules

Custom Wazuh rules were developed to classify successful Kerberos service ticket requests and identify potentially suspicious patterns involving multiple service accounts.

### 7.1 Native Rule Investigation

During implementation, the native Windows rule 60106 was initially investigated as the parent rule for the custom detection.

However, testing with `wazuh-logtest` showed that the relevant event processing path matched native rule 92651. The initial custom rule configuration based on 60106 did not classify the Kali-generated events as expected.

The parent reference was therefore changed to 92651. This allowed the custom detection to process the relevant events correctly without permanently modifying the original Windows ruleset.

### 7.2 Rule 100140 — Kerberos Service Ticket Request

The first custom rule identifies successful Kerberos service ticket requests based on Windows Event ID 4769.

The rule uses native rule 92651 as its parent and checks the event ID and request status (`0x0`). This ensures that only successful service ticket requests are classified by this rule.

<p align="left">
  <img src="kerberoasting-images/100140-rule.png" width="80%">
</p>

*Figure 7 - Custom Wazuh rule 100140 configured in local_rules.xml to identify successful Kerberos service ticket requests.*

### 7.3 Rule 100141 — Possible Kerberoasting

The second custom rule performs event correlation to identify multiple service ticket requests from the same domain account and source address within a short time window.

The correlation uses the following conditions:

| Parameter | Purpose |
|---|---|
| `if_matched_sid` | Uses events previously classified by rule 100140 |
| `frequency="3"` | Requires three matching events |
| `timeframe="120"` | Defines a 120-second correlation window |
| `same_field` | Requires the same requesting account and source IP |
| `different_field` | Compares the requested service account across correlated events |
| `level="12"` | Generates a high-severity alert |
| MITRE ATT&CK | T1558.003 — Kerberoasting |

The rule correlates the requesting account, source address, and requested service information. It does not rely exclusively on RC4 or any other specific encryption type.

<p align="left">
  <img src="kerberoasting-images/100141-rule.png" width="80%">
</p>

*Figure 8 - Custom Wazuh rule 100141 configured in local_rules.xml to correlate multiple service ticket requests within a 120-second window.*

## 8. Detection Validation

After configuring the custom rules, the Wazuh Manager was restarted and the three service ticket requests were generated again from Kali Linux.

The resulting events were successfully processed by the custom detection rules.

The first two requests were classified by rule 100140. The third request satisfied the configured correlation conditions and triggered rule 100141.

The final result demonstrated the expected detection behavior:

| Request | Service Account | Triggered Rule |
|---|---|---|
| First request | svc_sql | 100140 |
| Second request | svc_web | 100140 |
| Third request | svc_backup | 100141 |

The resulting rule 100141 alert identified the activity as:

**Possible Kerberoasting: user01@AD.LAB requested tickets for multiple services from ::ffff:192.168.50.40**

The alert was generated with severity level 12 and mapped to MITRE ATT&CK technique T1558.003.

<p align="left">
  <img src="kerberoasting-images/100140-and-100141-wazuh.png" width="80%">
</p>

*Figure 9 - Wazuh correlation alert generated by rule 100141 after multiple service ticket requests for different service accounts from the same domain user and source address.*

## 9. Security Considerations

A successful Event ID 4769 does not independently indicate malicious activity. Service ticket requests are part of normal Kerberos authentication and frequently occur in legitimate Active Directory environments.

Similarly, RC4-HMAC usage can increase exposure to offline password guessing, but the presence of RC4 alone does not confirm Kerberoasting. AES provides stronger protection against these attempts, although it does not eliminate the underlying attack technique.

The custom detection therefore focuses on multiple service ticket requests associated with the same account and source within a short time window, rather than relying exclusively on the ticket encryption type.

The generated alert should be treated as an indicator requiring further investigation, not as proof of account compromise.

## 10. Results

This scenario demonstrated the generation, collection, and correlation of Kerberos service ticket requests in an Active Directory environment. By combining Windows Security Event ID 4769 with custom Wazuh rules, the lab successfully identified multiple service ticket requests associated with different service accounts within a short time window.

The implementation provided practical experience with Kerberos authentication monitoring, Windows event analysis, Wazuh custom rules, event correlation, and MITRE ATT&CK mapping for Kerberoasting detection.
