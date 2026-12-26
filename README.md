# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 11:20 UTC

New CVEs published between 2026-12-26 10:20 UTC and 2026-12-26 11:20 UTC.

[Full CSV](data/new-cves-2026-12-26T11-20-46-462351Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 11:17:25 | [CVE-2026-105063](https://nvd.nist.gov/vuln/detail/CVE-2026-105063) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in yalla ya! Simple… |
| 2026-12-26 11:17:26 | [CVE-2026-156663](https://nvd.nist.gov/vuln/detail/CVE-2026-156663) | High | 8.7 | Improper Validation of Specified Quantity in Input (CWE-1284) in go-parsesyslog, in rfc5424/rfc5424.go, from 0.3.0 befo… |
| 2026-12-26 11:17:26 | [CVE-2026-157195](https://nvd.nist.gov/vuln/detail/CVE-2026-157195) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Stiofan UsersWP u… |
| 2026-12-26 11:17:26 | [CVE-2026-158522](https://nvd.nist.gov/vuln/detail/CVE-2026-158522) | Medium | 5.3 | Insufficient Verification of Data Authenticity vulnerability in yalla ya! Simple Payment simple-payment allows Manipula… |
| 2026-12-26 11:17:27 | [CVE-2026-159303](https://nvd.nist.gov/vuln/detail/CVE-2026-159303) | Medium | 6.5 | Missing Authorization vulnerability in WEN Solutions WP Travel wp-travel allows Exploiting Incorrectly Configured Acces… |
| 2026-12-26 11:17:27 | [CVE-2026-160075](https://nvd.nist.gov/vuln/detail/CVE-2026-160075) | Medium | 5.5 | A vulnerability was detected in ThinkCMF up to 8.0.1. Affected by this vulnerability is the function userInfo of the fi… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
