# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 13:18 UTC

New CVEs published between 2026-12-24 12:20 UTC and 2026-12-24 13:18 UTC.

[Full CSV](data/new-cves-2026-12-24T13-18-49-234546Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 13:18:00 | [CVE-2026-133808](https://nvd.nist.gov/vuln/detail/CVE-2026-133808) | High | 7.5 | Dell SupportAssist for Aluminium OS, versions prior to 1.1.0, contain an Use of Hard-coded Cryptographic Key vulnerabil… |
| 2026-12-24 13:18:01 | [CVE-2026-155576](https://nvd.nist.gov/vuln/detail/CVE-2026-155576) | Critical | 9.2 | Joomla Extension - joomcoder.com - Unauthenticated remote code execution through file fields in JoomCCK extension 1.0-6… |
| 2026-12-24 13:18:01 | [CVE-2026-155577](https://nvd.nist.gov/vuln/detail/CVE-2026-155577) | Medium | 5.3 | Joomla Extension - joomcoder.com - Unauthenticated stored XSS in Video field in JoomCCK extension 1.0-6.4.8 - The embed… |
| 2026-12-24 13:18:01 | [CVE-2026-155578](https://nvd.nist.gov/vuln/detail/CVE-2026-155578) | High | 8.3 | Joomla Extension - joomcoder.com - Unauthenticated arbitrary file deletion through Image field in JoomCCK extension 1.0… |
| 2026-12-24 13:18:01 | [CVE-2026-155579](https://nvd.nist.gov/vuln/detail/CVE-2026-155579) | High | 8.7 | Joomla Extension - joomcoder.com - Unauthenticated arbitrary file download through Video field in JoomCCK extension 1.0… |
| 2026-12-24 13:18:01 | [CVE-2026-159265](https://nvd.nist.gov/vuln/detail/CVE-2026-159265) | Medium | 5.1 | A vulnerability was detected in grommunio admin-api up to 1.20. This affects the function fromdict of the file orm/user… |
| 2026-12-24 13:18:02 | [CVE-2026-159388](https://nvd.nist.gov/vuln/detail/CVE-2026-159388) | Medium | 5.3 | Missing Authorization vulnerability in Knit Pay Knit Pay knit-pay allows Exploiting Incorrectly Configured Access Contr… |
| 2026-12-24 13:18:02 | [CVE-2026-159391](https://nvd.nist.gov/vuln/detail/CVE-2026-159391) | Medium | 4.3 | Missing Authorization vulnerability in DevItems Support Genix support-genix-lite allows Exploiting Incorrectly Configur… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
