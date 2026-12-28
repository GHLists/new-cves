# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 02:18 UTC

New CVEs published between 2026-12-28 01:18 UTC and 2026-12-28 02:18 UTC.

[Full CSV](data/new-cves-2026-12-28T02-18-39-676616Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 01:18:34 | [CVE-2026-160468](https://nvd.nist.gov/vuln/detail/CVE-2026-160468) | Medium | 5.3 | A flaw has been found in dgtlmoon changedetection.io up to 0.71.3. This impacts the function _html_text of the file cha… |
| 2026-12-28 01:18:35 | [CVE-2026-160469](https://nvd.nist.gov/vuln/detail/CVE-2026-160469) | Low | 2.1 | A vulnerability has been found in doramart DoraCMS up to 1.1.1. Affected is the function fileDel of the file routes/adm… |
| 2026-12-28 01:18:35 | [CVE-2026-93906](https://nvd.nist.gov/vuln/detail/CVE-2026-93906) | High | 8.1 | An unbound SQL query in XWiki Task Manager Application before 3.11.0 allows remote attackers to slow down the instance… |
| 2026-12-28 01:18:35 | [CVE-2026-93910](https://nvd.nist.gov/vuln/detail/CVE-2026-93910) | Medium | 5.4 | In XWiki Task Manager Application before 3.11.0, lack of CSRF checking may allow a third-party website to trick a conne… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
