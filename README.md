# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 16:19 UTC

New CVEs published between 2026-11-30 15:20 UTC and 2026-11-30 16:19 UTC.

[Full CSV](data/new-cves-2026-11-30T16-19-48-67581Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 16:17:07 | [CVE-2026-103873](https://nvd.nist.gov/vuln/detail/CVE-2026-103873) | Medium | 5.3 | Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel Spring-Ws component. This issu… |
| 2026-11-30 16:17:09 | [CVE-2026-105966](https://nvd.nist.gov/vuln/detail/CVE-2026-105966) | High | 7.5 | Missing Authorization vulnerability in Apache Camel Undertow component. This issue affects Apache Camel: from 4.0.0 bef… |
| 2026-11-30 16:17:10 | [CVE-2026-105968](https://nvd.nist.gov/vuln/detail/CVE-2026-105968) | Medium | 5.9 | Improper Authorization vulnerability in Apache Camel Netty HTTP component. This issue affects Apache Camel: from 4.0.0… |
| 2026-11-30 16:17:21 | [CVE-2026-138434](https://nvd.nist.gov/vuln/detail/CVE-2026-138434) | Medium | 5.5 | A vulnerability was found in Zylon PrivateGPT up to 1.0.1. Affected is the function authenticated of the file private_g… |
| 2026-11-30 16:17:21 | [CVE-2026-138435](https://nvd.nist.gov/vuln/detail/CVE-2026-138435) | Low | 2.1 | A vulnerability was determined in Kingsoft WPS Meeting 2.4.0. Affected by this vulnerability is the function parsingUrl… |
| 2026-11-30 16:17:22 | [CVE-2026-138436](https://nvd.nist.gov/vuln/detail/CVE-2026-138436) | High | 8.5 | A vulnerability was identified in TRENDnet TEW-824DRU 1.00b18. Affected by this issue is some unknown functionality of… |
| 2026-11-30 16:17:22 | [CVE-2026-138437](https://nvd.nist.gov/vuln/detail/CVE-2026-138437) | Medium | 5.5 | A security flaw has been discovered in Tiandy Easy7 Integrated Management Platform up to 20261031. This affects the fun… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
