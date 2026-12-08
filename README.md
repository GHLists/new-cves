# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-08 00:21 UTC

New CVEs published between 2026-12-07 23:21 UTC and 2026-12-08 00:21 UTC.

[Full CSV](data/new-cves-2026-12-08T00-21-50-558861Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-08 00:18:29 | [CVE-2026-146691](https://nvd.nist.gov/vuln/detail/CVE-2026-146691) | Medium | 5.5 | A vulnerability was found in eosphoros-ai DB-GPT up to 0.8.3. This affects the function table_simple_info of the file p… |
| 2026-12-08 00:18:29 | [CVE-2026-146692](https://nvd.nist.gov/vuln/detail/CVE-2026-146692) | Medium | 5.5 | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.2. This impacts the function list_tasks of the file pac… |
| 2026-12-08 00:18:29 | [CVE-2026-146694](https://nvd.nist.gov/vuln/detail/CVE-2026-146694) | Low | 2.1 | A vulnerability was identified in TedLiangHK/dushan1980 JQP-Admin up to 6b028c92b4a13501aea1052bf558bafccf0410ad. Affec… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
