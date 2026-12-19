# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-19 06:20 UTC

New CVEs published between 2026-12-19 05:21 UTC and 2026-12-19 06:20 UTC.

[Full CSV](data/new-cves-2026-12-19T06-20-00-03892Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-19 06:07:42 | [CVE-2026-128977](https://nvd.nist.gov/vuln/detail/CVE-2026-128977) | High | 7.8 | Use-after-free in the NXP Vivante/Galcore GPU kernel driver's DRM/Galcore bridge may allow a local low-privileged attac… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
