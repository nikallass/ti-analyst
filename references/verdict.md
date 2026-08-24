# Verdict

Two axes, closed vocabulary, prose evidence. The levels exist so reports are comparable and a digest can be sorted; they are never converted to numbers.

## Applicability — does this threat reach us?

| Level | Meaning |
|---|---|
| **Not applicable** | The affected technology / sector / precondition is `absent` with a cited row, or a matching exclusion exists. |
| **Possibly applicable** | Some signal matches (sector, platform family, vendor) but the deciding fact is `unknown` or has no row. Always paired with a question labelled *narrows the verdict*. |
| **Likely applicable** | The technology is `present` and the attack vector matches; version, configuration, or exposure preconditions are not confirmed. |
| **Highly likely** | Technology `present`, exposure matches the vector (internet-facing for remote exploits, internal for post-compromise), preconditions match what the context records. |
| **Confirmed** | Everything above plus a version/configuration match verified by an internal source or the user in this or a previous run. |

Rules:
- `absent` → **Not applicable**, regardless of how severe the input is. Say so in one paragraph and stop.
- A matching exclusion → quote it, then set the level it implies; if the exclusion is older than 12 months and decides the verdict, ask whether it still holds.
- A deciding `unknown` never blocks the report: give **Possibly applicable**, name the fact, ask the question.
- Sector/region targeting alone (no product match) caps at **Likely applicable**.

## Impact — how much does it matter if it applies?

| Level | Meaning |
|---|---|
| **Negligible** | Success yields little: no privilege, no data, no lateral path; or fully mitigated by a recorded compensating control. |
| **Limited** | Local or single-system effect; contained by existing controls; recovery routine. |
| **Significant** | Reaches important systems or gives a foothold with a realistic path onward; response needed this sprint. |
| **Severe** | Reaches a crown jewel or the perimeter; public exploit or active exploitation of the same vector; response needed this week. |
| **Critical** | Substantial damage is guaranteed on exploitation — crown jewel directly exposed, exploitation in the wild, no compensating control; act today. |

## Checklist (walk it; report the conclusions, not the checklist)

1. Exploitation status — PoC public, exploited in the wild, KEV listed `[enrichment]` / `[input]`.
2. Vector and preconditions — network / adjacent / local; auth required; default config `[input]` / `[enrichment]`.
3. Presence and version match `[inventory]`.
4. Exposure vs vector — internet-facing for remote pre-auth, internal for post-compromise `[inventory]`.
5. What the attacker gets — code execution, credentials, data; which crown jewel is reachable from there `[profile]`.
6. Compensating controls — EDR coverage, segmentation, MFA, WAF, recorded exclusions `[profile]`.
7. Targeting — actor's sectors/regions vs ours; same vendor or actor in the last 90 days of the log `[profile]` / `[log]`.
8. CVSS and EPSS — one sentence of context, never the driver `[enrichment]`.

## Evidence paragraphs

Written for a security or IT lead who is not a TI specialist: plain sentences, jargon glossed in parentheses on first use, one tag per claim.

**Why it applies to us** (3–6 sentences): the threat → the technique or vector → our asset (the inventory row) → its exposure → the preconditions and whether we meet them.

> Northwind PSIRT reports a pre-authentication remote code execution (an attacker runs code without logging in) in Northwind VPN Gateway 4.2.0–4.2.2 via the SSL-VPN web endpoint `[input]`. We run two Northwind VPN Gateway appliances on 4.2.1 with SSL-VPN enabled `[inventory]`, both internet-facing `[inventory]`. No configuration is required for exploitation beyond SSL-VPN being on `[enrichment]`. A public exploit was released on 2026-08-20 and CISA added the CVE to KEV on 2026-08-22 `[enrichment]`.

**Why it matters** (3–6 sentences): what the attacker gains → which crown jewels are reachable → compensating controls in place → what is happening in the wild or in our sector.

> Successful exploitation gives root on the appliance and access to the internal network as any VPN user `[input]`. The VPN segment routes to the TMS network, our most critical system `[profile]`. The appliances are not covered by EDR `[inventory]`, so the only detection is VPN gateway logs in Splunk `[profile]`. The same vendor's gateways were used for initial access in two logistics-sector ransomware cases this month `[input]`.

## Digest ordering

Sort by Applicability (Confirmed → Not applicable), then Impact (Critical → Negligible). Items sharing a product or actor are grouped, questions across all items deduplicated into one batch of at most 5.
