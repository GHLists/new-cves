# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 01:20 UTC

New CVEs published between 2026-11-30 00:21 UTC and 2026-11-30 01:20 UTC.

[Full CSV](data/new-cves-2026-11-30T01-20-51-997914Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 01:17:03 | [CVE-2026-120359](https://nvd.nist.gov/vuln/detail/CVE-2026-120359) |  |  | FindBin::libs versions from 4.1.0 before 5.4.0 for Perl add the current directory to LD_LIBRARY_PATH with the ld_lib op… |
| 2026-11-30 01:17:03 | [CVE-2026-120361](https://nvd.nist.gov/vuln/detail/CVE-2026-120361) |  |  | FindBin::Bin versions from 4.0.1 before 5.4.0 for Perl execute code from the script's directory name via a string eval.… |
| 2026-11-30 01:17:04 | [CVE-2026-138337](https://nvd.nist.gov/vuln/detail/CVE-2026-138337) | Low | 2.1 | A vulnerability was found in jarun buku up to 5.1. Affected by this issue is the function BookmarkModelView of the file… |
| 2026-11-30 01:17:04 | [CVE-2026-138354](https://nvd.nist.gov/vuln/detail/CVE-2026-138354) | High | 8.6 | A flaw has been found in Tenda AC6 15.03.05.19. This affects the function GetValue in the library libCfm.so of the file… |
| 2026-11-30 01:17:04 | [CVE-2026-138355](https://nvd.nist.gov/vuln/detail/CVE-2026-138355) | Critical | 9.3 | A vulnerability has been found in D-Link R95 1.04B04Beta. This impacts the function SetTriggerPPPoEValidate of the file… |
| 2026-11-30 01:17:04 | [CVE-2026-120362](https://nvd.nist.gov/vuln/detail/CVE-2026-120362) |  |  | Email::Address::XS versions before 1.06 for Perl allow injection of extra addresses when formatting a display name that… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
