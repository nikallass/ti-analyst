# Report template

File: `ti-<YYYY-MM-DD>-<input-slug>.md` in the working directory when it holds `.ti-org`, otherwise in `$TI_HOME/orgs/<slug>/reports/`. `<input-slug>`: vendor/actor + CVE or short title, lowercase, hyphens (`northwind-cve-2026-99001`, `saltmarsh-logistics-campaign`, `digest-2026-08-24`). Sections appear in this order; a section with nothing to say is kept with *not applicable* and one reason. Written in the user's language.

## Single item

```markdown
# <Input title>

**Organisation:** <name> (`<slug>`) · **Analysed:** <YYYY-MM-DD> · **Input:** <publisher, date, URL or file>
**Applicability:** <level> · **Impact:** <level>

<!-- brief modifier only -->
## Executive summary
Three to five sentences for management: what the threat is, whether and why it concerns us, what we are doing and by when. No tags, no jargon.
<!-- /brief -->

## Why it applies to us
<paragraph per verdict.md, every claim tagged>

## Why it matters
<paragraph per verdict.md, every claim tagged>

## Recorded exclusions quoted
- "<statement>" — <reason> (`<source>`, <date>) → still holds? / cancelled by user this run
*or* not applicable — no exclusion matches this input.

## Actions
| # | Action | Type | Where | Priority order |
|---|---|---|---|---|
| 1 | Upgrade Northwind VPN Gateway to 4.2.3 | patch | both appliances | first |
| 2 | Search Splunk for POST to /ssl-vpn/… since 2026-08-15 | detect | Splunk | first |
| 3 | Review VPN accounts created since … | hunt | AD | second |
| 4 | Inform ops lead; customer-facing SLA unaffected | communicate | — | second |
Types: `patch` · `mitigate` · `detect` · `hunt` · `communicate`. Order by what reduces exposure fastest.

## IOC / TTP
<!-- only when profile.md records a SIEM or EDR -->
| Type | Value | Context | Source |
|---|---|---|---|
| ATT&CK | T1190 Exploit Public-Facing Application | initial access | [input] |
| IP | 203.0.113.7 | scanner, 2026-08-21 | [input] |
*or* not applicable — no SIEM/EDR recorded in profile.

## Hunting hypotheses
<!-- only when profile.md records a SIEM or EDR -->
- "If the gateway was exploited before patching, we would see …" — query: …
*or* not applicable.

## Open questions
Questions still unanswered after this run, each labelled *narrows the verdict* or *does not block*, with the recommended answer. Empty → "none".

## Related earlier reports
Rows from the log (last 90 days, same org) sharing vendor / product / actor / CVE: date, input, verdict, path. Empty → "none in the last 90 days".

## Sources
- Input: …
- Enrichment: NVD, EPSS, CISA KEV, vendor advisory — or *Enrichment unavailable: <what failed>*
- Internal: <tool>:<ref> queried this run
- Context: inventory rows / profile sections used
```

## Digest (several items)

```markdown
# Threat digest — <YYYY-MM-DD>

**Organisation:** <name> (`<slug>`) · **Items:** <n> · **Inputs:** <list or folder>

<!-- brief modifier only --> ## Executive summary … <!-- /brief -->

## Overview
| # | Item | Applicability | Impact | One line |
|---|---|---|---|---|
sorted per verdict.md; items that are Not applicable are listed last in one row each.

## Open questions (all items)
One deduplicated batch, at most 5, each naming the item(s) it unblocks.

## <Item 1 title>
Applicability / Impact line, then the single-item sections *Why it applies to us* → *Sources*, omitting *Open questions* and *Related earlier reports* (they are consolidated below).

## <Item 2 title>
…

## Related earlier reports
## Sources
```

## Chat summary (after the file is written)

```
**<Applicability> / <Impact>** — <input title>
<3–5 sentences: what, why us, what to do first.>
Report: <path>
Context updated: <n> facts — <list>
Open questions: <count, or none>
```
