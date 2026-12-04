# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 05:21 UTC

New CVEs published between 2026-12-04 04:18 UTC and 2026-12-04 05:21 UTC.

[Full CSV](data/new-cves-2026-12-04T05-21-44-078215Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 05:19:04 | [CVE-2026-136988](https://nvd.nist.gov/vuln/detail/CVE-2026-136988) | High | 8.1 | The Extra Product Options & Add-Ons for WooCommerce plugin for WordPress is vulnerable to Arbitrary File Upload in all… |
| 2026-12-04 05:19:08 | [CVE-2026-144509](https://nvd.nist.gov/vuln/detail/CVE-2026-144509) | Medium | 5.5 | A weakness has been identified in W3 Eden Premium Packages Plugin up to 7.3.0 on WordPress. The impacted element is an… |
| 2026-12-04 05:19:09 | [CVE-2026-144711](https://nvd.nist.gov/vuln/detail/CVE-2026-144711) | Medium | 5.5 | A flaw was found in subscription-manager. ProductCertificateFilter translates fnmatch-style filter strings into regular… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
