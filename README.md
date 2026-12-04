# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 07:21 UTC

New CVEs published between 2026-12-04 06:19 UTC and 2026-12-04 07:21 UTC.

[Full CSV](data/new-cves-2026-12-04T07-21-49-343084Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 07:17:26 | [CVE-2026-120376](https://nvd.nist.gov/vuln/detail/CVE-2026-120376) | Medium | 5.9 | An **out-of-bounds read** flaw has been found in the process_host_announce() function in source3/nmbd/nmbd_incomingdgra… |
| 2026-12-04 07:17:29 | [CVE-2026-128360](https://nvd.nist.gov/vuln/detail/CVE-2026-128360) | Low | 2.1 | Incorrect Authorization vulnerability in ash_sql allows a caller in a multitenant application to receive aggregate valu… |
| 2026-12-04 07:17:29 | [CVE-2026-139967](https://nvd.nist.gov/vuln/detail/CVE-2026-139967) | Medium | 6.7 | Insertion of Sensitive Information into Log File vulnerability in team-alembic ash_authentication allows a reader of th… |
| 2026-12-04 07:17:29 | [CVE-2026-140436](https://nvd.nist.gov/vuln/detail/CVE-2026-140436) | Medium | 6.9 | Improper Restriction of Recursive Entity References vulnerability in YamlElixir.Mapper in KamilLelonek yaml_elixir allo… |
| 2026-12-04 07:17:30 | [CVE-2026-140867](https://nvd.nist.gov/vuln/detail/CVE-2026-140867) | Medium | 5.9 | Incorrect authorization vulnerability in Ash allows an actor to read counts, sums and attribute values of related recor… |
| 2026-12-04 07:17:31 | [CVE-2026-144735](https://nvd.nist.gov/vuln/detail/CVE-2026-144735) | Medium | 4.8 | The S-HR Human Resource Management System developed by Interinfo has a Stored Cross-Site Scripting vulnerability. Authe… |
| 2026-12-04 07:17:31 | [CVE-2026-144736](https://nvd.nist.gov/vuln/detail/CVE-2026-144736) | High | 7.1 | The S-HR Human Resource Management System developed by Interinfo has an Arbitrary File Read vulnerability. Authenticate… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
