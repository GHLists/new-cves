# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-25 04:19 UTC

New CVEs published between 2026-12-25 03:21 UTC and 2026-12-25 04:19 UTC.

[Full CSV](data/new-cves-2026-12-25T04-19-27-414152Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-25 04:18:08 | [CVE-2026-157056](https://nvd.nist.gov/vuln/detail/CVE-2026-157056) | High | 7.1 | JPKI利用者ソフト for Android provided by Japan Agency for Local Authority Information Systems contains a permissive list of a… |
| 2026-12-25 04:18:09 | [CVE-2026-159349](https://nvd.nist.gov/vuln/detail/CVE-2026-159349) | Medium | 5.5 | A vulnerability was determined in ianare ExifRead 3.5.1. The impacted element is the function extract_jpeg_thumbnail of… |
| 2026-12-25 04:18:09 | [CVE-2026-159350](https://nvd.nist.gov/vuln/detail/CVE-2026-159350) | Medium | 5.5 | A vulnerability was identified in ImageCMS up to 4.12.1. This affects an unknown function of the file application/third… |
| 2026-12-25 04:18:09 | [CVE-2026-159351](https://nvd.nist.gov/vuln/detail/CVE-2026-159351) | Medium | 5.5 | A security flaw has been discovered in Open5GS up to 2.8.0. This impacts the function smf_5gc_n4_handle_session_deletio… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
