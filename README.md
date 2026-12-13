# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-13 19:19 UTC

New CVEs published between 2026-12-13 18:20 UTC and 2026-12-13 19:19 UTC.

[Full CSV](data/new-cves-2026-12-13T19-19-56-6255Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-13 19:17:52 | [CVE-2026-150742](https://nvd.nist.gov/vuln/detail/CVE-2026-150742) | Low | 2.1 | A vulnerability was identified in Shinobi-Systems Shinobi up to 2.0.0. This impacts an unknown function in the library… |
| 2026-12-13 19:17:52 | [CVE-2026-150743](https://nvd.nist.gov/vuln/detail/CVE-2026-150743) | Medium | 5.3 | A security flaw has been discovered in Artifex MuJS up to 1.3.11. Affected is the function itflatten of the file jsprop… |
| 2026-12-13 19:17:52 | [CVE-2026-150744](https://nvd.nist.gov/vuln/detail/CVE-2026-150744) | Low | 2.0 | A weakness has been identified in verot class.upload.php up to 1.1.2/2.1.6. Affected by this vulnerability is the funct… |
| 2026-12-13 19:17:53 | [CVE-2026-150745](https://nvd.nist.gov/vuln/detail/CVE-2026-150745) | Medium | 5.5 | A security vulnerability has been detected in hua1995116 webchat up to 2.2.0. Affected by this issue is some unknown fu… |
| 2026-12-13 19:17:53 | [CVE-2026-151096](https://nvd.nist.gov/vuln/detail/CVE-2026-151096) | High | 8.7 | MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a CRLF injection vulnerability that allows authenticate… |
| 2026-12-13 19:17:53 | [CVE-2026-151097](https://nvd.nist.gov/vuln/detail/CVE-2026-151097) | High | 8.7 | MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a missing authorization vulnerability in the DID Destin… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
