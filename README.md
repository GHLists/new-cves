# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 02:19 UTC

New CVEs published between 2026-12-27 01:21 UTC and 2026-12-27 02:19 UTC.

[Full CSV](data/new-cves-2026-12-27T02-19-29-083563Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 02:18:47 | [CVE-2026-160137](https://nvd.nist.gov/vuln/detail/CVE-2026-160137) | Medium | 5.5 | A vulnerability has been found in simalexan api-lambda-stripe-charge up to 29589e2196922c2b520a26f3b3b5055d37110e8b. Af… |
| 2026-12-27 02:18:49 | [CVE-2026-160138](https://nvd.nist.gov/vuln/detail/CVE-2026-160138) | Low | 2.1 | A vulnerability was determined in Lightdash up to 3.518.2. This affects the function removeComments of the file package… |
| 2026-12-27 02:18:49 | [CVE-2026-160139](https://nvd.nist.gov/vuln/detail/CVE-2026-160139) | Medium | 5.3 | A vulnerability was identified in Chartbrew up to 6.0.2. This vulnerability affects the function applySqlVariables/proc… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
