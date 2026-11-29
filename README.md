# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 18:18 UTC

New CVEs published between 2026-11-29 17:20 UTC and 2026-11-29 18:18 UTC.

[Full CSV](data/new-cves-2026-11-29T18-18-42-126183Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 18:17:07 | [CVE-2026-138290](https://nvd.nist.gov/vuln/detail/CVE-2026-138290) | Critical | 9.3 | A vulnerability was determined in D-Link DSL-2640B 3.0.6.0.41. Affected is the function scoutflt/scinflt of the compone… |
| 2026-11-29 18:17:08 | [CVE-2026-138291](https://nvd.nist.gov/vuln/detail/CVE-2026-138291) | Low | 1.9 | A vulnerability was identified in Droidrun Mobilerun up to 0.7.4. Affected by this vulnerability is the function handle… |
| 2026-11-29 18:17:08 | [CVE-2026-138292](https://nvd.nist.gov/vuln/detail/CVE-2026-138292) | Low | 1.8 | A security flaw has been discovered in Droidrun Mobilerun up to 0.7.4. Affected by this issue is the function Load of t… |
| 2026-11-29 18:17:08 | [CVE-2026-138408](https://nvd.nist.gov/vuln/detail/CVE-2026-138408) | High | 7.7 | In Forgejo before 15.0.12 and 16.x and 17.x before 17.0.2, email_verified can be spoofed, sometimes leading to account… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
