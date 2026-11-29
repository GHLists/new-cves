# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 15:20 UTC

New CVEs published between 2026-11-29 14:18 UTC and 2026-11-29 15:20 UTC.

[Full CSV](data/new-cves-2026-11-29T15-20-45-672052Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 15:16:56 | [CVE-2026-138278](https://nvd.nist.gov/vuln/detail/CVE-2026-138278) | Critical | 9.3 | A flaw has been found in D-Link DIR-X1860Z 1.0.7.260821.161908. This impacts the function hexString2bin of the file lib… |
| 2026-11-29 15:16:58 | [CVE-2026-138279](https://nvd.nist.gov/vuln/detail/CVE-2026-138279) | Critical | 9.3 | A vulnerability has been found in D-Link DIR-X1860Z 1.0.7.260821.161908. Affected is an unknown function of the file /w… |
| 2026-11-29 15:16:58 | [CVE-2026-138280](https://nvd.nist.gov/vuln/detail/CVE-2026-138280) | Critical | 9.3 | A vulnerability was found in Tenda FH1201 1.2.0.19(946). Affected by this vulnerability is the function authSecurityHan… |
| 2026-11-29 15:16:58 | [CVE-2026-138281](https://nvd.nist.gov/vuln/detail/CVE-2026-138281) | Medium | 5.5 | A vulnerability was determined in Tenda FH1201 1.2.0.19. Affected by this issue is the function authSecurityHandler of… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
