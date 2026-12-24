# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 19:18 UTC

New CVEs published between 2026-12-24 18:22 UTC and 2026-12-24 19:18 UTC.

[Full CSV](data/new-cves-2026-12-24T19-18-46-333686Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 19:18:24 | [CVE-2026-159273](https://nvd.nist.gov/vuln/detail/CVE-2026-159273) | Medium | 5.5 | A vulnerability was detected in Lwl-Erp Jj-Erp up to 486b0f7d5359c213d702eedb0f2d11f954d6d396. The affected element is… |
| 2026-12-24 19:18:25 | [CVE-2026-159274](https://nvd.nist.gov/vuln/detail/CVE-2026-159274) | Medium | 5.5 | A flaw has been found in alldatacenter alldata up to 0.7.1. The impacted element is the function getColumnsByQuerySql/g… |
| 2026-12-24 19:18:31 | [CVE-2026-159597](https://nvd.nist.gov/vuln/detail/CVE-2026-159597) | Medium | 5.3 | A missing authorization check in the agent monitoring data ingestion component of MongoDB Ops Manager allows a party ho… |
| 2026-12-24 19:18:31 | [CVE-2026-159599](https://nvd.nist.gov/vuln/detail/CVE-2026-159599) | High | 7.1 | Ops Manager's webhook alert templating does not limit the CPU time, iterations, or output a user-supplied notification… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
