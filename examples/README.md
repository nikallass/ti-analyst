# Try ti-analyst on a fictional org

Everything here is fictional: ACME Logistics, Northwind Networks, CVE-2026-99001, the "Saltmarsh" actor. Enrichment lookups for the CVE will fail — that is expected and exercises the *Enrichment unavailable* path.

```bash
mkdir -p ~/.claude/ti/orgs/acme
cp examples/acme/profile.md examples/acme/inventory.md examples/acme/sources.md ~/.claude/ti/orgs/acme/
claude                                       # from any folder; name the org so `default` is untouched
> /ti-analyst acme <path-to>/examples/acme/inputs/northwind-psirt-nw-2026-004.md
> /ti-analyst acme <path-to>/examples/acme/inputs/saltmarsh-logistics-campaign.md
> /ti-analyst acme brief <both paths>       # digest with executive summary
```

Remove it afterwards with `rm -rf ~/.claude/ti/orgs/acme` (and its rows from `~/.claude/ti/log.md`).

Reports land in `~/.claude/ti/orgs/acme/reports/`. To have them in the current folder instead, ask the skill to pin the folder (it writes `.ti-org`).

What to expect:

- **Northwind advisory** → *Confirmed / Critical* (a real run is in `acme/sample-output/`): ACME runs the affected gateway version, internet-facing, portal confirmed on one appliance, exploited in the wild, no EDR on the appliance, VPN routes to the TMS crown jewel. The open question about the second appliance narrows the verdict for that appliance only. Enrichment reports *unavailable* for the fictional CVE.
- **Saltmarsh report** → *Likely applicable / Severe* (real run in `acme/sample-output/`): the profile holds an exclusion claiming Saltmarsh targets US healthcare only; the report says they moved to EU logistics. The skill quotes the exclusion, flags it as contradicted, does not apply it, and asks whether to cancel it. Three unrecorded facts (VPN MFA, ESXi SSH, ISO blocking) keep it below *Confirmed / Critical* and become the questions. The earlier Northwind report is picked up from the log under *Related earlier reports*.
