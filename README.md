# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 01:19 UTC

New CVEs published between 2026-11-29 00:19 UTC and 2026-11-29 01:19 UTC.

[Full CSV](data/new-cves-2026-11-29T01-19-22-817488Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 01:16:57 | [CVE-2026-138097](https://nvd.nist.gov/vuln/detail/CVE-2026-138097) | Medium | 6.9 | A vulnerability was found in weison-tech yii2-cms up to 1.0.2. This impacts the function isActive of the file AccessCon… |
| 2026-11-29 01:16:57 | [CVE-2026-138098](https://nvd.nist.gov/vuln/detail/CVE-2026-138098) | Medium | 6.9 | A vulnerability was determined in weison-tech yii2-cms up to 1.0.2. Affected is an unknown function of the file protect… |
| 2026-11-29 01:16:58 | [CVE-2026-138099](https://nvd.nist.gov/vuln/detail/CVE-2026-138099) | High | 7.7 | A vulnerability was identified in Tenda AC10U 1.18.6. Affected by this vulnerability is the function readUsb of the com… |
| 2026-11-29 01:16:58 | [CVE-2026-138100](https://nvd.nist.gov/vuln/detail/CVE-2026-138100) | Medium | 5.5 | A security flaw has been discovered in MassGen up to 0.1.97. Affected by this issue is the function __init__ of the fil… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
