# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 23:21 UTC

New CVEs published between 2026-12-01 22:19 UTC and 2026-12-01 23:21 UTC.

[Full CSV](data/new-cves-2026-12-01T23-21-49-955672Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 23:17:38 | [CVE-2026-115562](https://nvd.nist.gov/vuln/detail/CVE-2026-115562) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-01 23:17:38 | [CVE-2026-118856](https://nvd.nist.gov/vuln/detail/CVE-2026-118856) | Critical | 9.1 | Semtech AOS trusts root certificates that chain to eight eMudhra intermediate certificate authority (CA) certificates w… |
| 2026-12-01 23:17:38 | [CVE-2026-126986](https://nvd.nist.gov/vuln/detail/CVE-2026-126986) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-01 23:17:39 | [CVE-2026-132799](https://nvd.nist.gov/vuln/detail/CVE-2026-132799) | High | 8.7 | Weak password recovery mechanism for forgotten password in JOVACO Solutions TEDI versions before 5.7.8.23 allows attack… |
| 2026-12-01 23:17:39 | [CVE-2026-134231](https://nvd.nist.gov/vuln/detail/CVE-2026-134231) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-01 23:17:39 | [CVE-2026-137266](https://nvd.nist.gov/vuln/detail/CVE-2026-137266) | High | 7.1 | A symbolic link following vulnerability in the ctrmgr container manager of Semtech AirLink OS (AOS) versions 5.0.0 and… |
| 2026-12-01 23:17:39 | [CVE-2026-138115](https://nvd.nist.gov/vuln/detail/CVE-2026-138115) | High | 7.1 | Semtech AOS in AMM mode allows LAN clients and the AMM tunnel peer to by-pass the UI/RestAPIs authentication checks. LA… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
