# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 01:21 UTC

New CVEs published between 2026-12-27 00:20 UTC and 2026-12-27 01:21 UTC.

[Full CSV](data/new-cves-2026-12-27T01-21-08-64594Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 01:18:00 | [CVE-2026-138229](https://nvd.nist.gov/vuln/detail/CVE-2026-138229) | Medium | 6.3 | The RapidChat plugin for WordPress is vulnerable to information disclosure due to the `rapidchat_guest_conversations()`… |
| 2026-12-27 01:18:01 | [CVE-2026-160134](https://nvd.nist.gov/vuln/detail/CVE-2026-160134) | Medium | 5.5 | A vulnerability was detected in simalexan api-lambda-get-one-dynamodb up to 7e3f4f854019ad731a5d0956075054b39653a944. T… |
| 2026-12-27 01:18:01 | [CVE-2026-160135](https://nvd.nist.gov/vuln/detail/CVE-2026-160135) | Low | 2.1 | A flaw has been found in Flowable flowable-app-rest up to 8.0.0. Affected is the function buildQueryByUserId of the fil… |
| 2026-12-27 01:18:01 | [CVE-2026-160136](https://nvd.nist.gov/vuln/detail/CVE-2026-160136) | Medium | 5.5 | A vulnerability was found in heshengtao super-agent-party up to 0.4.3. Affected by this issue is some unknown functiona… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
