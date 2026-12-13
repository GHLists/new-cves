# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-13 12:18 UTC

New CVEs published between 2026-12-13 11:20 UTC and 2026-12-13 12:18 UTC.

[Full CSV](data/new-cves-2026-12-13T12-18-31-235053Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-13 12:17:52 | [CVE-2026-150694](https://nvd.nist.gov/vuln/detail/CVE-2026-150694) | Low | 2.1 | A vulnerability was found in LibRaw up to 0.21.4/0.22.3. The affected element is the function crxParseImageHeader of th… |
| 2026-12-13 12:17:53 | [CVE-2026-150695](https://nvd.nist.gov/vuln/detail/CVE-2026-150695) | Low | 1.9 | A vulnerability was determined in plougher squashfs-tools up to 4.7.5. The impacted element is the function follow_extr… |
| 2026-12-13 12:17:54 | [CVE-2026-150696](https://nvd.nist.gov/vuln/detail/CVE-2026-150696) | Low | 2.1 | A vulnerability was identified in SourceCodester Secured E-Voting System 1.0. This affects an unknown function of the f… |
| 2026-12-13 12:17:54 | [CVE-2026-150697](https://nvd.nist.gov/vuln/detail/CVE-2026-150697) | Low | 2.0 | A security flaw has been discovered in SourceCodester Barangay Resident Profiling and Information Management System 1.0… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
