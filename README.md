# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 12:22 UTC

New CVEs published between 2026-12-27 11:22 UTC and 2026-12-27 12:22 UTC.

[Full CSV](data/new-cves-2026-12-27T12-22-43-008242Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 12:19:13 | [CVE-2026-160171](https://nvd.nist.gov/vuln/detail/CVE-2026-160171) | Low | 2.1 | A weakness has been identified in Open5GS 2.7.7/2.8.0. This affects the function ogs_sbi_bitrate_from_string of the fil… |
| 2026-12-27 12:19:13 | [CVE-2026-160172](https://nvd.nist.gov/vuln/detail/CVE-2026-160172) | Medium | 5.5 | A security vulnerability has been detected in koala-framework up to 5.4. This impacts the function getFileContents of t… |
| 2026-12-27 12:19:13 | [CVE-2026-160173](https://nvd.nist.gov/vuln/detail/CVE-2026-160173) | Low | 2.1 | A vulnerability was detected in koala-framework up to 5.4. Affected is the function __get of the file Kwf/Model/Db/Row.… |
| 2026-12-27 12:19:14 | [CVE-2026-160174](https://nvd.nist.gov/vuln/detail/CVE-2026-160174) | Low | 2.9 | A flaw has been found in D-Link DCS-1100 and DCS-1130L 1.08.8707. Affected by this vulnerability is an unknown function… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
