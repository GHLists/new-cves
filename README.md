# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 14:21 UTC

New CVEs published between 2026-12-01 13:19 UTC and 2026-12-01 14:21 UTC.

[Full CSV](data/new-cves-2026-12-01T14-21-41-362141Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 14:18:04 | [CVE-2026-100961](https://nvd.nist.gov/vuln/detail/CVE-2026-100961) | High | 7.8 | NVIDIA NVTabular contains a vulnerability where a remote attacker could cause deserialization of untrusted data. A succ… |
| 2026-12-01 14:18:06 | [CVE-2026-103652](https://nvd.nist.gov/vuln/detail/CVE-2026-103652) | Medium | 6.5 | Improper neutralization of special elements used in an LDAP query ('LDAP injection') vulnerability in HAVELSAN A.Ş. Lim… |
| 2026-12-01 14:18:06 | [CVE-2026-115719](https://nvd.nist.gov/vuln/detail/CVE-2026-115719) | Medium | 5.4 | Missing Authorization vulnerability in HAVELSAN A.Ş. Liman MYS allows Accessing Functionality Not Properly Constrained… |
| 2026-12-01 14:18:11 | [CVE-2026-136998](https://nvd.nist.gov/vuln/detail/CVE-2026-136998) | Medium | 5.6 | Docker Sandboxes versions since 0.43.0, before 0.55.0 recorded approved credential destinations but did not enforce the… |
| 2026-12-01 14:18:21 | [CVE-2026-140586](https://nvd.nist.gov/vuln/detail/CVE-2026-140586) | Medium | 5.5 | A security vulnerability has been detected in Anurag-cod4fun Voting-System up to 108a732dc07f5c8366419a0612fc7d6476ea5c… |
| 2026-12-01 14:18:22 | [CVE-2026-140587](https://nvd.nist.gov/vuln/detail/CVE-2026-140587) | Medium | 5.5 | A vulnerability was detected in SourceCodester Drug Recommendation System 1.0. The impacted element is an unknown funct… |
| 2026-12-01 14:18:22 | [CVE-2026-140588](https://nvd.nist.gov/vuln/detail/CVE-2026-140588) | Low | 2.1 | A flaw has been found in Kinkando Dormitory-Management-System fec1a4d56880483124294772e42369cb319ae99b/4a1e43cc62ec46d9… |
| 2026-12-01 14:18:23 | [CVE-2026-88911](https://nvd.nist.gov/vuln/detail/CVE-2026-88911) | High | 7.8 | A maliciously crafted F3D file containing a malformed Softimage PIC decal texture, when opened in the Autodesk Fusion d… |
| 2026-12-01 14:18:23 | [CVE-2026-88913](https://nvd.nist.gov/vuln/detail/CVE-2026-88913) | High | 7.8 | A maliciously crafted F3D file, when opened in the Autodesk Fusion desktop application and processed during B-rep geome… |
| 2026-12-01 14:18:23 | [CVE-2026-97403](https://nvd.nist.gov/vuln/detail/CVE-2026-97403) | Medium | 6.5 | Missing Authorization vulnerability in HAVELSAN A.Ş. Liman MYS allows Accessing Functionality Not Properly Constrained… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
