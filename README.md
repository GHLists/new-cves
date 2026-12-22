# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 06:18 UTC

New CVEs published between 2026-12-22 05:19 UTC and 2026-12-22 06:18 UTC.

[Full CSV](data/new-cves-2026-12-22T06-18-55-328936Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 05:20:04 | [CVE-2026-147724](https://nvd.nist.gov/vuln/detail/CVE-2026-147724) | Critical | 9.8 | The Bricksforge plugin for WordPress is vulnerable to Unauthenticated Arbitrary File Upload leading to Remote Code Exec… |
| 2026-12-22 05:20:07 | [CVE-2026-156611](https://nvd.nist.gov/vuln/detail/CVE-2026-156611) | Medium | 6.9 | A vulnerability was identified in RadixIoT BACnet4J 6.1.0/7.0.0-alpha.1/7.0.0-alpha.2/7.0.0-alpha.3/7.0.0-alpha.4. Impa… |
| 2026-12-22 05:20:08 | [CVE-2026-156612](https://nvd.nist.gov/vuln/detail/CVE-2026-156612) | Low | 2.1 | A security vulnerability has been detected in HRTL 6-SoftCRM 2.6.23.272. This affects the function ColName_Set_Update o… |
| 2026-12-22 05:20:08 | [CVE-2026-156613](https://nvd.nist.gov/vuln/detail/CVE-2026-156613) | Medium | 5.5 | A vulnerability was detected in HRTL 6-SoftCRM 2.6.23.272. This impacts the function Down of the file src/www.Controlle… |
| 2026-12-22 05:20:08 | [CVE-2026-156614](https://nvd.nist.gov/vuln/detail/CVE-2026-156614) | Low | 2.1 | A flaw has been found in HRTL 6-SoftCRM 2.6.23.272. Affected is an unknown function of the file Data.cs. This manipulat… |
| 2026-12-22 05:20:09 | [CVE-2026-156996](https://nvd.nist.gov/vuln/detail/CVE-2026-156996) | Medium | 4.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in g5theme Essential Real E… |
| 2026-12-22 05:20:10 | [CVE-2026-95466](https://nvd.nist.gov/vuln/detail/CVE-2026-95466) |  |  | In ProcessReceiveSecurity of src/core/mac/mac.cpp, there is a possible authentication bypass due to an insecure default… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
