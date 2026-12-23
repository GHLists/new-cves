# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 02:20 UTC

New CVEs published between 2026-12-23 01:19 UTC and 2026-12-23 02:20 UTC.

[Full CSV](data/new-cves-2026-12-23T02-20-51-728473Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 02:19:13 | [CVE-2026-137310](https://nvd.nist.gov/vuln/detail/CVE-2026-137310) | Medium | 4.3 | The Quiz and Survey Master (QSM) – Quiz Maker & Survey Maker plugin for WordPress is vulnerable to unauthorized access… |
| 2026-12-23 02:19:13 | [CVE-2026-153412](https://nvd.nist.gov/vuln/detail/CVE-2026-153412) | High | 8.7 | Use of hard-coded cryptographic key in ASUS ProArt PA32UCX allows remote users to obtain an HDCP 2.x receiver private k… |
| 2026-12-23 02:19:14 | [CVE-2026-158087](https://nvd.nist.gov/vuln/detail/CVE-2026-158087) | Low | 2.1 | A vulnerability has been found in NASA CryptoLib up to 1.5.2. This issue affects the function sa_create of the file src… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
