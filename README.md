# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-13 22:19 UTC

New CVEs published between 2026-12-13 21:18 UTC and 2026-12-13 22:19 UTC.

[Full CSV](data/new-cves-2026-12-13T22-19-57-499569Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-13 22:17:43 | [CVE-2026-150755](https://nvd.nist.gov/vuln/detail/CVE-2026-150755) | Medium | 5.5 | A vulnerability was detected in aligungr UERANSIM 3.3.0/3.4.0. Affected by this vulnerability is the function extractSl… |
| 2026-12-13 22:17:43 | [CVE-2026-150756](https://nvd.nist.gov/vuln/detail/CVE-2026-150756) | Medium | 6.9 | A flaw has been found in ggml-org whisper.cpp up to 1.9.6. Affected by this issue is the function whisper_encode_intern… |
| 2026-12-13 22:17:43 | [CVE-2026-150757](https://nvd.nist.gov/vuln/detail/CVE-2026-150757) | Low | 2.1 | A vulnerability has been found in Ali Irani Auto Upload Images up to 3.4.1. This affects the function isHostSafe of the… |
| 2026-12-13 22:17:43 | [CVE-2026-150767](https://nvd.nist.gov/vuln/detail/CVE-2026-150767) | Medium | 5.5 | A vulnerability was found in C4illin ConvertX up to 0.20.0. This vulnerability affects unknown code of the file src/ser… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
