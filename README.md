# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 00:19 UTC

New CVEs published between 2026-11-28 23:20 UTC and 2026-11-29 00:19 UTC.

[Full CSV](data/new-cves-2026-11-29T00-19-02-279171Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 00:16:57 | [CVE-2026-138092](https://nvd.nist.gov/vuln/detail/CVE-2026-138092) | Medium | 4.8 | A security flaw has been discovered in ggml-org llama.cpp up to 0.8.0. This vulnerability affects the function ggml_rol… |
| 2026-11-29 00:16:58 | [CVE-2026-138093](https://nvd.nist.gov/vuln/detail/CVE-2026-138093) | Medium | 6.9 | A weakness has been identified in alexander-torosh yona-cms up to 0.5.0. This issue affects the function loginAction of… |
| 2026-11-29 00:16:58 | [CVE-2026-138094](https://nvd.nist.gov/vuln/detail/CVE-2026-138094) | Medium | 4.8 | A security vulnerability has been detected in ggml-org llama.cpp up to 0.6.0. Impacted is the function ggml_acc_impl of… |
| 2026-11-29 00:16:58 | [CVE-2026-138096](https://nvd.nist.gov/vuln/detail/CVE-2026-138096) | Medium | 6.9 | A vulnerability has been found in weison-tech yii2-cms up to 1.0.2. This affects an unknown function of the file protec… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
