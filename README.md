# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 06:19 UTC

New CVEs published between 2026-12-04 05:21 UTC and 2026-12-04 06:19 UTC.

[Full CSV](data/new-cves-2026-12-04T06-19-56-856617Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 06:17:35 | [CVE-2026-132063](https://nvd.nist.gov/vuln/detail/CVE-2026-132063) |  |  | The 2C2P Redirect API for WooCommerce WordPress plugin through 7.0.3 does not stop processing a payment callback whose… |
| 2026-12-04 06:17:36 | [CVE-2026-144510](https://nvd.nist.gov/vuln/detail/CVE-2026-144510) | Medium | 5.5 | A security vulnerability has been detected in Discourse up to 2026.10.1. This affects the function UserCreator.assign_s… |
| 2026-12-04 06:17:37 | [CVE-2026-144511](https://nvd.nist.gov/vuln/detail/CVE-2026-144511) | Low | 2.0 | A vulnerability was detected in Discourse up to 2026.12.0. This impacts the function Create of the file app/controllers… |
| 2026-12-04 06:17:37 | [CVE-2026-144512](https://nvd.nist.gov/vuln/detail/CVE-2026-144512) | Low | 2.0 | A flaw has been found in Discourse up to 2026.9.0. Affected is the function TopicConverter#convert_to_private_message o… |
| 2026-12-04 06:17:37 | [CVE-2026-144734](https://nvd.nist.gov/vuln/detail/CVE-2026-144734) | Medium | 6.9 | The S-HR Human Resource Management System developed by Interinfo has an Insecure Direct Object Reference vulnerability.… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
