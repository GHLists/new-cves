# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 16:19 UTC

New CVEs published between 2026-12-22 15:18 UTC and 2026-12-22 16:19 UTC.

[Full CSV](data/new-cves-2026-12-22T16-19-34-250673Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 15:18:49 | [CVE-2026-157879](https://nvd.nist.gov/vuln/detail/CVE-2026-157879) | High | 7.5 | openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, accepts any positive rowspan value on a tabl… |
| 2026-12-22 15:18:49 | [CVE-2026-157880](https://nvd.nist.gov/vuln/detail/CVE-2026-157880) | High | 7.5 | openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, repeats the value of the CSS leader() functi… |
| 2026-12-22 15:18:49 | [CVE-2026-157881](https://nvd.nist.gov/vuln/detail/CVE-2026-157881) | High | 7.5 | openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, positions every nested inline box twice when… |
| 2026-12-22 15:18:52 | [CVE-2026-76204](https://nvd.nist.gov/vuln/detail/CVE-2026-76204) | Medium | 5.4 | Cato Networks SDP Client for Linux before 6.0 allows a local authenticated user with low privileges to gain root privil… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
