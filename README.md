# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 04:19 UTC

New CVEs published between 2026-11-29 03:21 UTC and 2026-11-29 04:19 UTC.

[Full CSV](data/new-cves-2026-11-29T04-19-45-830936Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 04:17:09 | [CVE-2026-138109](https://nvd.nist.gov/vuln/detail/CVE-2026-138109) | Medium | 5.5 | A security flaw has been discovered in davenardella snap7 up to 1.4.3. Affected is the function TS7Worker::PerformFunct… |
| 2026-11-29 04:17:10 | [CVE-2026-138110](https://nvd.nist.gov/vuln/detail/CVE-2026-138110) | Low | 1.9 | A weakness has been identified in VXControl PentAGI up to 2.2.0. Affected by this vulnerability is the function parseSa… |
| 2026-11-29 04:17:10 | [CVE-2026-138111](https://nvd.nist.gov/vuln/detail/CVE-2026-138111) | Medium | 5.5 | A security vulnerability has been detected in Armur-Ai Pentest-Swarm-AI up to 0.3.7. Affected by this issue is the func… |
| 2026-11-29 04:17:10 | [CVE-2026-138112](https://nvd.nist.gov/vuln/detail/CVE-2026-138112) | Medium | 5.5 | A vulnerability was detected in metadist synaplan up to 5.6.6. This affects the function createApiKey of the file backe… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
