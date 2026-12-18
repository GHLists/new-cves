# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 07:18 UTC

New CVEs published between 2026-12-18 06:18 UTC and 2026-12-18 07:18 UTC.

[Full CSV](data/new-cves-2026-12-18T07-18-45-312952Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-18 07:17:45 | [CVE-2026-105075](https://nvd.nist.gov/vuln/detail/CVE-2026-105075) | High | 8.5 | Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Webnus Inc. Moder… |
| 2026-12-18 07:17:47 | [CVE-2026-155213](https://nvd.nist.gov/vuln/detail/CVE-2026-155213) | Medium | 5.5 | A vulnerability was detected in DarkMatter-999 college-management-system up to ad939821801b51a27cbcf7cf105c1346b62bbd2e… |
| 2026-12-18 07:17:48 | [CVE-2026-155214](https://nvd.nist.gov/vuln/detail/CVE-2026-155214) | Low | 1.9 | A vulnerability was identified in deepseek-ai deepseek-harness up to 0.3.0-rc.3. This affects an unknown part of the fi… |
| 2026-12-18 07:17:48 | [CVE-2026-155216](https://nvd.nist.gov/vuln/detail/CVE-2026-155216) | Low | 2.1 | A weakness has been identified in itsourcecode Ticket Reservation System 1.0. The impacted element is an unknown functi… |
| 2026-12-18 07:17:49 | [CVE-2026-155217](https://nvd.nist.gov/vuln/detail/CVE-2026-155217) | Critical | 9.3 | A security vulnerability has been detected in Tenda HG9 and HG10 3.3.0-250113. This affects the function generic_ate of… |
| 2026-12-18 07:17:49 | [CVE-2026-95802](https://nvd.nist.gov/vuln/detail/CVE-2026-95802) | High | 8.1 | A buffer overflow vulnerability in HPE NonStop SQL/MP Comp Agent T0246 could cause a man-in-the-middle attack. |
| 2026-12-18 07:17:50 | [CVE-2026-95803](https://nvd.nist.gov/vuln/detail/CVE-2026-95803) | High | 8.1 | A heap-based buffer overflow vulnerability in HPE NonStop SQL Compiler Agent on Windows may cause a man-in-the-middle a… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
