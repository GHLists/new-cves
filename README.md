# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 07:22 UTC

New CVEs published between 2026-12-24 06:18 UTC and 2026-12-24 07:22 UTC.

[Full CSV](data/new-cves-2026-12-24T07-22-48-315304Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 07:17:26 | [CVE-2026-146421](https://nvd.nist.gov/vuln/detail/CVE-2026-146421) | High | 7.2 | An OS command injection vulnerability in the ping diagnostic handler of the Boa web server in D-Link DIR-825M hardware… |
| 2026-12-24 07:17:28 | [CVE-2026-146422](https://nvd.nist.gov/vuln/detail/CVE-2026-146422) | High | 7.2 | An OS command injection vulnerability in the traceroute diagnostic handler of the Boa web server in D-Link DIR-825M har… |
| 2026-12-24 07:17:29 | [CVE-2026-146423](https://nvd.nist.gov/vuln/detail/CVE-2026-146423) | High | 7.4 | D-Link DIR-825M firmware IQ_V1.1.4 and IQ_V1.1.6 contains a hard-coded TLS private key for the HTTPS administration int… |
| 2026-12-24 07:17:29 | [CVE-2026-154842](https://nvd.nist.gov/vuln/detail/CVE-2026-154842) | High | 8.3 | A path traversal vulnerability exists in Simple Scanner Utility v1.0.3.1 and earlier, which allows an attacker to write… |
| 2026-12-24 07:17:29 | [CVE-2026-159107](https://nvd.nist.gov/vuln/detail/CVE-2026-159107) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Cool Plugins Linguator A… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
