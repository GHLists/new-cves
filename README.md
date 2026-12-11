# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 06:18 UTC

New CVEs published between 2026-12-11 05:21 UTC and 2026-12-11 06:18 UTC.

[Full CSV](data/new-cves-2026-12-11T06-18-32-377499Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 06:18:11 | [CVE-2026-110929](https://nvd.nist.gov/vuln/detail/CVE-2026-110929) |  |  | Rejected reason: This CVE ID is a duplicate of CVE-2026-106589. Use CVE-2026-106589. |
| 2026-12-11 06:18:11 | [CVE-2026-115254](https://nvd.nist.gov/vuln/detail/CVE-2026-115254) |  |  | The RD Station WordPress plugin through 5.7.4 does not properly restrict access to one of its credential-returning AJAX… |
| 2026-12-11 06:18:11 | [CVE-2026-121845](https://nvd.nist.gov/vuln/detail/CVE-2026-121845) |  |  | The WPForms Pro WordPress plugin before 2.0.5.1, WPForms WordPress plugin before 2.0.5.1 do not check that a post submi… |
| 2026-12-11 06:18:11 | [CVE-2026-121846](https://nvd.nist.gov/vuln/detail/CVE-2026-121846) |  |  | The WPForms Pro WordPress plugin before 2.0.5.1, WPForms WordPress plugin before 2.0.5.1 do not escape the location URL… |
| 2026-12-11 06:18:12 | [CVE-2026-16795](https://nvd.nist.gov/vuln/detail/CVE-2026-16795) | High | 7.5 | The Quiz Maker Business, Developer, and Agency plugins for WordPress is vulnerable to SQL Injection via the 'user_id' p… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
