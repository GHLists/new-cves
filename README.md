# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-21 20:18 UTC

New CVEs published between 2026-12-21 19:21 UTC and 2026-12-21 20:18 UTC.

[Full CSV](data/new-cves-2026-12-21T20-18-46-699384Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-21 20:18:32 | [CVE-2026-146848](https://nvd.nist.gov/vuln/detail/CVE-2026-146848) | Medium | 5.3 | Anchore Enterprise 6.0.0 before 6.4.0 contains a server-side request forgery vulnerability that allows authenticated us… |
| 2026-12-21 20:18:32 | [CVE-2026-146849](https://nvd.nist.gov/vuln/detail/CVE-2026-146849) | High | 8.7 | Anchore Enterprise before 6.4.0 contains an OS command injection vulnerability in the catalog service that fails to val… |
| 2026-12-21 20:18:33 | [CVE-2026-155803](https://nvd.nist.gov/vuln/detail/CVE-2026-155803) | High | 8.4 | Improper neutralization of special elements used in a template engine in the web application deployment tool in AWS Ser… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
