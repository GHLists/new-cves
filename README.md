# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 14:21 UTC

New CVEs published between 2026-12-04 13:21 UTC and 2026-12-04 14:21 UTC.

[Full CSV](data/new-cves-2026-12-04T14-21-13-38203Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 14:18:07 | [CVE-2026-129964](https://nvd.nist.gov/vuln/detail/CVE-2026-129964) | Medium | 6.5 | An authenticated Velociraptor client can crash the Velociraptor frontend by sending a malformed VQLResponse message con… |
| 2026-12-04 14:18:09 | [CVE-2026-129965](https://nvd.nist.gov/vuln/detail/CVE-2026-129965) | Medium | 4.3 | The Velociraptor query() plugin allows a user to run a query in another org. In Vulnerable versions of Velociraptor, th… |
| 2026-12-04 14:18:09 | [CVE-2026-129966](https://nvd.nist.gov/vuln/detail/CVE-2026-129966) | Medium | 6.5 | A single authenticated API request can terminate the Velociraptor server process. When a tool URL uses the smb:// schem… |
| 2026-12-04 14:18:09 | [CVE-2026-135653](https://nvd.nist.gov/vuln/detail/CVE-2026-135653) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: CVE-2026-124995 Reason: This candidate is a… |
| 2026-12-04 14:18:09 | [CVE-2026-137408](https://nvd.nist.gov/vuln/detail/CVE-2026-137408) | High | 8.7 | In Eclipse Yasson versions 1.0 through 1.0.11, 2.0 through 2.0.4, and 3.0 through 3.0.6, the deserializers for `BigInte… |
| 2026-12-04 14:18:09 | [CVE-2026-139828](https://nvd.nist.gov/vuln/detail/CVE-2026-139828) | High | 8.2 | Improper neutralization of special elements used in an LDAP query ('LDAP injection') vulnerability in TÜBİTAK BİLGEM Ya… |
| 2026-12-04 14:18:10 | [CVE-2026-144210](https://nvd.nist.gov/vuln/detail/CVE-2026-144210) | Medium | 5.8 | In Eclipse Safe Open Vehicle Core (S-CORE) Kyron versions 0.0.3 through 0.2.0, `SpmcStealQueue::fetch_from` in `kyron-f… |
| 2026-12-04 14:18:11 | [CVE-2026-144742](https://nvd.nist.gov/vuln/detail/CVE-2026-144742) | Low | 2.0 | A vulnerability was detected in yinMrsir chunyu-cms up to 1.1.0. The impacted element is an unknown function of the fil… |
| 2026-12-04 14:18:12 | [CVE-2026-144944](https://nvd.nist.gov/vuln/detail/CVE-2026-144944) | High | 8.6 | Dolibarr ERP CRM versions 22.0.0 through 24.0.3 contain a broken object-level authorization vulnerability in the EventA… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
