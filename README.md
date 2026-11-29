# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 11:21 UTC

New CVEs published between 2026-11-29 10:18 UTC and 2026-11-29 11:21 UTC.

[Full CSV](data/new-cves-2026-11-29T11-21-11-419195Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 11:16:57 | [CVE-2026-138215](https://nvd.nist.gov/vuln/detail/CVE-2026-138215) | Low | 2.1 | A vulnerability was detected in OSGeo libgeotiff up to 1.7.4. Affected by this issue is the function GTIFProj4ToLatLong… |
| 2026-11-29 11:16:59 | [CVE-2026-138216](https://nvd.nist.gov/vuln/detail/CVE-2026-138216) | Low | 2.1 | A flaw has been found in kyz libmspack up to 1.11. This affects the function print_dir of the file test/chminfo.c of th… |
| 2026-11-29 11:16:59 | [CVE-2026-138217](https://nvd.nist.gov/vuln/detail/CVE-2026-138217) | Low | 2.1 | A vulnerability has been found in itsourcecode Insurance Management System 1.0. This vulnerability affects unknown code… |
| 2026-11-29 11:16:59 | [CVE-2026-138218](https://nvd.nist.gov/vuln/detail/CVE-2026-138218) | Medium | 5.5 | A vulnerability was found in itsourcecode Stock Management System 1.0. This issue affects some unknown processing of th… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
