# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-07 01:18 UTC

New CVEs published between 2026-12-07 00:20 UTC and 2026-12-07 01:18 UTC.

[Full CSV](data/new-cves-2026-12-07T01-18-59-46881Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-07 01:17:31 | [CVE-2026-145769](https://nvd.nist.gov/vuln/detail/CVE-2026-145769) | Critical | 9.3 | A vulnerability was determined in Edimax BR-6288ACL up to 1.12. The impacted element is an unknown function of the file… |
| 2026-12-07 01:17:31 | [CVE-2026-145770](https://nvd.nist.gov/vuln/detail/CVE-2026-145770) | Critical | 9.3 | A vulnerability was identified in Edimax BR-6288ACL 1.12. This affects the function formWlbasic of the file /goform/for… |
| 2026-12-07 01:17:31 | [CVE-2026-145771](https://nvd.nist.gov/vuln/detail/CVE-2026-145771) | Critical | 9.3 | A security flaw has been discovered in Edimax BR-6288ACL up to 1.12. This impacts the function wlgetHiddenSSIDinfo5g of… |
| 2026-12-07 01:17:32 | [CVE-2026-145772](https://nvd.nist.gov/vuln/detail/CVE-2026-145772) | Low | 2.1 | A weakness has been identified in elunez eladmin up to 2.7. Affected is the function getAdminFilePath/getFrontFilePath… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
