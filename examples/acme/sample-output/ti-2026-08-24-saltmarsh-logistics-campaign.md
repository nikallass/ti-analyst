# Saltmarsh expands from US healthcare to European logistics

**Organisation:** ACME Logistics (`acme`) · **Analysed:** 2026-08-24 · **Input:** Example Threat Research, 2026-08-21, file `ti-analyst/examples/acme/inputs/saltmarsh-logistics-campaign.md` (fictional report for demonstration)
**Applicability:** Likely applicable · **Impact:** Severe

## Why it applies to us

Example Threat Research reports that Saltmarsh, a financially motivated ransomware group, has since July 2026 targeted freight and logistics companies in the Netherlands, Germany and Poland, with four confirmed victims `[input]`. We are a freight-forwarding and warehousing company with offices in exactly NL, DE and PL `[profile]`. The intrusion chain runs through technologies we operate at every step: phishing with ISO attachments (a disk-image file that hides the malware from some mail filters) reaches our Windows 11 endpoints behind Exchange Online and Defender for Office 365 `[inventory]`; harvested VPN credentials are replayed over the victim's own SSL-VPN (T1078 Valid Accounts, T1133 External Remote Services) `[input]`, and our Northwind VPN Gateway is an internet-facing SSL-VPN used by staff *and* third-party carriers on the same appliance `[inventory]` `[profile]`; lateral movement over SMB and RDP and credential dumping with a renamed Mimikatz `[input]` map onto our on-prem Active Directory `[inventory]`; the group recovers Veeam credentials from the configuration database and deletes backups `[input]`, and our Veeam Backup & Replication 12.1 runs on a domain-joined Windows Server 2022 `[inventory]` — the exact condition the report tells victims to remove ("isolate backup infrastructure from the domain") `[input]`; the final locker encrypts VMware ESXi datastores over SSH `[input]`, and we run six ESXi 8.0u2 hosts `[inventory]`. Three preconditions are not recorded in our context and decide how far this goes: whether MFA (a second factor beyond the password) is enforced on the Northwind SSL-VPN for both the staff and carrier groups *(no row)*, whether SSH is enabled on the ESXi hosts *(no row)*, and whether Defender for Office 365 blocks ISO attachments *(no row)*. Confluence INFRA holds the first two, but the `confluence_search` permission was not granted this run, so they are asked below `[confluence:INFRA — not reachable]`.

## Why it matters

The campaign ends with the encryption of ESXi datastores `[input]`, and both of our top crown jewels — the TMS "Cargo" (all shipments stop without it) and the WMS (physical operations in four warehouses) — are virtual machines on those ESXi hosts `[profile]`. Before encrypting, Saltmarsh deletes backups using credentials from the Veeam configuration database `[input]`; our Veeam server is domain-joined `[inventory]`, so a domain compromise reaches the recovery path as well, and no offline or immutable copy is recorded in our context *(no row)*. CrowdStrike Falcon covers Windows and Linux servers but not the ESXi hosts or the VPN appliances `[inventory]`, so the last two stages of the chain (VPN re-entry, ESXi locker) are visible only through VPN logs in Splunk `[inventory]` and ESXi logs that are not recorded as ingested *(no row)*; the MSSP watches only in business hours `[profile]` against an average dwell time of six days `[input]`. Two of the four victims had operations halted for more than a week `[input]`. The same Northwind VPN gateway is, per our report of today, on 4.2.1 and vulnerable to a pre-authentication remote code execution that is exploited in the wild `[log]` — a group already targeting our sector's SSL-VPNs would not even need stolen credentials while that patch is outstanding. Compensating controls that do exist: Falcon on the Windows endpoints and servers should see the loader, Cobalt Strike and Mimikatz-style credential dumping `[inventory]`, and RDP is not exposed to the internet `[profile]`. Severe rather than Critical because the deciding configuration facts (VPN MFA, ESXi SSH, ISO blocking) are unconfirmed and EDR sits on the endpoint stages; if MFA is absent on the VPN and SSH is enabled on ESXi, this becomes Critical.

## Recorded exclusions quoted

- "Not in their target set" — Reports until 2026-06 showed US healthcare only (`user`, 2026-06-10), scope `actor: Saltmarsh` → **no longer holds**: the input documents the targeting shift to NL/DE/PL logistics since July 2026 with four confirmed victims `[input]`. The exclusion was not applied to this verdict. Recommended: cancel it (open question 4); the row stays in `profile.md` until you confirm.
- "RDP is not exposed" — All RDP behind VPN; confirmed by Tenable external scan (`user`, 2026-08-24), scope `technique: T1133 External Remote Services via RDP` → **still holds, but does not cover this input**: Saltmarsh's T1133 re-entry uses the SSL-VPN itself, not RDP `[input]`; it lowers only the internal RDP lateral-movement risk from the outside, not the VPN vector.

## Actions

| # | Action | Type | Where | Priority order |
|---|---|---|---|---|
| 1 | Confirm and, if missing, enforce MFA on the Northwind SSL-VPN for both the staff and the carrier VPN groups; until then, review carrier accounts and disable stale ones | mitigate | Northwind VPN Gateway (nw-vpn-01, nw-vpn-02) | first |
| 2 | Disable the SSH service on all six ESXi hosts and set Lockdown Mode (normal) so hosts are managed only via vCenter; if SSH is needed, allow it only from a jump host | mitigate | vCenter → each host → Configure → Services / Security Profile | first |
| 3 | Add `iso`, `img`, `vhd`, `vhdx` to the Defender for Office 365 anti-malware common-attachments filter; block the sender domains `dhl-customs-eu[.]com` and `zoll-dokumente[.]net` in the tenant allow/block list | mitigate | Microsoft Defender portal | first |
| 4 | Finish the outstanding upgrade of Northwind VPN Gateway 4.2.1 → 4.2.3 (CVE-2026-99001, exploited in the wild) — it removes the credential-free path to the same appliance | patch | both appliances | first |
| 5 | Hunt for the campaign IOCs and behaviours in Splunk and Falcon (queries below) covering 2026-07-01 → today | hunt | Splunk, CrowdStrike Falcon | first |
| 6 | Harden Veeam: rotate the Veeam service and repository credentials; enable MFA on the Veeam console; create an immutable or offline copy of TMS and WMS backups outside the domain (hardened Linux repository or object lock); plan moving the Veeam server off the production domain | mitigate | Veeam B&R 12.1 server | second |
| 7 | Forward ESXi and vCenter syslog to Splunk and alert on "SSH service enabled", ESXi shell logins, and Veeam configuration-database access from non-Veeam processes | detect | ESXi hosts, vCenter, Veeam server, Splunk | second |
| 8 | Test a full restore of one TMS and one WMS VM from the copy that an attacker with domain admin could not delete; record the outcome | mitigate | Veeam, ESXi | second |
| 9 | Brief the ops lead and the MSSP: ransomware campaign against our sector/region with 6-day dwell; ask the MSSP for out-of-hours escalation on VPN-anomaly, Veeam and ESXi alerts | communicate | ops lead, MSSP | second |
| 10 | Confirm cancellation of the "actor: Saltmarsh — not in their target set" exclusion so future reports on this actor are not discounted | communicate | `profile.md` | second |

## IOC / TTP

| Type | Value | Context | Source |
|---|---|---|---|
| ATT&CK | T1566.001 Phishing: Spearphishing Attachment | ISO themed as customs documents | [input] |
| ATT&CK | T1078 Valid Accounts | harvested VPN credentials | [input] |
| ATT&CK | T1133 External Remote Services | re-entry over victim's own SSL-VPN | [input] |
| ATT&CK | T1021.001 Remote Services: RDP | lateral movement | [input] |
| ATT&CK | T1021.002 Remote Services: SMB | lateral movement | [input] |
| ATT&CK | T1003.001 OS Credential Dumping: LSASS Memory | renamed Mimikatz | [input] |
| ATT&CK | T1486 Data Encrypted for Impact | Linux locker on ESXi datastores via SSH | [input] |
| Tool | Cobalt Strike, watermark 1234567890 | post-exploitation framework after the loader | [input] |
| Domain | `update-customs-docs[.]com` | loader C2 | [input] |
| IPv4 | `198.51.100.23` | loader C2 | [input] |
| Domain | `dhl-customs-eu[.]com` | phishing sender | [input] |
| Domain | `zoll-dokumente[.]net` | phishing sender | [input] |
| Filename | `esxi_locker` | Linux locker on ESXi | [input] |
| Filename | `README_SALTMARSH.txt` | ransom note dropped on datastores | [input] |

Behaviours the report names without an ATT&CK ID: credentials read from browser stores (maps to T1555.003) and backup deletion before encryption (maps to T1490) — *IDs not stated in input*, mapped here for hunting only.

## Hunting hypotheses

- "If the phishing wave reached us, Exchange Online holds messages from the two sender domains or with `.iso` attachments themed as customs documents since 2026-07-01." — query: Defender portal → Explorer → filter sender domain = `dhl-customs-eu.com` OR `zoll-dokumente.net`; and attachment extension = `iso`, subject contains `customs`/`Zoll`/`douane`, date ≥ 2026-07-01.
- "If a loader ran, an endpoint resolved or connected to the C2." — query (Splunk, if DNS/proxy/firewall logs are ingested; otherwise Falcon): `index=* (query="update-customs-docs.com" OR dest_ip="198.51.100.23") earliest=-60d`; Falcon → Investigate → Hosts: DNS request for `update-customs-docs.com`; also search Falcon for Cobalt Strike beacon detections since 2026-07-01.
- "If harvested credentials were replayed, the VPN logs show a user logging in from an IP or country never seen for that account, or the same account active from two locations within minutes." — query (Splunk, VPN logs ingested): `index=vpn sourcetype=northwind* action=success | stats dc(src_ip) as ips, values(src_country) by user | where ips>3`; and for carrier-group accounts specifically, any login outside the carrier's normal hours/geo.
- "If Mimikatz ran, Falcon has an LSASS credential-access detection, or Splunk AD logs show event 4624 logon type 10 (RDP) between workstations and towards the Veeam or ESXi management network." — query: `index=wineventlog EventCode=4624 Logon_Type=10 | stats count by src, dest, user | where dest="veeam-server"`; Falcon → Detections filter tactic = Credential Access since 2026-07-01.
- "If the Veeam configuration database was read, the Veeam server shows a process other than Veeam services opening the MSSQL/PostgreSQL configuration DB, or `Veeam.Backup.Configuration` files copied." — query: Falcon → host = Veeam server → file/process events for `sqlcmd`, `psql`, `VeeamBackup` database files by non-Veeam parents; Veeam console → History → any backup-job deletions or retention changes since 2026-07-01.
- "If the locker stage started, an ESXi host had SSH enabled or a shell login, and a datastore contains `esxi_locker` or `README_SALTMARSH.txt`." — query: vCenter → each host → Monitor → Events for "SSH for the ESX Shell has been enabled" / "User ... logged in"; on each host `find /vmfs/volumes -name 'README_SALTMARSH.txt' -o -name 'esxi_locker'`. ESXi syslog is not recorded as ingested into Splunk, so this is a manual check until action 7 is done.

## Open questions

1. Is MFA enforced on the Northwind SSL-VPN for both the staff group and the carrier group? — *narrows the verdict* — recommended answer: yes for both (if only staff, the carrier group is the weak path). Source: Confluence INFRA → VPN page, or the network lead.
2. Is the SSH service enabled on any of the six ESXi hosts, and is Lockdown Mode set? — *narrows the verdict* — recommended answer: SSH disabled on all six, Lockdown Mode normal. Source: vCenter → Host → Configure → Services.
3. Does Defender for Office 365 block ISO/IMG attachments (common-attachments filter)? — *narrows the verdict* — recommended answer: yes, `iso`, `img`, `vhd` listed. Source: Defender portal → Threat policies → Anti-malware.
4. Do you cancel the exclusion "actor: Saltmarsh — not in their target set" (2026-06-10)? — *narrows the verdict* — recommended answer: cancel; the input shows the actor now targets our sector and regions.
5. Is there an immutable or offline copy of TMS/WMS backups outside the domain, and is ESXi/vCenter syslog forwarded to Splunk? — *does not block* — recommended answer: yes to both; a "no" on the first raises Impact to Critical.

## Related earlier reports

- 2026-08-24 — Northwind PSIRT NW-2026-004 (CVE-2026-99001) — Confirmed / Critical — pre-auth RCE in the same SSL-VPN portal that Saltmarsh re-enters through; patch to 4.2.3 still open — `/Users/nik.a.medvedev/Downloads/Matt_Pockock_Demo/demo-acme/ti-2026-08-24-northwind-cve-2026-99001.md` (shared product: Northwind VPN Gateway; shared technique: T1133).

## Sources

- Input: Example Threat Research, "Saltmarsh expands from US healthcare to European logistics", 2026-08-21 — `ti-analyst/examples/acme/inputs/saltmarsh-logistics-campaign.md` (fictional).
- Enrichment: not applicable — the input carries no CVE and links no vendor advisory; NVD, EPSS and CISA KEV were not queried. IOC domains were not resolved (fictional, reserved documentation ranges).
- Internal: `confluence:INFRA` — attempted via Atlassian MCP, `confluence_search` permission not granted; nothing read. No NetBox, Tenable export or Defender tool in session.
- Context: inventory rows Northwind VPN Gateway, VMware ESXi, Veeam Backup & Replication, CrowdStrike Falcon, Splunk, Microsoft Windows 11, Microsoft Defender for Office 365, Active Directory (on-prem); profile sections Industry and regions, Platforms, Perimeter, Security stack, Crown jewels, Exclusions, Notes; log row 2026-08-24 Northwind.
