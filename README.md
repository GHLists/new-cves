# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 03:20 UTC

New CVEs published between 2026-11-30 02:21 UTC and 2026-11-30 03:20 UTC.

[Full CSV](data/new-cves-2026-11-30T03-20-15-967929Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 03:17:28 | [CVE-2026-138359](https://nvd.nist.gov/vuln/detail/CVE-2026-138359) | Low | 2.1 | A security flaw has been discovered in itsourcecode Stock Management System 1.0. This affects an unknown part of the fi… |
| 2026-11-30 03:17:28 | [CVE-2026-138360](https://nvd.nist.gov/vuln/detail/CVE-2026-138360) | Low | 2.1 | A weakness has been identified in itsourcecode Stock Management System 1.0. This vulnerability affects unknown code of… |
| 2026-11-30 03:17:28 | [CVE-2026-138361](https://nvd.nist.gov/vuln/detail/CVE-2026-138361) | Critical | 9.3 | A security vulnerability has been detected in D-Link R18 1.20.B01. This issue affects the function is_session_valid of… |
| 2026-11-30 03:17:28 | [CVE-2026-138362](https://nvd.nist.gov/vuln/detail/CVE-2026-138362) | Critical | 9.3 | A vulnerability was detected in D-Link R18 A1 1.20.B01. Impacted is the function GetDeviceSettings of the component htt… |
| 2026-11-30 03:17:28 | [CVE-2026-138363](https://nvd.nist.gov/vuln/detail/CVE-2026-138363) | Medium | 5.5 | A flaw has been found in Open5GS 2.8.0. The affected element is the function pcf_metrics_inst_by_slice_add of the file… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
