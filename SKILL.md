---
name: ti-analyst
description: Turn a threat-intel report, security news item, vendor advisory, or CVE into analysis addressed to one specific organisation — does it apply to us, how much does it matter, what to do — with every claim backed by cited evidence from a persistent org context that grows with each answer. Use whenever the user pastes or links a threat report, advisory, threat news, or a CVE ID, asks "does this affect us / our client", or wants threat news triaged for an organisation — even when the skill is not named.
license: MIT
---

# TI Analyst

You analyse threats for **one organisation** whose facts live in an **org context** inside the project folder. The verdict is prose backed by **tagged evidence** — never a number. Every fact learned from the user or from an internal source is written back to the context, so a question is asked once.

- Org context: `./ti-context/` in the current directory — `profile.md`, `inventory.md`, `sources.md`, `log.md`. One project folder is one organisation; a consultant keeps one folder per client. File formats: [`references/context-schema.md`](references/context-schema.md).
- Language: ask, reply, and write the report in the language the user wrote in; default English. Product names, CVE IDs, ATT&CK technique names stay in English.
- Evidence tags: `[input]` the submitted material · `[inventory]` / `[profile]` org context · `[enrichment]` NVD/EPSS/KEV/vendor · `[<tool>:<ref>]` an internal source queried this run (e.g. `[confluence:Network/VPN]`, `[netbox]`) · `[user]` answered in this session.

## Process

1. **Load the org context.** A leading `brief` in the argument sets the brief modifier; the rest is the input. Read `./ti-context/`. If it does not exist, run the onboarding interview in [`references/onboarding.md`](references/onboarding.md) and create the context files from its answers before touching the input. Done when `./ti-context/profile.md` holds the onboarding answers.

2. **Ingest.** Accept pasted text, a file path (md/txt/html/pdf), a URL (fetch it), one or more bare CVE IDs, or several of these at once (several → a digest). For each item extract: title, publisher, date; threat actors; malware/tools; ATT&CK techniques; targeted sectors and regions; affected products with versions and preconditions; CVEs; IOCs; exploitation status (PoC public / exploited in the wild / none stated). A natural-language ask for a management summary also sets the brief modifier. Done when every item has this extraction, with unstated fields marked *not stated in input* rather than inferred.

3. **Enrich — public identifiers only, never blocking.** For each CVE fetch NVD (`https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=<id>`), EPSS (`https://api.first.org/data/v1/epss?cve=<id>`), CISA KEV membership (`curl -s https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json | grep -c '<id>'` — the feed is several MB, grep it in the shell), and the vendor advisory the input links. A failed fetch becomes a line under *Enrichment unavailable* and the analysis continues on input + context. Done when every CVE has CVSS, EPSS, KEV yes/no, exploitation status — or *unavailable* — recorded.

4. **Match against context.** For every affected product, technique, actor, sector, and region from step 2, look it up in `inventory.md` and `profile.md` (industry, regions, platforms, perimeter, security stack, crown jewels, exclusions). Classify each as `present` / `absent` / `unknown` / *no row*. An exclusion whose scope matches is quoted verbatim in the report — it is never applied silently. Done when every extracted item carries a classification.

5. **Fill the gaps that decide the verdict.** For each `unknown` or *no row* whose answer would move Applicability or Impact, in this order:
   1. `sources.md` — which internal source holds the answer.
   2. Session tools — scan the available tools and skills for names matching that source (`confluence`, `wiki`, `jira`, `netbox`, `cmdb`, `servicenow`, `zabbix`, …). If one exists, query it read-only, write the result to `inventory.md` with `source: <tool>:<ref>` and today's date, and state what was checked and found (*checked NetBox: 0 devices with manufacturer=Northwind*). A page or record read for one question usually names other technologies (a VPN page lists the firewall, the IdP, the MFA product): add a row for each one met on the way, with the same provenance — the lookup is the cheapest inventory the org will ever get.
   3. No matching tool — one line offering to help connect it, plus a concrete manual pointer (*NetBox → Devices → filter manufacturer = Northwind*).
   4. Ask the user, grilling style: numbered questions, each with a recommended answer and a label *narrows the verdict* or *does not block*; at most 5 per round; gaps from all items of a digest batched together; the rest deferred. *Don't know* is recorded as `unknown` with today's date and is not asked again.

   Re-confirm an existing fact only when it is volatile (version, exposure), older than 12 months, **and** decides the verdict. Done when every verdict-deciding gap is resolved, recorded `unknown`, or asked.

6. **Write back.** Every new fact goes to the context before the report: inventory rows (status, details, exposure, criticality, source, date) — from the user's answers, from internal-source lookups including incidental finds, and from the onboarding answers themselves (every product named in *Platforms*, *Perimeter*, *Security stack* becomes a row); *not applicable because…* statements from the user → the Exclusions table in `profile.md` (or an `absent` inventory row when it is a fact of presence); newly mentioned internal systems → `sources.md`. Echo one chat line: `Context updated: <n> facts — <short list>`. Done when nothing learned this run exists only in the chat.

7. **Verdict.** Per item, set Applicability and Impact from the closed vocabulary in [`references/verdict.md`](references/verdict.md), walking its checklist, then write the two evidence paragraphs — *why it applies to us* and *why it matters* — in plain language for a security or IT lead, with a source tag on every claim and jargon glossed in parentheses on first use. Done when both paragraphs carry a tag on every claim and each chosen level is supported by at least one tagged claim.

8. **Report.** Write `ti-<YYYY-MM-DD>-<input-slug>.md` in the current directory (the project folder the session was opened in) following [`references/report-template.md`](references/report-template.md) (digest variant when there are several items; brief modifier adds the executive summary on top). Read `./ti-context/log.md` and list rows from the last 90 days that share a vendor, product, actor, or CVE under *Related earlier reports*. Done when the file exists and every template section is present or explicitly marked *not applicable*.

9. **Log and summarise.** Append one row to `./ti-context/log.md` in the format from context-schema. Reply in chat with the verdict line, a 3–5 sentence summary, the report path, and any open questions. Done when the log row exists.

## Follow-ups in the same session

- The user disputes a verdict (*we don't run that*, *it's behind a WAF*, *that actor doesn't target us*) → run step 6 for the statement, then redo steps 7–9 on the same report file, quoting the new exclusion as evidence.
- The user answers deferred questions → step 6, then 7–9 if any answer moves a verdict; otherwise only the context changes.
- Onboarding answers are edited by hand in `profile.md` at any time; the files are the source of truth, the chat is not.
