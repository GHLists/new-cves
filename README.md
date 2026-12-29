# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 11:18 UTC

New CVEs published between 2026-12-29 10:21 UTC and 2026-12-29 11:18 UTC.

[Full CSV](data/new-cves-2026-12-29T11-18-42-193257Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 11:17:30 | [CVE-2026-160358](https://nvd.nist.gov/vuln/detail/CVE-2026-160358) | Medium | 5.1 | Joomla Extension - phoca.cz - Open redirect in the wishlist watchdog task in Phoca Cart extension 4.0.12-4.0.13, 5.0.1-… |
| 2026-12-29 11:17:31 | [CVE-2026-161494](https://nvd.nist.gov/vuln/detail/CVE-2026-161494) | High | 7.7 | The XWiki OpenID Connect extension provides various tools to use the OAuth2 and OpenID Connect protocols in XWiki. It i… |
| 2026-12-29 11:17:31 | [CVE-2026-161496](https://nvd.nist.gov/vuln/detail/CVE-2026-161496) | High | 8.6 | The XWiki Blog Application allows creating and managing blogs in XWiki. It is not bundled with XWiki Standard by defaul… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
