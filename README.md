# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 06:18 UTC

New CVEs published between 2026-12-31 05:20 UTC and 2026-12-31 06:18 UTC.

[Full CSV](data/new-cves-2026-12-31T06-18-33-9257Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-31 06:18:15 | [CVE-2026-154266](https://nvd.nist.gov/vuln/detail/CVE-2026-154266) | High | 7.5 | A flaw was found in the rsyslog imdtls input module. When a DTLS peer closed its session, imdtls could keep the session… |
| 2026-12-31 06:18:16 | [CVE-2026-162343](https://nvd.nist.gov/vuln/detail/CVE-2026-162343) | Medium | 4.3 | A flaw was found in the rsyslog imdtls input module. When client certificate authentication is enabled (tls.authMode na… |
| 2026-12-31 06:18:17 | [CVE-2026-162633](https://nvd.nist.gov/vuln/detail/CVE-2026-162633) | Medium | 5.5 | A vulnerability was identified in WKJay DLT645 0.1. This vulnerability affects the function dlt645_2007_parsing_data of… |
| 2026-12-31 06:18:17 | [CVE-2026-162634](https://nvd.nist.gov/vuln/detail/CVE-2026-162634) | Medium | 6.9 | A security flaw has been discovered in vbenjs vue-vben-admin up to 5.7.0. This issue affects the function defineApplica… |
| 2026-12-31 06:18:18 | [CVE-2026-162635](https://nvd.nist.gov/vuln/detail/CVE-2026-162635) | Critical | 9.3 | A weakness has been identified in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f9… |
| 2026-12-31 06:18:18 | [CVE-2026-162637](https://nvd.nist.gov/vuln/detail/CVE-2026-162637) | Low | 2.1 | A vulnerability has been found in mem0 mem0ai 2.2.1. This impacts the function get_memory/update_memory/delete_memory o… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
