# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 06:18 UTC

New CVEs published between 2026-11-30 05:18 UTC and 2026-11-30 06:18 UTC.

[Full CSV](data/new-cves-2026-11-30T06-18-38-554353Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 06:17:22 | [CVE-2026-134923](https://nvd.nist.gov/vuln/detail/CVE-2026-134923) |  |  | Rejected reason: Red Hat Product Security has come to the conclusion that this CVE is not needed. |
| 2026-11-30 06:17:24 | [CVE-2026-138388](https://nvd.nist.gov/vuln/detail/CVE-2026-138388) | Low | 1.9 | A security vulnerability has been detected in matt1398 claude-devtools up to 0.5.0. This impacts the function registerS… |
| 2026-11-30 06:17:25 | [CVE-2026-138389](https://nvd.nist.gov/vuln/detail/CVE-2026-138389) | Medium | 5.5 | A vulnerability was detected in agent0ai agent-zero up to 2.16. Affected is the function requires_auth of the file help… |
| 2026-11-30 06:17:25 | [CVE-2026-138390](https://nvd.nist.gov/vuln/detail/CVE-2026-138390) | Low | 2.0 | A flaw has been found in agent0ai agent-zero up to 2.16. Affected by this vulnerability is the function InfectionChecke… |
| 2026-11-30 06:17:25 | [CVE-2026-138391](https://nvd.nist.gov/vuln/detail/CVE-2026-138391) | Critical | 9.3 | A vulnerability has been found in D-Link DI-8100 16.07.26A1. Affected by this issue is the function httpd_do_recv of th… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
