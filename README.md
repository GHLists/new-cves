# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 00:19 UTC

New CVEs published between 2026-12-22 23:21 UTC and 2026-12-23 00:19 UTC.

[Full CSV](data/new-cves-2026-12-23T00-19-42-036364Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 00:19:01 | [CVE-2026-157166](https://nvd.nist.gov/vuln/detail/CVE-2026-157166) | Medium | 5.5 | A vulnerability was identified in makunet maku-boot 5.0.0. This vulnerability affects the function DataSourceController… |
| 2026-12-23 00:19:01 | [CVE-2026-157167](https://nvd.nist.gov/vuln/detail/CVE-2026-157167) | Medium | 5.5 | A security flaw has been discovered in WeEngine up to 2.9.13. This issue affects some unknown processing of the file we… |
| 2026-12-23 00:19:02 | [CVE-2026-157168](https://nvd.nist.gov/vuln/detail/CVE-2026-157168) | Medium | 5.5 | A weakness has been identified in WeEngine up to 2.9.13. Impacted is an unknown function of the file web/source/utility… |
| 2026-12-23 00:19:02 | [CVE-2026-157169](https://nvd.nist.gov/vuln/detail/CVE-2026-157169) | Medium | 5.5 | A security vulnerability has been detected in WeEngine up to 1.7.7. The affected element is an unknown function of the… |
| 2026-12-23 00:19:02 | [CVE-2026-157949](https://nvd.nist.gov/vuln/detail/CVE-2026-157949) | Medium | 6.5 | The Model Context Protocol (MCP) server in Quarkus allows the server to request information from clients. A flaw in how… |
| 2026-12-23 00:19:03 | [CVE-2026-158314](https://nvd.nist.gov/vuln/detail/CVE-2026-158314) | High | 7.5 | Cube is a semantic layer for building data applications. Prior to versions 1.4.4, 1.6.70, and 1.7.11, when its PostgreS… |
| 2026-12-23 00:19:03 | [CVE-2026-158315](https://nvd.nist.gov/vuln/detail/CVE-2026-158315) | High | 8.1 | Cube is a semantic layer for building data applications. The legacy SQL planner in versions prior to 1.4.5, 1.6.73, and… |
| 2026-12-23 00:19:03 | [CVE-2026-158335](https://nvd.nist.gov/vuln/detail/CVE-2026-158335) | High | 8.7 | Gravitee API Management before 4.10.35, 4.11.x before 4.11.32, 4.12.x before 4.12.26, and 4.13.x before 4.13.2 contains… |
| 2026-12-23 00:19:03 | [CVE-2026-158336](https://nvd.nist.gov/vuln/detail/CVE-2026-158336) | Critical | 9.1 | Twenty before 2.74.0 contains an improper authentication vulnerability in workspace invitation handling that allows una… |
| 2026-12-23 00:19:03 | [CVE-2026-158337](https://nvd.nist.gov/vuln/detail/CVE-2026-158337) | Medium | 6.9 | custom-merge through 1.0.0 contains a prototype pollution vulnerability in the merge() function of createMerger() that… |
| 2026-12-23 00:19:04 | [CVE-2026-158338](https://nvd.nist.gov/vuln/detail/CVE-2026-158338) | High | 8.7 | zip-a-folder 2.0.0 before 7.0.1 contains a path traversal vulnerability in collectGlobEntries() that allows attackers c… |
| 2026-12-23 00:19:04 | [CVE-2026-158339](https://nvd.nist.gov/vuln/detail/CVE-2026-158339) | High | 8.8 | NASA F Prime 4.3.0 through 4.4.2 contains a path traversal vulnerability in the Svc::Ccsds::CfdpManager receive path th… |
| 2026-12-23 00:19:04 | [CVE-2026-158355](https://nvd.nist.gov/vuln/detail/CVE-2026-158355) | High | 7.1 | Forgejo before 15.0.14, through 16.0.7, and before 17.0.4 contains an incorrect authorization vulnerability in GetAffec… |
| 2026-12-23 00:19:04 | [CVE-2026-158356](https://nvd.nist.gov/vuln/detail/CVE-2026-158356) | Medium | 6.8 | GNOME libgxps through 0.3.2 contains a memory allocation with excessive size vulnerability in gxps_archive_read_entry()… |
| 2026-12-23 00:19:04 | [CVE-2026-158357](https://nvd.nist.gov/vuln/detail/CVE-2026-158357) | Medium | 6.8 | GNOME libgxps through 0.3.2 contains an integer overflow vulnerability in gxps_archive_read_entry() that allows attacke… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
