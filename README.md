# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 05:21 UTC

New CVEs published between 2026-12-11 04:21 UTC and 2026-12-11 05:21 UTC.

[Full CSV](data/new-cves-2026-12-11T05-21-01-08458Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 05:18:13 | [CVE-2026-150049](https://nvd.nist.gov/vuln/detail/CVE-2026-150049) | Medium | 6.9 | express-restify-mongoose before 8.0.0 allows disclosure of possibly sensitive information because its default onError m… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
