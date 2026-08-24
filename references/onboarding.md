# Onboarding interview

Run once, when a slug has no folder under `$TI_HOME/orgs/`. Ask all questions in one message, numbered, each with a recommended answer, in the user's language. Q0 is asked only for a named slug (the user passed one in the argument); for `default` start at Q1 and use *Organisation* as the display name. Every answer — including *don't know* — is written to `profile.md` / `inventory.md` / `sources.md` per [`context-schema.md`](context-schema.md); an unknown is stored as `unknown` with today's date so it is never re-asked.

Format each question as:

```
❓ **Q<n>** - **<title>**: <body>

➡️ <recommended answer>
```

Anything the user volunteers beyond the question (product versions, host counts, a wiki URL) is captured too.

## Questions

**Q0 — Slug and name.** Short unique identifier for the organisation (lowercase, `a-z0-9-`) plus the display name. Recommended: derived from the company name, e.g. `acme` — used as the folder name and in `.ti-org`.

**Q1 — Industry and regions.** Sector (as threat reports name sectors: finance, healthcare, logistics, energy, public sector, SaaS…) and countries/regions of operation. Recommended: one primary sector, secondary if any, and the countries where staff or infrastructure are.

**Q2 — Size.** Order of magnitude: employees, endpoints, servers. Recommended: rounded numbers (*~800 people, ~1 000 endpoints, ~150 servers*) — precision is not needed.

**Q3 — Platforms.** Endpoint and server OS mix; cloud providers (AWS / Azure / GCP / other / none); virtualisation (VMware ESXi, Hyper-V, Proxmox, KVM); identity (Active Directory, Entra ID, Okta, Google Workspace). Recommended: list each with a rough share, e.g. *Windows 11 endpoints, ~70 % Linux servers, ESXi on-prem, AD + Entra ID hybrid, Azure*.

**Q4 — Perimeter.** Everything reachable from the internet: firewall/VPN vendors and models, email gateway, web servers / WAF, remote access (RDP gateways, Citrix), exposed SaaS admin panels. Recommended: name vendors and products (*FortiGate SSL-VPN, Exchange Online, Cloudflare WAF, no public RDP*); this is the single most-used section in verdicts.

**Q5 — Security stack.** EDR, SIEM, SOAR, vulnerability scanner, email security, backup — product names, and whether there is a SOC (in-house, MSSP, none). Recommended: name each product or *none*; the presence of a SIEM/EDR switches on the IOC/TTP and hunting sections of reports.

**Q6 — Crown jewels.** The 3–5 systems or data sets whose compromise would hurt most (customer database, payment system, OT network, source code, ERP). Recommended: name them with the platform they run on, so inventory rows can reference them as `crown-jewel`.

**Q7 — Sources of truth.** Where facts about the infrastructure live and how to reach them: wiki/Confluence space, NetBox / CMDB, asset inventory exports, a local docs folder, a person. Recommended: name + URL or path + what it holds (*Confluence space INFRA — network diagrams; NetBox at netbox.internal — devices and VMs; ./docs — architecture PDFs*). These become `sources.md` and drive gap-filling in every later analysis.

Regulatory scope (GDPR, PCI DSS, national laws) is **not** asked here — it is asked lazily the first time an input concerns compliance.
