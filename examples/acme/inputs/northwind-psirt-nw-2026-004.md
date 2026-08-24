> Fictional advisory for demonstration. Northwind Networks and CVE-2026-99001 do not exist.

# Northwind Networks PSIRT Advisory NW-2026-004

**Published:** 2026-08-19 · **Updated:** 2026-08-22 · **Severity:** Critical (CVSS 3.1: 9.8)

## Summary
A pre-authentication remote code execution vulnerability (CVE-2026-99001) exists in the SSL-VPN web portal of Northwind VPN Gateway. An unauthenticated remote attacker can send a crafted HTTP request to `/ssl-vpn/auth/` to execute arbitrary code as root on the appliance.

## Affected products
- Northwind VPN Gateway 4.2.0, 4.2.1, 4.2.2 with the SSL-VPN web portal enabled
- Northwind VPN Gateway 4.1.x — not affected
- Appliances with SSL-VPN disabled (IPsec only) — not affected

## Fixed in
- 4.2.3 (released 2026-08-19)

## Exploitation
Northwind is aware of exploitation in the wild since approximately 2026-08-15. A public proof-of-concept was published on 2026-08-20. Observed post-exploitation: dumping of the VPN user database, creation of local admin accounts, and use of the appliance as a pivot into internal networks. CISA added CVE-2026-99001 to the Known Exploited Vulnerabilities catalog on 2026-08-22.

## Indicators
- Requests to `/ssl-vpn/auth/` with `Content-Type: application/x-nw-session` from unexpected sources
- Scanning source observed: 203.0.113.7, 198.51.100.44
- New files under `/data/portal/cache/*.so`

## Workarounds
Disable the SSL-VPN web portal until upgraded. Restrict `/ssl-vpn/` to known IP ranges where feasible.
