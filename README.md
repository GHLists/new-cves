# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-07 00:20 UTC

New CVEs published between 2026-12-06 23:19 UTC and 2026-12-07 00:20 UTC.

[Full CSV](data/new-cves-2026-12-07T00-20-21-937492Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-07 00:18:33 | [CVE-2026-144700](https://nvd.nist.gov/vuln/detail/CVE-2026-144700) | High | 8.3 | In affected versions of Octopus Server, insufficient validation of login usernames when Active Directory authentication… |
| 2026-12-07 00:18:33 | [CVE-2026-145763](https://nvd.nist.gov/vuln/detail/CVE-2026-145763) | Low | 2.1 | A vulnerability was determined in osTicket up to 1.17.8/1.18.4. This affects the function CsvExporter::escape of the fi… |
| 2026-12-07 00:18:34 | [CVE-2026-145766](https://nvd.nist.gov/vuln/detail/CVE-2026-145766) | Low | 2.1 | A flaw has been found in jobic10 student-management-using-django up to 066dcaeffc52fe52e9279d93e2a00c15909544ae. This i… |
| 2026-12-07 00:18:34 | [CVE-2026-145767](https://nvd.nist.gov/vuln/detail/CVE-2026-145767) | Critical | 9.3 | A vulnerability has been found in Edimax BR-6288ACL 1.12. Impacted is the function formAccept of the file /goform/formA… |
| 2026-12-07 00:18:34 | [CVE-2026-145768](https://nvd.nist.gov/vuln/detail/CVE-2026-145768) | Critical | 9.3 | A vulnerability was found in Edimax BR-6288ACL 1.12. The affected element is an unknown function of the file /goform/fo… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
