# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-12 00:18 UTC

New CVEs published between 2026-12-11 23:19 UTC and 2026-12-12 00:18 UTC.

[Full CSV](data/new-cves-2026-12-12T00-18-31-754621Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-12 00:17:53 | [CVE-2026-149992](https://nvd.nist.gov/vuln/detail/CVE-2026-149992) |  |  | XML::Parser versions before 2.61 for Perl read out of bounds when a document names a crafted encoding map in the curren… |
| 2026-12-12 00:17:53 | [CVE-2026-150494](https://nvd.nist.gov/vuln/detail/CVE-2026-150494) | High | 8.8 | Source review identified potential unauthorized OAuthClient lifecycle operations in the reviewed RHODS/OpenDataHub Oper… |
| 2026-12-12 00:17:54 | [CVE-2026-150496](https://nvd.nist.gov/vuln/detail/CVE-2026-150496) | High | 8.8 | Source review identified potential privilege escalation through the AgenticRun API bundled with Lightspeed Operator. It… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
