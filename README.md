# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 18:22 UTC

New CVEs published between 2026-12-26 17:18 UTC and 2026-12-26 18:22 UTC.

[Full CSV](data/new-cves-2026-12-26T18-22-34-041307Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 18:18:58 | [CVE-2026-156685](https://nvd.nist.gov/vuln/detail/CVE-2026-156685) | High | 8.7 | Joomla Extension - joomsky.com - Missing ownership check when saving resume sections in JS Jobs extension 1.0.0-1.5.9 -… |
| 2026-12-26 18:18:59 | [CVE-2026-156687](https://nvd.nist.gov/vuln/detail/CVE-2026-156687) | High | 8.7 | Joomla Extension - joomsky.com - SQL injection in saved job searches in JS Jobs extension 1.0.0-1.5.9 - The duration, l… |
| 2026-12-26 18:18:59 | [CVE-2026-156691](https://nvd.nist.gov/vuln/detail/CVE-2026-156691) | Critical | 9.2 | Joomla Extension - joomsky.com - Unauthenticated SQL injection in custom job field filters on PHP below 8.1 in JS Jobs… |
| 2026-12-26 18:18:59 | [CVE-2026-156700](https://nvd.nist.gov/vuln/detail/CVE-2026-156700) | High | 8.3 | Joomla Extension - hikashop.com - Customer account takeover through the PayPal Checkout express flow in HikaShop extens… |
| 2026-12-26 18:18:59 | [CVE-2026-156701](https://nvd.nist.gov/vuln/detail/CVE-2026-156701) | Medium | 6.3 | Joomla Extension - hikashop.com - Guest orders attached to registered customers in the PayPal Express payment plugin in… |
| 2026-12-26 18:18:59 | [CVE-2026-157922](https://nvd.nist.gov/vuln/detail/CVE-2026-157922) | High | 8.6 | Joomla Extension - hikashop.com - Privilege escalation to Super User through mass actions in HikaShop extension 1.0.0-6… |
| 2026-12-26 18:19:00 | [CVE-2026-160329](https://nvd.nist.gov/vuln/detail/CVE-2026-160329) | High | 7.1 | Django-CRM through 3.1.1 contains a server-side template injection vulnerability in signature_preview() that renders us… |
| 2026-12-26 18:19:00 | [CVE-2026-160330](https://nvd.nist.gov/vuln/detail/CVE-2026-160330) | High | 7.1 | Halo before 2.27.2 contains a path traversal vulnerability in spec.template handling that allows post authors to render… |
| 2026-12-26 18:19:00 | [CVE-2026-160331](https://nvd.nist.gov/vuln/detail/CVE-2026-160331) | Low | 2.3 | Shelf.nu before 2.5.1 contains an authorization bypass vulnerability in the createAsset and updateAsset services that a… |
| 2026-12-26 18:19:00 | [CVE-2026-160332](https://nvd.nist.gov/vuln/detail/CVE-2026-160332) | High | 7.7 | Dozzle before 11.6.0 fails to validate the Host header, allowing remote attackers to reach the container exec websocket… |
| 2026-12-26 18:19:00 | [CVE-2026-160333](https://nvd.nist.gov/vuln/detail/CVE-2026-160333) | High | 7.2 | Dozzle before 11.6.0 contains a cross-site request forgery vulnerability that allows remote attackers to create webhook… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
