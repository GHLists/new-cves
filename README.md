# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-16 02:18 UTC

New CVEs published between 2026-12-16 01:19 UTC and 2026-12-16 02:18 UTC.

[Full CSV](data/new-cves-2026-12-16T02-18-52-331485Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-16 02:18:46 | [CVE-2026-129696](https://nvd.nist.gov/vuln/detail/CVE-2026-129696) | Medium | 5.2 | Plaintext storage of a password in ASUS Config Manager for Intune allows a local, low-privileged user on a managed endp… |
| 2026-12-16 02:18:46 | [CVE-2026-63176](https://nvd.nist.gov/vuln/detail/CVE-2026-63176) |  |  | Rejected reason: Further research determined the issue is not a vulnerability. |
| 2026-12-16 02:18:46 | [CVE-2026-84459](https://nvd.nist.gov/vuln/detail/CVE-2026-84459) | High | 7.1 | Sync-in Desktop is a full-featured application for file synchronization and server access. Prior to 2.2.0, Windows NSIS… |
| 2026-12-16 02:18:46 | [CVE-2026-84996](https://nvd.nist.gov/vuln/detail/CVE-2026-84996) | High | 8.7 | Across is a system that quickly moves tokens across chains, and @across-protocol/sdk contains shareable code and librar… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
