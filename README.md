# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 05:21 UTC

New CVEs published between 2026-11-29 04:19 UTC and 2026-11-29 05:21 UTC.

[Full CSV](data/new-cves-2026-11-29T05-21-50-421629Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 05:18:02 | [CVE-2026-138113](https://nvd.nist.gov/vuln/detail/CVE-2026-138113) | Medium | 5.5 | A flaw has been found in metadist synaplan up to 5.6.6. This vulnerability affects the function getUserIdFromRequest of… |
| 2026-11-29 05:18:07 | [CVE-2026-138165](https://nvd.nist.gov/vuln/detail/CVE-2026-138165) | Critical | 9.3 | A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file /flupl/nodered of the compo… |
| 2026-11-29 05:18:09 | [CVE-2026-138166](https://nvd.nist.gov/vuln/detail/CVE-2026-138166) | Medium | 5.5 | A vulnerability has been found in wxiaoqi Spring-Cloud-Platform up to 3.0. Affected by this vulnerability is the functi… |
| 2026-11-29 05:18:10 | [CVE-2026-138167](https://nvd.nist.gov/vuln/detail/CVE-2026-138167) | Low | 1.9 | A vulnerability was found in OpenHands software-agent-sdk up to 1.64.1. Affected by this issue is the function FileSett… |
| 2026-11-29 05:18:12 | [CVE-2026-138340](https://nvd.nist.gov/vuln/detail/CVE-2026-138340) | Medium | 6.5 | KDE Smb4K before 4.0.8 mishandles '.' as the name of a share, a different vulnerability than CVE-2025-66003. |
| 2026-11-29 05:18:12 | [CVE-2026-138341](https://nvd.nist.gov/vuln/detail/CVE-2026-138341) | High | 7.0 | In KDE Smb4K before 4.0.7, the mount helper allows mounting shares with an SMB protocol version before 2.1 (e.g., versi… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
