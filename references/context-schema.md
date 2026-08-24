# Context schema

All files are Markdown the user may edit by hand. The skill reads them at every run and appends/updates rows; it never rewrites a file wholesale.

## `.ti-org` (in the working directory, optional)

One line: the slug. Pins a directory to an org — typical for a consultant with one folder per client. Written only when the user asks; without it the slug comes from the argument or is `default`, and reports go to `$TI_HOME/orgs/<slug>/reports/` instead of the working directory.

```
acme
```

## `$TI_HOME/orgs/<slug>/reports/`

Reports for runs started outside a pinned directory. Created on first use.

## `$TI_HOME/orgs/<slug>/profile.md`

```markdown
---
slug: acme
name: ACME Logistics
created: 2026-08-24
updated: 2026-08-24
schema: 1
language: en
---

## Industry and regions
Logistics (freight forwarding); EU (NL, DE, PL); customers in UK.

## Size
~800 employees, ~1 000 endpoints, ~150 servers.

## Platforms
Windows 11 endpoints; servers ~70 % Linux (Ubuntu), rest Windows Server 2019/2022; VMware ESXi 8 on-prem; Azure for customer portal; AD + Entra ID hybrid.

## Perimeter
See inventory rows with exposure = internet-facing. Summary: Northwind VPN Gateway, Exchange Online, customer portal on Azure App Service behind Cloudflare.

## Security stack
EDR: CrowdStrike Falcon. SIEM: Splunk. Vulnerability scanner: Tenable. SOC: MSSP (business hours). Backup: Veeam.

## Crown jewels
| System | Platform | Why it matters |
|---|---|---|
| TMS (transport management, "Cargo") | Windows Server + MSSQL, on-prem | All shipments stop without it |
| Customer portal | Azure App Service | Customer data, contractual SLA |
| Warehouse WMS | Linux VMs on ESXi | Physical operations |

## Regulatory
unknown (2026-08-24) — asked lazily.

## Exclusions & compensating controls
| Scope | Statement | Reason | Source | Date |
|---|---|---|---|---|
| technique: T1133 External Remote Services via RDP | RDP is not exposed | All RDP behind VPN, verified by external scan | user | 2026-08-24 |
| actor: Saltmarsh | Not in their target set | They target US healthcare only; we are EU logistics | user | 2026-08-24 |

## Notes
Free text the user or the skill wants to keep.
```

- `Scope` values: `technology: <name>`, `technique: <ATT&CK id>`, `actor: <name>`, `cve: <id>`, `sector`, `region`.
- An exclusion is **quoted** in every report whose extraction matches its scope; the user cancels it with one sentence and the row is removed.
- `updated` is bumped on every write.

## `$TI_HOME/orgs/<slug>/inventory.md`

One table. One row per technology (product, platform, service), not per host.

```markdown
| Technology | Status | Details | Exposure | Criticality | Source | Date |
|---|---|---|---|---|---|---|
| Northwind VPN Gateway | present | v4.2.1, 2 appliances, SSL-VPN enabled | internet-facing | important | user | 2026-08-24 |
| VMware ESXi | present | 8.0u2, 6 hosts | internal | crown-jewel (WMS, TMS) | netbox | 2026-08-24 |
| Ivanti EPMM | absent | — | — | — | confluence:INFRA/Mobile | 2026-08-24 |
| Citrix NetScaler | unknown | — | unknown | — | user | 2026-08-24 |
```

- `Status`: `present` · `absent` · `unknown`.
- `Exposure`: `internet-facing` · `internal` · `unknown`.
- `Criticality`: `crown-jewel (<name>)` · `important` · `regular`. Criticality names the crown jewel from `profile.md` it serves.
- `Source`: `user` · `<tool>:<ref>` (`netbox`, `confluence:<space>/<page>`, `jira:<key>`) · `onboarding`.
- Updating a row: replace the row, keep the newest `Date`. A row older than 12 months with a volatile field (Details, Exposure) is re-confirmed only when it decides a verdict.

## `$TI_HOME/orgs/<slug>/sources.md`

Free-form list. Each entry: what it is, what it holds, how to reach it. Tool names are matched by keyword against the session's available tools/skills at run time; nothing here is a configured integration.

```markdown
- **Confluence, space INFRA** — network diagrams, VPN and firewall pages, application list. Reach: Atlassian MCP if present; otherwise https://wiki.example/spaces/INFRA.
- **NetBox** — devices, VMs, prefixes, services. Reach: NetBox MCP/skill if present; otherwise https://netbox.internal → Devices / Virtual Machines, filter by manufacturer or platform.
- **./docs** — architecture PDFs exported quarterly. Reach: read files in this folder.
- **Tenable exports** — monthly CSV in ./docs/tenable. Reach: grep by CVE ID.
- **Person: J. Doe (network lead)** — anything about the perimeter not in the wiki.
```

## `$TI_HOME/log.md`

Append-only, one row per analysed input (one row per item of a digest).

```markdown
| Date | Org | Input | Applicability / Impact | Summary | Report |
|---|---|---|---|---|---|
| 2026-08-24 | acme | Northwind PSIRT NW-2026-004 (CVE-2026-99001) | Highly likely / Severe | Pre-auth RCE in the SSL-VPN we expose; patch to 4.2.3 this week. | /Users/me/clients/acme/ti-2026-08-24-northwind-cve-2026-99001.md |
```

Before writing a report, this org's rows from the last 90 days sharing a vendor, product, actor, or CVE with the current input are listed under *Related earlier reports*.
