# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-25 23:22 UTC

New CVEs published between 2026-12-25 22:20 UTC and 2026-12-25 23:22 UTC.

[Full CSV](data/new-cves-2026-12-25T23-22-18-080148Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-25 23:18:12 | [CVE-2026-108172](https://nvd.nist.gov/vuln/detail/CVE-2026-108172) | Critical | 9.6 | Docusnap Server 15 before 15.0.528.26302 used an insecure JSON deserialization setting for processing snapshots supplie… |
| 2026-12-25 23:18:13 | [CVE-2026-111426](https://nvd.nist.gov/vuln/detail/CVE-2026-111426) | Low | 3.1 | In KDE Connect before 26.0.3, malformed packets can flood the D-Bus and freeze the desktop. KDE Connect would emit a D-… |
| 2026-12-25 23:18:13 | [CVE-2026-111431](https://nvd.nist.gov/vuln/detail/CVE-2026-111431) | Medium | 6.5 | In KDE Connect before 1.37.0 on Android, malformed packets can crash the app, causing a denial of service. It is possib… |
| 2026-12-25 23:18:13 | [CVE-2026-131961](https://nvd.nist.gov/vuln/detail/CVE-2026-131961) | Low | 2.5 | In KDE Ark before 26.08.3, a crafted archive can write files outside the extraction directory. Ark passes archive entry… |
| 2026-12-25 23:18:13 | [CVE-2026-144715](https://nvd.nist.gov/vuln/detail/CVE-2026-144715) | High | 8.0 | In KDB in MIT krb5 (aka Kerberos 5) before 1.22.4, an attacker can possibly cause KDC or kadmind memory corruption when… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
