---
slug: acme
name: ACME Logistics
created: 2026-08-24
updated: 2026-08-24
schema: 1
language: en
---

## Industry and regions
Logistics — freight forwarding and warehousing. Offices in NL, DE, PL; customers across EU and UK.

## Size
~800 employees, ~1 000 endpoints, ~150 servers, 4 warehouses.

## Platforms
Endpoints: Windows 11. Servers: ~70 % Ubuntu 22.04, rest Windows Server 2019/2022. Virtualisation: VMware ESXi 8 on-prem (6 hosts). Cloud: Azure (customer portal). Identity: Active Directory + Entra ID hybrid.

## Perimeter
Northwind VPN Gateway (SSL-VPN) for staff and 3rd-party carriers; Exchange Online; customer portal on Azure App Service behind Cloudflare; SFTP server for EDI with customers.

## Security stack
EDR: CrowdStrike Falcon on Windows and Linux servers (not on appliances). SIEM: Splunk. Vulnerability scanner: Tenable, monthly. SOC: MSSP, business hours. Backup: Veeam Backup & Replication 12 on a Windows server. Email security: Microsoft Defender for Office 365.

## Crown jewels
| System | Platform | Why it matters |
|---|---|---|
| TMS "Cargo" (transport management) | Windows Server 2022 + MSSQL, on-prem VMs on ESXi | All shipments stop without it |
| WMS (warehouse management) | Ubuntu VMs on ESXi | Physical operations in 4 warehouses |
| Customer portal | Azure App Service | Customer data, contractual SLA |
| EDI/SFTP exchange | Ubuntu, DMZ | Order flow with top-20 customers |

## Regulatory
unknown (2026-08-24) — asked lazily.

## Exclusions & compensating controls
| Scope | Statement | Reason | Source | Date |
|---|---|---|---|---|
| technique: T1133 External Remote Services via RDP | RDP is not exposed | All RDP behind VPN; confirmed by Tenable external scan | user | 2026-08-24 |
| actor: Saltmarsh | Not in their target set | Reports until 2026-06 showed US healthcare only | user | 2026-06-10 |

## Notes
Carriers connect over the same VPN gateway as staff; separate VPN group but same appliance.
