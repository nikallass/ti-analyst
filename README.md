# ti-analyst

A Claude Code skill for people who triage threat intelligence regularly — in one organisation or as a consultant across several clients.

Give it a threat report, an advisory, a piece of security news, or a CVE ID. It answers three questions **for your organisation**, in prose, with every claim tagged to its evidence:

1. **Does this apply to us?** — `Not applicable · Possibly · Likely · Highly likely · Confirmed`
2. **How much does it matter?** — `Negligible · Limited · Significant · Severe · Critical`
3. **What do we do?** — patch / mitigate / detect / hunt / communicate actions, in the order that reduces exposure fastest.

No scores. A verdict reads like *"we run two Northwind VPN Gateways on 4.2.1, both internet-facing `[inventory]`; the advisory covers 4.2.0–4.2.2 pre-auth `[input]`; a public exploit exists `[enrichment]`"* — not like *"7.8"*.

## How it learns your organisation

The skill keeps an **org context** in the project folder, `./ti-context/`:

- `profile.md` — industry, size, platforms, perimeter, security stack, crown jewels, and a table of *exclusions* ("we don't expose RDP", "that actor doesn't target our sector").
- `inventory.md` — one row per technology: present / absent / unknown, exposure, criticality, **source and date**.
- `sources.md` — where the truth lives (Confluence, NetBox, CMDB, a docs folder, a person).
- `log.md` — one row per analysed input, used for *Related earlier reports* over the last 90 days.

One project folder is one organisation. A consultant keeps one folder per client; nothing is stored outside the folder, so it can be versioned, shared with the client, or deleted as a unit.

First run: a 7-question onboarding interview (industry, size, platforms, perimeter, security stack, crown jewels, sources of truth). After that, the skill asks only what the current input needs and only what the context does not already hold — at most five numbered questions per round, each with a recommended answer. *Don't know* is remembered as `unknown` and never re-asked. When you push back on a verdict ("not applicable because…"), the reason is stored and quoted in later reports.

Before asking you, the skill tries to find the answer itself: it reads `sources.md` and, if a matching tool is available in the session (an Atlassian MCP, a NetBox skill, a local docs folder), queries it read-only and records the result with provenance. If no tool exists it points you to the exact place to look and offers to help connect it.

## Install

Requires [Claude Code](https://code.claude.com) (CLI, desktop app, or IDE extension). Pick one:

**A. With the `skills` CLI** — installs for the current project or globally:

```bash
npx skills add <github-user>/ti-analyst          # project: ./.claude/skills/ti-analyst
npx skills add <github-user>/ti-analyst -g       # global:  ~/.claude/skills/ti-analyst
```

**B. Plain git** — global install for every project:

```bash
git clone https://github.com/<github-user>/ti-analyst ~/.claude/skills/ti-analyst
```

or per project:

```bash
git clone https://github.com/<github-user>/ti-analyst .claude/skills/ti-analyst
```

Start (or restart) Claude Code; `/ti-analyst` appears in the slash-command list. Update later with `git pull` in that folder.

Enrichment (NVD, EPSS, CISA KEV) uses Claude Code's web fetch and `curl`; nothing else to install. Internal lookups use whatever MCP servers you have connected (Atlassian, NetBox, …) — none are required.

## Use

```bash
cd ~/work/threat-intel                          # any folder: it becomes the organisation's folder
claude
> /ti-analyst https://vendor.example/psirt/NW-2026-004
> /ti-analyst CVE-2026-99001 CVE-2026-99002
> /ti-analyst ./inbox/*.md                        # several inputs → one digest
> /ti-analyst brief <input>                       # adds an executive summary on top
> does this affect us? <pasted or dropped file>   # triggers without the slash command
```

First run in a folder: the onboarding interview, then `./ti-context/` is created. Output: `ti-<date>-<slug>.md` in the folder, a short summary in chat, one row in `ti-context/log.md`.

## What leaves your machine

CVE IDs are sent to NVD, FIRST (EPSS), and CISA (KEV); URLs you pass are fetched. Org context is stored in the project folder and is not filtered — anything you type or the skill records may be included in queries to tools you have connected (your Confluence, your NetBox). Review `ti-context/` before sharing or committing it.

## Try it

`examples/acme/` holds a fictional logistics company and two fictional inputs. See [`examples/README.md`](examples/README.md).

## Layout

```
SKILL.md                        the process
references/onboarding.md        the 8 onboarding questions
references/context-schema.md    file formats: profile, inventory, sources, log
references/verdict.md           the two vocabularies, the checklist, the evidence paragraphs
references/report-template.md   single-item and digest report layouts
examples/acme/                  fictional org context + two inputs
```
