# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-25 19:18 UTC

New CVEs published between 2026-12-25 18:18 UTC and 2026-12-25 19:18 UTC.

[Full CSV](data/new-cves-2026-12-25T19-18-45-224845Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-25 18:18:58 | [CVE-2026-159724](https://nvd.nist.gov/vuln/detail/CVE-2026-159724) | Medium | 6.5 | Missing Authorization vulnerability in Groundhogg Groundhogg groundhogg allows Exploiting Incorrectly Configured Access… |
| 2026-12-25 18:18:58 | [CVE-2026-159726](https://nvd.nist.gov/vuln/detail/CVE-2026-159726) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Groundhogg Groundhogg gr… |
| 2026-12-25 18:18:59 | [CVE-2026-160039](https://nvd.nist.gov/vuln/detail/CVE-2026-160039) | High | 8.8 | The HexaCluster pg_dbms_job extension 2.x before 2.2 for PostgreSQL executes jobs under an unintended identity because,… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
