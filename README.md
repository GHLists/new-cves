# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 13:18 UTC

New CVEs published between 2026-12-27 12:22 UTC and 2026-12-27 13:18 UTC.

[Full CSV](data/new-cves-2026-12-27T13-18-38-859264Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 13:18:01 | [CVE-2026-160175](https://nvd.nist.gov/vuln/detail/CVE-2026-160175) | Medium | 5.5 | A vulnerability has been found in D-Link DCS-6501LH 3.03.02. Affected by this issue is some unknown functionality of th… |
| 2026-12-27 13:18:01 | [CVE-2026-160176](https://nvd.nist.gov/vuln/detail/CVE-2026-160176) | Critical | 9.3 | A vulnerability was found in D-Link DCS-6501LH 3.03.02. This affects the function mydlink_set_hostname of the component… |
| 2026-12-27 13:18:02 | [CVE-2026-160177](https://nvd.nist.gov/vuln/detail/CVE-2026-160177) | Medium | 6.9 | A vulnerability was determined in NASA Trick 25.1.1/25.2.0. This vulnerability affects the function execute_as_slave of… |
| 2026-12-27 13:18:02 | [CVE-2026-160178](https://nvd.nist.gov/vuln/detail/CVE-2026-160178) | Low | 2.1 | A vulnerability was identified in oumi-ai oumi up to 0.10.1. This issue affects the function FSDPModelMerger._load_rank… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
