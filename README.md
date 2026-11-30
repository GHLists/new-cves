# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 02:21 UTC

New CVEs published between 2026-11-30 01:20 UTC and 2026-11-30 02:21 UTC.

[Full CSV](data/new-cves-2026-11-30T02-21-27-449835Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 02:17:48 | [CVE-2026-131924](https://nvd.nist.gov/vuln/detail/CVE-2026-131924) | Medium | 6.1 | LiteSpeed Web Server (LSWS) before 6.3.7 build 10 allows a shared-hosting tenant to execute code under a specific unint… |
| 2026-11-30 02:17:48 | [CVE-2026-138356](https://nvd.nist.gov/vuln/detail/CVE-2026-138356) | High | 8.5 | A vulnerability was found in D-Link DMS-3130 and DXS-3130 1.20.P006. Affected is an unknown function of the file applic… |
| 2026-11-30 02:17:48 | [CVE-2026-138357](https://nvd.nist.gov/vuln/detail/CVE-2026-138357) | High | 8.6 | A vulnerability was determined in D-Link DMS-3130 and DXS-3130 1.20.P006. Affected by this vulnerability is an unknown… |
| 2026-11-30 02:17:49 | [CVE-2026-138358](https://nvd.nist.gov/vuln/detail/CVE-2026-138358) | High | 8.6 | A vulnerability was identified in D-Link DMS-3130 and DXS-3130 1.20.P006. Affected by this issue is the function http_i… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
