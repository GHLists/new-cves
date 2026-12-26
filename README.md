# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 01:21 UTC

New CVEs published between 2026-12-26 00:20 UTC and 2026-12-26 01:21 UTC.

[Full CSV](data/new-cves-2026-12-26T01-21-25-25511Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 01:18:00 | [CVE-2026-103052](https://nvd.nist.gov/vuln/detail/CVE-2026-103052) | Critical | 9.8 | In RSA Authentication Manager before 8.9 P4, there is an unauthenticated remote code execution chain in the CT-KIP web… |
| 2026-12-26 01:18:00 | [CVE-2026-109079](https://nvd.nist.gov/vuln/detail/CVE-2026-109079) | High | 7.1 | Samsung Magician 8.1 through 9.0.1 improperly exposes privileged IPC functionality to untrusted web content, which may… |
| 2026-12-26 01:18:00 | [CVE-2026-111437](https://nvd.nist.gov/vuln/detail/CVE-2026-111437) | Medium | 6.5 | IntegerWidget.clean() in import_export/widgets.py in django-import-export 2.7.0 through 4.x before 4.4.3 processes nume… |
| 2026-12-26 01:18:00 | [CVE-2026-111796](https://nvd.nist.gov/vuln/detail/CVE-2026-111796) | High | 8.9 | SPIP 4.4.25 contains an unauthenticated stored (persistent) cross-site scripting (XSS) vulnerability in its forum compo… |
| 2026-12-26 01:18:01 | [CVE-2026-159082](https://nvd.nist.gov/vuln/detail/CVE-2026-159082) | Medium | 6.7 | CVE Lite CLI is a command-line tool that scans JavaScript, TypeScript, and Python projects for vulnerable dependencies.… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
