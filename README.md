# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 18:22 UTC

New CVEs published between 2026-12-24 17:19 UTC and 2026-12-24 18:22 UTC.

[Full CSV](data/new-cves-2026-12-24T18-22-56-059934Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 18:19:06 | [CVE-2026-159272](https://nvd.nist.gov/vuln/detail/CVE-2026-159272) | Medium | 5.5 | A security vulnerability has been detected in bensonarts GalleryCMS 2.0. Impacted is an unknown function of the file ap… |
| 2026-12-24 18:19:06 | [CVE-2026-159548](https://nvd.nist.gov/vuln/detail/CVE-2026-159548) | High | 8.8 | A flaw was found in the OpenShift PTP Operator. When OLMv0 role aggregation is enabled, a user with namespace edit or a… |
| 2026-12-24 18:19:06 | [CVE-2026-159550](https://nvd.nist.gov/vuln/detail/CVE-2026-159550) | Medium | 4.3 | In ProFTPD through 1.3.9g and 1.3.10rc1 through 1.3.10rc7, unbounded recursion occurs: a recursive directory listing (L… |
| 2026-12-24 18:19:06 | [CVE-2026-159551](https://nvd.nist.gov/vuln/detail/CVE-2026-159551) | Medium | 4.3 | In ProFTPD through 1.3.9g and 1.3.10rc1 through 1.3.10rc7, pr_netio_write() (src/netio.c) loops without progress when i… |
| 2026-12-24 18:19:06 | [CVE-2026-159552](https://nvd.nist.gov/vuln/detail/CVE-2026-159552) | High | 7.5 | In ProFTPD through 1.3.9g and 1.3.10rc1 through 1.3.10rc7, unauthenticated clients can cause a service outage related t… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
