# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-17 01:22 UTC

New CVEs published between 2026-12-17 00:18 UTC and 2026-12-17 01:22 UTC.

[Full CSV](data/new-cves-2026-12-17T01-22-14-933Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-17 00:18:46 | [CVE-2026-154417](https://nvd.nist.gov/vuln/detail/CVE-2026-154417) | Low | 2.0 | A security flaw has been discovered in awinogrodzki next-firebase-auth-edge 1.12.0/1.12.1/1.13.0-canary.1. This vulnera… |
| 2026-12-17 01:19:33 | [CVE-2026-154418](https://nvd.nist.gov/vuln/detail/CVE-2026-154418) | Medium | 5.5 | A weakness has been identified in awinogrodzki next-firebase-auth-edge 1.12.0/1.12.1/1.13.0-canary.1. This issue affect… |
| 2026-12-17 01:19:33 | [CVE-2026-154419](https://nvd.nist.gov/vuln/detail/CVE-2026-154419) | Low | 2.1 | A security vulnerability has been detected in vgmstream r2083/r2117/r2168. Impacted is the function init_vgmstream_wbnd… |
| 2026-12-17 01:19:34 | [CVE-2026-154420](https://nvd.nist.gov/vuln/detail/CVE-2026-154420) | Medium | 5.1 | A vulnerability was detected in langgenius dify up to 1.21.0. The affected element is the function check_workspace_memb… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
