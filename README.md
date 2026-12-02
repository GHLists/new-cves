# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 07:22 UTC

New CVEs published between 2026-12-02 06:20 UTC and 2026-12-02 07:22 UTC.

[Full CSV](data/new-cves-2026-12-02T07-22-11-169368Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 07:17:16 | [CVE-2026-115220](https://nvd.nist.gov/vuln/detail/CVE-2026-115220) | Medium | 4.7 | A flaw was found in insights-core. This vulnerability allows information disclosure when the collection process imprope… |
| 2026-12-02 07:17:17 | [CVE-2026-41698](https://nvd.nist.gov/vuln/detail/CVE-2026-41698) | Low | 3.1 | Spring Vault's Key/Value accessors perform no validation or normalization of the entity identifier argument before inco… |
| 2026-12-02 07:17:17 | [CVE-2026-59273](https://nvd.nist.gov/vuln/detail/CVE-2026-59273) | Medium | 6.6 | ELRequestMatcher evaluates a provided SpEL expression against an unrestricted evaluation context that grants full refle… |
| 2026-12-02 07:17:17 | [CVE-2026-82966](https://nvd.nist.gov/vuln/detail/CVE-2026-82966) | Medium | 6.4 | The Categories Images plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the plugin's 'default' shor… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
