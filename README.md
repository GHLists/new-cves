# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 06:18 UTC

New CVEs published between 2026-12-24 05:18 UTC and 2026-12-24 06:18 UTC.

[Full CSV](data/new-cves-2026-12-24T06-18-49-045783Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 06:18:06 | [CVE-2026-149253](https://nvd.nist.gov/vuln/detail/CVE-2026-149253) | Medium | 5.1 | A vulnerability exists in ASTEMPO SMART plus and in the ポニークリーニング applications for Android and iOS based on it, where c… |
| 2026-12-24 06:18:07 | [CVE-2026-159231](https://nvd.nist.gov/vuln/detail/CVE-2026-159231) | High | 8.7 | Osmocom libosmo-sigtran before 2.3.0 has an osmo_isup_party_parse stack-based buffer overflow. NOTE: ANT-2026-CGDTNDZ9… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
