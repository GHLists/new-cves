# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 21:18 UTC

New CVEs published between 2026-12-26 20:20 UTC and 2026-12-26 21:18 UTC.

[Full CSV](data/new-cves-2026-12-26T21-18-59-331852Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 21:18:30 | [CVE-2026-160385](https://nvd.nist.gov/vuln/detail/CVE-2026-160385) | Medium | 6.9 | Pandora's 7z archive extractor (pandora/workers/extractor.py, _extract_7z method) did not validate whether archive memb… |
| 2026-12-26 21:18:31 | [CVE-2026-160386](https://nvd.nist.gov/vuln/detail/CVE-2026-160386) | Medium | 6.3 | Pandora generates document previews by converting Office files to PDF through unoserver, which drives a headless LibreO… |
| 2026-12-26 21:18:31 | [CVE-2026-160387](https://nvd.nist.gov/vuln/detail/CVE-2026-160387) | Medium | 6.9 | The Pandora web application's analysis page constructs URLs using a 'seed' value that is interpolated directly into URL… |
| 2026-12-26 21:18:31 | [CVE-2026-160389](https://nvd.nist.gov/vuln/detail/CVE-2026-160389) | Medium | 6.9 | The Lookyloo web application's generic API endpoints for querying capture occurrences (body hash, favicon, IP, URL, and… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
