# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-07 11:18 UTC

New CVEs published between 2026-12-07 10:18 UTC and 2026-12-07 11:18 UTC.

[Full CSV](data/new-cves-2026-12-07T11-18-34-988564Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-07 11:17:32 | [CVE-2026-134132](https://nvd.nist.gov/vuln/detail/CVE-2026-134132) | Medium | 6.8 | Little Snitch for macOS before 6.6 allows a local user without administrator rights to make changes that require admini… |
| 2026-12-07 11:17:32 | [CVE-2026-134133](https://nvd.nist.gov/vuln/detail/CVE-2026-134133) | Medium | 4.8 | Little Snitch for macOS 6.0 before 6.6 allows a local user without administrator rights to turn on or off a rule group… |
| 2026-12-07 11:17:32 | [CVE-2026-134134](https://nvd.nist.gov/vuln/detail/CVE-2026-134134) | Medium | 4.8 | Little Snitch for macOS 6.0 before 6.6 allows a local user without administrator rights to turn all blocklists on or of… |
| 2026-12-07 11:17:33 | [CVE-2026-140848](https://nvd.nist.gov/vuln/detail/CVE-2026-140848) |  |  | On certain Nokia 7750 SR platforms (SR-2s, SR-2se, SR-1x, SR-1se), a sustained flood of control-plane traffic may cause… |
| 2026-12-07 11:17:33 | [CVE-2026-141995](https://nvd.nist.gov/vuln/detail/CVE-2026-141995) | Critical | 9.3 | This vulnerability exists in the eSSL eTimeTrackLite due to insufficient validation and sanitization of user supplied i… |
| 2026-12-07 11:17:33 | [CVE-2026-145882](https://nvd.nist.gov/vuln/detail/CVE-2026-145882) | Medium | 5.5 | A weakness has been identified in Zhouc02 PHP_Library_Management_System up to aa983c2944e9aba29ef6184cd685d6424c4df491.… |
| 2026-12-07 11:17:34 | [CVE-2026-145883](https://nvd.nist.gov/vuln/detail/CVE-2026-145883) | High | 8.6 | A security vulnerability has been detected in Tenda AC8 02.03.01.90_multi. This issue affects some unknown processing o… |
| 2026-12-07 11:17:34 | [CVE-2026-145884](https://nvd.nist.gov/vuln/detail/CVE-2026-145884) | Medium | 5.3 | A vulnerability was detected in samanhappy MCPHub up to 1.0.45. Impacted is the function createTransportFromConfig of t… |
| 2026-12-07 11:17:34 | [CVE-2026-145885](https://nvd.nist.gov/vuln/detail/CVE-2026-145885) | Medium | 5.3 | A flaw has been found in chrisvel tududi up to 1.5.0. The affected element is the function fetchTasksDueToday/fetchOver… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
