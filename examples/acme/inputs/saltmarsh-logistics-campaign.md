> Fictional threat report for demonstration. "Saltmarsh" is not a real threat actor.

# Saltmarsh expands from US healthcare to European logistics

**Publisher:** Example Threat Research · **Date:** 2026-08-21

## Key points
- Since July 2026, the financially motivated group tracked as Saltmarsh has shifted targeting from US healthcare providers to freight and logistics companies in the Netherlands, Germany, and Poland.
- Initial access is phishing with ISO attachments themed as customs documents (T1566.001), leading to a loader and Cobalt Strike.
- The group harvests VPN credentials from browser stores and uses them to re-enter over the victim's own SSL-VPN (T1078, T1133).
- Lateral movement via SMB and RDP inside the network (T1021.001, T1021.002); credential dumping with a renamed Mimikatz (T1003.001).
- Backup servers are targeted first: Veeam credentials are recovered from the configuration database; backups are deleted before encryption.
- The final payload encrypts VMware ESXi datastores via SSH enabled on hosts (T1486), using a Linux locker.
- Average dwell time before encryption: 6 days.

## Victims
Four logistics companies in NL/DE/PL confirmed since 2026-07-10; two had operations halted for more than a week.

## Indicators
- Loader C2: `update-customs-docs[.]com`, `198.51.100.23`
- Cobalt Strike watermark: 1234567890
- Locker filename: `esxi_locker`, drops `README_SALTMARSH.txt`
- Phishing sender domains: `dhl-customs-eu[.]com`, `zoll-dokumente[.]net`

## Recommendations
Block ISO attachments; enforce MFA on VPN; disable SSH on ESXi hosts; isolate backup infrastructure from the domain; alert on Veeam configuration database access.
