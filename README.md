# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 22:18 UTC

New CVEs published between 2026-12-03 21:19 UTC and 2026-12-03 22:18 UTC.

[Full CSV](data/new-cves-2026-12-03T22-18-58-129526Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 22:17:18 | [CVE-2025-15261](https://nvd.nist.gov/vuln/detail/CVE-2025-15261) | High | 8.2 | Ladybird before commit 3a9a8e38f85 allows a local HTML document opened with a file URL to read arbitrary files accessib… |
| 2026-12-03 22:17:31 | [CVE-2026-141347](https://nvd.nist.gov/vuln/detail/CVE-2026-141347) | Medium | 6.0 | A deserialization flaw in the BSON object-mapping component of the MongoDB Java Driver allows a type-name value carried… |
| 2026-12-03 22:17:32 | [CVE-2026-144282](https://nvd.nist.gov/vuln/detail/CVE-2026-144282) | High | 7.1 | The MongoDB Spark Connector has an insufficiently protected credentials weakness in its catalog table metadata. When th… |
| 2026-12-03 22:17:32 | [CVE-2026-77300](https://nvd.nist.gov/vuln/detail/CVE-2026-77300) | High | 7.1 | ITFlow provides an IT documentation, ticketing and accounting system for small managed service providers. In versions 2… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
