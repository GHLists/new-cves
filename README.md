# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-30 11:21 UTC

New CVEs published between 2026-12-30 10:21 UTC and 2026-12-30 11:21 UTC.

[Full CSV](data/new-cves-2026-12-30T11-21-20-325571Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-30 11:18:01 | [CVE-2026-156502](https://nvd.nist.gov/vuln/detail/CVE-2026-156502) | Critical | 9.2 | ZKTeco DL-852Q28B-LP camera is vulnerable to Path Traversal in the file-read function. An unauthenticated attacker can… |
| 2026-12-30 11:18:02 | [CVE-2026-162124](https://nvd.nist.gov/vuln/detail/CVE-2026-162124) | Critical | 9.3 | A flaw has been found in Universidad de Chile SUCHAI Flight Software up to 3.0.0.rc-2. Affected is the function tm_merg… |
| 2026-12-30 11:18:02 | [CVE-2026-162125](https://nvd.nist.gov/vuln/detail/CVE-2026-162125) | Low | 2.1 | A vulnerability has been found in Scada-LTS 2.7.8.1/2.8.0. Affected by this vulnerability is the function configureInbo… |
| 2026-12-30 11:18:03 | [CVE-2026-162126](https://nvd.nist.gov/vuln/detail/CVE-2026-162126) | Low | 2.1 | A vulnerability was found in Scada-LTS 2.7.1.1/2.7.2/2.7.5.2/2.7.8.1/2.8.0. Affected by this issue is the function save… |
| 2026-12-30 11:18:03 | [CVE-2026-162127](https://nvd.nist.gov/vuln/detail/CVE-2026-162127) | Low | 2.1 | A vulnerability was determined in Scada-LTS 2.7.8.1/2.8.0. This affects the function notifyWatchdog of the file src/org… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
