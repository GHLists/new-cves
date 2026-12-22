# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 08:22 UTC

New CVEs published between 2026-12-22 07:18 UTC and 2026-12-22 08:22 UTC.

[Full CSV](data/new-cves-2026-12-22T08-22-16-125726Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 08:19:01 | [CVE-2026-141131](https://nvd.nist.gov/vuln/detail/CVE-2026-141131) | High | 8.2 | Allocation of Resources Without Limits or Throttling vulnerability in hackney_conn and hackney_altsvc in benoitc hackne… |
| 2026-12-22 08:19:02 | [CVE-2026-147783](https://nvd.nist.gov/vuln/detail/CVE-2026-147783) | High | 8.2 | Improperly Controlled Sequential Memory Allocation vulnerability in hackney_ws in benoitc hackney allows a WebSocket se… |
| 2026-12-22 08:19:03 | [CVE-2026-150083](https://nvd.nist.gov/vuln/detail/CVE-2026-150083) | High | 8.2 | Inefficient Algorithmic Complexity vulnerability in hackney_altsvc in benoitc hackney allows an HTTP server to consume… |
| 2026-12-22 08:19:03 | [CVE-2026-156798](https://nvd.nist.gov/vuln/detail/CVE-2026-156798) | Medium | 6.9 | A vulnerability was identified in GCPAAS DataRoom 3.0.0/3.5.0. This affects the function TokenService.createToken of th… |
| 2026-12-22 08:19:03 | [CVE-2026-156799](https://nvd.nist.gov/vuln/detail/CVE-2026-156799) | Low | 2.1 | A security flaw has been discovered in Anchor CMS up to 0.12.7. This vulnerability affects the function __construct of… |
| 2026-12-22 08:19:03 | [CVE-2026-156800](https://nvd.nist.gov/vuln/detail/CVE-2026-156800) | Low | 2.1 | A weakness has been identified in aitangbao springboot-manager up to afac0f99d9f17f58ae7c2ccafb2fa98fa3302f59. This iss… |
| 2026-12-22 08:19:04 | [CVE-2026-156801](https://nvd.nist.gov/vuln/detail/CVE-2026-156801) | Low | 2.1 | A security vulnerability has been detected in aitangbao springboot-manager up to afac0f99d9f17f58ae7c2ccafb2fa98fa3302f… |
| 2026-12-22 08:19:04 | [CVE-2026-157002](https://nvd.nist.gov/vuln/detail/CVE-2026-157002) | High | 7.6 | Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in xnau webdesign Pa… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
