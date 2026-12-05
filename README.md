# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-05 11:18 UTC

New CVEs published between 2026-12-05 10:18 UTC and 2026-12-05 11:18 UTC.

[Full CSV](data/new-cves-2026-12-05T11-18-43-298776Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-05 11:17:40 | [CVE-2026-129981](https://nvd.nist.gov/vuln/detail/CVE-2026-129981) | Medium | 6.5 | undici is an HTTP client for Node.js. In versions 7.17.0 through 7.30.3 and 8.0.0 through 8.14.0, when the cache interc… |
| 2026-12-05 11:17:41 | [CVE-2026-132045](https://nvd.nist.gov/vuln/detail/CVE-2026-132045) | Low | 3.7 | undici is an HTTP client for Node.js. In versions 7.29.0 through 7.30.3 and 8.9.0 through 8.14.0, when the RFC 9111 cac… |
| 2026-12-05 11:17:42 | [CVE-2026-133890](https://nvd.nist.gov/vuln/detail/CVE-2026-133890) | High | 7.4 | undici is an HTTP client for Node.js. In versions 7.30.1 through 7.30.3 and 8.12.2 through 8.14.0, the fix for the cros… |
| 2026-12-05 11:17:42 | [CVE-2026-135194](https://nvd.nist.gov/vuln/detail/CVE-2026-135194) | Medium | 5.9 | undici is an HTTP client for Node.js. In versions 7.29.1 through 7.30.3 and 8.10.2 through 8.14.0, when a dispatcher is… |
| 2026-12-05 11:17:42 | [CVE-2026-141076](https://nvd.nist.gov/vuln/detail/CVE-2026-141076) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Datasolution AcyM… |
| 2026-12-05 11:17:42 | [CVE-2026-144918](https://nvd.nist.gov/vuln/detail/CVE-2026-144918) | Low | 2.1 | A security flaw has been discovered in eosphoros-ai DB-GPT up to 0.8.3. This impacts the function get_connector of the… |
| 2026-12-05 11:17:43 | [CVE-2026-144919](https://nvd.nist.gov/vuln/detail/CVE-2026-144919) | Low | 2.1 | A weakness has been identified in eosphoros-ai DB-GPT up to 0.8.3. Affected is the function get_db_config of the file p… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
