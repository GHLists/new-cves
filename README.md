# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 09:20 UTC

New CVEs published between 2026-11-29 08:20 UTC and 2026-11-29 09:20 UTC.

[Full CSV](data/new-cves-2026-11-29T09-20-36-383455Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 09:16:55 | [CVE-2026-138207](https://nvd.nist.gov/vuln/detail/CVE-2026-138207) | Low | 1.9 | A flaw has been found in letta-ai letta-code up to 0.34.71. This issue affects the function loadPermissions of the file… |
| 2026-11-29 09:16:56 | [CVE-2026-138208](https://nvd.nist.gov/vuln/detail/CVE-2026-138208) | Low | 2.1 | A vulnerability has been found in MediaArea MediaInfoLib up to 26.10. Impacted is the function File_Mpeg4::moov_trak_md… |
| 2026-11-29 09:16:56 | [CVE-2026-138209](https://nvd.nist.gov/vuln/detail/CVE-2026-138209) | Low | 2.1 | A vulnerability was found in BBC bmx up to 1.7. The affected element is the function GetReferencedPackage of the file s… |
| 2026-11-29 09:16:56 | [CVE-2026-138210](https://nvd.nist.gov/vuln/detail/CVE-2026-138210) | Low | 2.1 | A vulnerability was determined in BBC bmx 1.6.0. The impacted element is the function mxf_get_ul of the file deps/libMX… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
