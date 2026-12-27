# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 15:21 UTC

New CVEs published between 2026-12-27 14:20 UTC and 2026-12-27 15:21 UTC.

[Full CSV](data/new-cves-2026-12-27T15-21-21-800555Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 15:18:07 | [CVE-2026-160183](https://nvd.nist.gov/vuln/detail/CVE-2026-160183) | Medium | 5.5 | A vulnerability has been found in StacklokLabs model-context-shell up to 0.0.8. Affected is the function validate_comma… |
| 2026-12-27 15:18:07 | [CVE-2026-160184](https://nvd.nist.gov/vuln/detail/CVE-2026-160184) | High | 7.4 | A vulnerability was found in HestiaCP up to 1.10.5. Affected by this vulnerability is an unknown functionality of the f… |
| 2026-12-27 15:18:08 | [CVE-2026-160185](https://nvd.nist.gov/vuln/detail/CVE-2026-160185) | High | 8.6 | A vulnerability was determined in HestiaCP up to 1.10.5. Affected by this issue is some unknown functionality of the fi… |
| 2026-12-27 15:18:08 | [CVE-2026-160588](https://nvd.nist.gov/vuln/detail/CVE-2026-160588) | Medium | 6.9 | OverblogGraphQLBundle 1.0.0 before 1.11.0 contains an access control vulnerability that allows GraphQL clients to query… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
