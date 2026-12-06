# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-06 09:19 UTC

New CVEs published between 2026-12-06 08:20 UTC and 2026-12-06 09:19 UTC.

[Full CSV](data/new-cves-2026-12-06T09-19-30-448902Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-06 09:18:36 | [CVE-2026-136104](https://nvd.nist.gov/vuln/detail/CVE-2026-136104) | High | 8.8 | Deserialization of Untrusted Data vulnerability in ServMask, Inc All-in-One WP Migration all-in-one-wp-migration allows… |
| 2026-12-06 09:18:37 | [CVE-2026-145738](https://nvd.nist.gov/vuln/detail/CVE-2026-145738) | Medium | 5.2 | The cweagans composer-patches (aka Composer Patches) plugin 2.0.0 for Composer allows local users to gain privileges by… |
| 2026-12-06 09:18:37 | [CVE-2026-145754](https://nvd.nist.gov/vuln/detail/CVE-2026-145754) | Medium | 5.3 | less before 713 mishandles escape sequences. less -R is intended to filter escape sequences so that only safe or allow-… |
| 2026-12-06 09:18:37 | [CVE-2026-145755](https://nvd.nist.gov/vuln/detail/CVE-2026-145755) | Critical | 9.1 | The OpenSAML C++ library before 3.3.2, as used by the Shibboleth Service Provider (e.g., before 3.6.1 on Windows), comb… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
