# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 10:20 UTC

New CVEs published between 2026-11-30 09:18 UTC and 2026-11-30 10:20 UTC.

[Full CSV](data/new-cves-2026-11-30T10-20-39-428823Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 10:16:44 | [CVE-2025-27758](https://nvd.nist.gov/vuln/detail/CVE-2025-27758) |  |  | An improper access control vulnerability was discovered in Nokia BMC versions earlier than R14.0. Successful exploitati… |
| 2026-11-30 10:16:46 | [CVE-2026-127054](https://nvd.nist.gov/vuln/detail/CVE-2026-127054) | High | 7.2 | XML external entity injection (XXE) in the parser for requests to a REST interface. During testing with an authenticate… |
| 2026-11-30 10:16:46 | [CVE-2026-136005](https://nvd.nist.gov/vuln/detail/CVE-2026-136005) | Medium | 5.3 | Missing Authorization vulnerability in theMarketer theMarketer themarketer allows Exploiting Incorrectly Configured Acc… |
| 2026-11-30 10:16:46 | [CVE-2026-136042](https://nvd.nist.gov/vuln/detail/CVE-2026-136042) | Medium | 4.3 | Missing Authorization vulnerability in Haptiq picu picu allows Exploiting Incorrectly Configured Access Control Securit… |
| 2026-11-30 10:16:46 | [CVE-2026-138410](https://nvd.nist.gov/vuln/detail/CVE-2026-138410) | Low | 2.1 | A weakness has been identified in BookStackApp BookStack up to 26.09.1. This impacts the function restrictEntityRelatio… |
| 2026-11-30 10:16:47 | [CVE-2026-138412](https://nvd.nist.gov/vuln/detail/CVE-2026-138412) | Medium | 5.5 | A security vulnerability has been detected in 0957822 reserve-system ad5e485ad450fdf51485ff4753fbd63e40699152. Affected… |
| 2026-11-30 10:16:47 | [CVE-2026-138413](https://nvd.nist.gov/vuln/detail/CVE-2026-138413) | Low | 1.9 | A vulnerability was detected in DarkMatter-999 college-management-system up to ad939821801b51a27cbcf7cf105c1346b62bbd2e… |
| 2026-11-30 10:16:47 | [CVE-2026-81056](https://nvd.nist.gov/vuln/detail/CVE-2026-81056) | Medium | 5.5 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Insertion of Sensitive Informa… |
| 2026-11-30 10:16:47 | [CVE-2026-81057](https://nvd.nist.gov/vuln/detail/CVE-2026-81057) | High | 7.8 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Privilege Management… |
| 2026-11-30 10:16:48 | [CVE-2026-81058](https://nvd.nist.gov/vuln/detail/CVE-2026-81058) | Medium | 5.5 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Restriction of XML Ex… |
| 2026-11-30 10:16:48 | [CVE-2026-81059](https://nvd.nist.gov/vuln/detail/CVE-2026-81059) | Low | 3.3 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Insertion of Sensitive Informa… |
| 2026-11-30 10:16:48 | [CVE-2026-81060](https://nvd.nist.gov/vuln/detail/CVE-2026-81060) | High | 7.8 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Limitation of a Pathn… |
| 2026-11-30 10:16:48 | [CVE-2026-81061](https://nvd.nist.gov/vuln/detail/CVE-2026-81061) | Medium | 4.0 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Crit… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
