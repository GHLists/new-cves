# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-01 19:20 UTC

New CVEs published between 2027-01-01 18:21 UTC and 2027-01-01 19:20 UTC.

[Full CSV](data/new-cves-2027-01-01T19-20-30-555998Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-01 19:17:23 | [CVE-2026-162599](https://nvd.nist.gov/vuln/detail/CVE-2026-162599) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Webful Creations… |
| 2027-01-01 19:17:24 | [CVE-2026-163793](https://nvd.nist.gov/vuln/detail/CVE-2026-163793) | Medium | 5.5 | A vulnerability has been found in kerbart mcp-network-tool up to 34100dc9e139e02bc70b1b11f000dfc48026164b. Affected by… |
| 2027-01-01 19:17:25 | [CVE-2026-163794](https://nvd.nist.gov/vuln/detail/CVE-2026-163794) | Low | 0.9 | A vulnerability was found in GPAC up to 26.07.0. Affected by this issue is the function image_setProperty of the file s… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
