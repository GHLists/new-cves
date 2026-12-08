# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-08 01:19 UTC

New CVEs published between 2026-12-08 00:21 UTC and 2026-12-08 01:19 UTC.

[Full CSV](data/new-cves-2026-12-08T01-19-07-138879Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-08 01:17:32 | [CVE-2026-144465](https://nvd.nist.gov/vuln/detail/CVE-2026-144465) | High | 8.7 | Payload 3.0.0 before 3.89.0 and 4.0.0-canary.0 before 4.0.0-canary.29 contains a missing authorization vulnerability in… |
| 2026-12-08 01:17:33 | [CVE-2026-146695](https://nvd.nist.gov/vuln/detail/CVE-2026-146695) | Low | 2.0 | A security flaw has been discovered in TedLiangHK/dushan1980 JQP-Admin up to 6b028c92b4a13501aea1052bf558bafccf0410ad.… |
| 2026-12-08 01:17:33 | [CVE-2026-146696](https://nvd.nist.gov/vuln/detail/CVE-2026-146696) | Low | 2.1 | A weakness has been identified in EKKOLearnAI ekko-studio up to 0.8.34. Affected by this issue is the function Download… |
| 2026-12-08 01:17:33 | [CVE-2026-146697](https://nvd.nist.gov/vuln/detail/CVE-2026-146697) | Low | 2.1 | A security vulnerability has been detected in EKKOLearnAI ekko-studio up to 0.8.34. This affects the function resolveSe… |
| 2026-12-08 01:17:34 | [CVE-2026-146728](https://nvd.nist.gov/vuln/detail/CVE-2026-146728) | High | 8.6 | A security flaw has been discovered in D-Link DCS-931L 1.12.02/1.12.03. This impacts the function setSystemNetwork of t… |
| 2026-12-08 01:17:34 | [CVE-2026-146832](https://nvd.nist.gov/vuln/detail/CVE-2026-146832) | Medium | 6.8 | DjVuLibre through 3.5.30.1 contains an infinite loop vulnerability in GURL::beautify_path() in libdjvu/GURL.cpp that al… |
| 2026-12-08 01:17:34 | [CVE-2026-146834](https://nvd.nist.gov/vuln/detail/CVE-2026-146834) | Medium | 6.8 | lhasa 0.5.0 through 0.6.0 contains an integer overflow in lha_decoder_monitor() in lib/lha_decoder.c that wraps the pro… |
| 2026-12-08 01:17:35 | [CVE-2026-146835](https://nvd.nist.gov/vuln/detail/CVE-2026-146835) | Medium | 5.3 | Stormkit before 2026.12.07.1 contains a path traversal vulnerability that allows authenticated app owners to read API s… |
| 2026-12-08 01:17:35 | [CVE-2026-146836](https://nvd.nist.gov/vuln/detail/CVE-2026-146836) | High | 8.5 | GitKraken Desktop before 12.7.1 contains a code execution vulnerability that allows attackers to run commands by settin… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
