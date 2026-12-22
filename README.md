# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 02:20 UTC

New CVEs published between 2026-12-22 01:18 UTC and 2026-12-22 02:20 UTC.

[Full CSV](data/new-cves-2026-12-22T02-20-09-264717Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 02:19:13 | [CVE-2026-152589](https://nvd.nist.gov/vuln/detail/CVE-2026-152589) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Jegstudio Gutenverse gut… |
| 2026-12-22 02:19:13 | [CVE-2026-156590](https://nvd.nist.gov/vuln/detail/CVE-2026-156590) | Critical | 9.3 | A security vulnerability has been detected in D-Link DIR-868L 2.03B01/2.05B02. Affected by this issue is some unknown f… |
| 2026-12-22 02:19:13 | [CVE-2026-156591](https://nvd.nist.gov/vuln/detail/CVE-2026-156591) | High | 8.6 | A vulnerability was detected in D-Link DCS-1100 and DCS-1130L 1.08.8707. This affects the function doIt of the file /va… |
| 2026-12-22 02:19:13 | [CVE-2026-156593](https://nvd.nist.gov/vuln/detail/CVE-2026-156593) | Medium | 5.5 | A flaw has been found in sgl-project SGLang up to 1.0.1. This vulnerability affects the function decode_reasoning_state… |
| 2026-12-22 02:19:14 | [CVE-2026-156594](https://nvd.nist.gov/vuln/detail/CVE-2026-156594) | Medium | 5.5 | A vulnerability has been found in sgl-project SGLang up to 1.0.0. This issue affects the function build_cosmos3_action_… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
