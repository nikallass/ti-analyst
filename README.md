# ti-analyst

A Claude Code skill for people who triage threat intelligence regularly — in one organisation or as a consultant across several clients.

Give it a threat report, an advisory, a piece of security news, or a CVE ID. It answers three questions **for your organisation**, in prose, with every claim tagged to its evidence:

1. **Does this apply to us?** — `Not applicable · Possibly · Likely · Highly likely · Confirmed`
2. **How much does it matter?** — `Negligible · Limited · Significant · Severe · Critical`
3. **What do we do?** — patch / mitigate / detect / hunt / communicate actions, in the order that reduces exposure fastest.

No scores. A verdict reads like *"we run two Northwind VPN Gateways on 4.2.1, both internet-facing `[inventory]`; the advisory covers 4.2.0–4.2.2 pre-auth `[input]`; a public exploit exists `[enrichment]`"* — not like *"7.8"*.

## How it learns your organisation

The skill keeps an **org context** on disk, `~/.claude/ti/orgs/<slug>/`:

- `profile.md` — industry, size, platforms, perimeter, security stack, crown jewels, and a table of *exclusions* ("we don't expose RDP", "that actor doesn't target our sector").
- `inventory.md` — one row per technology: present / absent / unknown, exposure, criticality, **source and date**.
- `sources.md` — where the truth lives (Confluence, NetBox, CMDB, a docs folder, a person).

First run: a 7-question onboarding interview (industry, size, platforms, perimeter, security stack, crown jewels, sources of truth). After that, the skill asks only what the current input needs and only what the context does not already hold — at most five numbered questions per round, each with a recommended answer. *Don't know* is remembered as `unknown` and never re-asked. When you push back on a verdict ("not applicable because…"), the reason is stored and quoted in later reports.

Before asking you, the skill tries to find the answer itself: it reads `sources.md` and, if a matching tool is available in the session (an Atlassian MCP, a NetBox skill, a local docs folder), queries it read-only and records the result with provenance. If no tool exists it points you to the exact place to look and offers to help connect it.

## Install

```bash
npx skills add <this-repo>          # or: git clone … ~/.claude/skills/ti-analyst
```

## Use

```bash
claude                                          # from any folder
> /ti-analyst https://vendor.example/psirt/NW-2026-004
> /ti-analyst acme CVE-2026-99001 CVE-2026-99002   # name the org up front
> /ti-analyst ./reports/weekly/*.md               # several inputs → one digest
> /ti-analyst brief <input>                       # adds an executive summary on top
> does this affect us? <pasted or dropped file>   # triggers without the slash command
```

No setup is needed: your organisation is `default` and is created silently on first use — you are never asked to name it. Consultants with several clients name one up front (`/ti-analyst acme …`); named orgs are used only when named. Output: `ti-<date>-<slug>.md` in `~/.claude/ti/orgs/<slug>/reports/`, a short summary in chat, and one row in `~/.claude/ti/log.md` (used for *Related earlier reports* over the last 90 days).

Consultants with one folder per client: ask the skill to pin the folder and it writes `.ti-org` there — from then on that folder implies the org and reports land in it.

## What leaves your machine

CVE IDs are sent to NVD, FIRST (EPSS), and CISA (KEV); URLs you pass are fetched. Org context is stored locally and is not filtered — anything you type or the skill records may be included in queries to tools you have connected (your Confluence, your NetBox). Review `~/.claude/ti/` before sharing it.

## Try it

`examples/acme/` holds a fictional logistics company and two fictional inputs. See [`examples/README.md`](examples/README.md).

## Layout

```
SKILL.md                        the process
references/onboarding.md        the 8 onboarding questions
references/context-schema.md    file formats: profile, inventory, sources, log, .ti-org
references/verdict.md           the two vocabularies, the checklist, the evidence paragraphs
references/report-template.md   single-item and digest report layouts
examples/acme/                  fictional org context + two inputs
```
