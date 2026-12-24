# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 04:18 UTC

New CVEs published between 2026-12-24 03:19 UTC and 2026-12-24 04:18 UTC.

[Full CSV](data/new-cves-2026-12-24T04-18-45-375949Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 04:18:04 | [CVE-2026-159219](https://nvd.nist.gov/vuln/detail/CVE-2026-159219) | High | 8.1 | dtSearch Engine before 2026.02 mishandles document parsing, aka a "potentially critical issue." This is used in the dtS… |
| 2026-12-24 04:18:04 | [CVE-2026-159220](https://nvd.nist.gov/vuln/detail/CVE-2026-159220) | Medium | 5.9 | In NTFS-3G before 2026.9.18, there is an infinite loop in ntfs_inode_attach_all_extents() and ntfs_attrlist_need() when… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
