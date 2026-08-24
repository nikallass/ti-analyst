| Technology | Status | Details | Exposure | Criticality | Source | Date |
|---|---|---|---|---|---|---|
| Northwind VPN Gateway | present | v4.2.1, 2 appliances (nw-vpn-01 web portal on; nw-vpn-02 unknown) | internet-facing | important | user | 2026-08-24 |
| VMware ESXi | present | 8.0u2, 6 hosts, vCenter 8 | internal | crown-jewel (TMS, WMS) | onboarding | 2026-08-24 |
| Veeam Backup & Replication | present | 12.1 on Windows Server 2022, domain-joined | internal | crown-jewel (recovery) | onboarding | 2026-08-24 |
| CrowdStrike Falcon | present | Windows + Linux servers; not on appliances or ESXi | internal | — | onboarding | 2026-08-24 |
| Splunk | present | Enterprise 9, VPN and AD logs ingested | internal | — | onboarding | 2026-08-24 |
| Microsoft Exchange (on-prem) | absent | migrated to Exchange Online 2024 | — | — | onboarding | 2026-08-24 |
| Cloudflare WAF | present | in front of customer portal | internet-facing | crown-jewel (customer portal) | onboarding | 2026-08-24 |
| OpenSSH (EDI/SFTP) | present | Ubuntu 22.04, key auth only | internet-facing | crown-jewel (EDI) | onboarding | 2026-08-24 |
| Citrix NetScaler | unknown | — | unknown | — | user | 2026-08-24 |
| Ivanti EPMM | absent | — | — | — | user | 2026-08-24 |
