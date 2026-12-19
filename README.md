# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-19 07:18 UTC

New CVEs published between 2026-12-19 06:20 UTC and 2026-12-19 07:18 UTC.

[Full CSV](data/new-cves-2026-12-19T07-18-50-861322Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-19 06:36:42 | [CVE-2026-150281](https://nvd.nist.gov/vuln/detail/CVE-2026-150281) | Medium | 5.4 | a-template.js is a JavaScript template engine. In versions up to and including 0.8.1, the updateDataByString, remove, a… |
| 2026-12-19 06:38:47 | [CVE-2026-152009](https://nvd.nist.gov/vuln/detail/CVE-2026-152009) | Critical | 9.4 | Budibase is an open-source low-code platform. In affected versions before 4.0.0, the datasource plugin loader in packag… |
| 2026-12-19 06:41:30 | [CVE-2026-155713](https://nvd.nist.gov/vuln/detail/CVE-2026-155713) | Medium | 6.9 | A security vulnerability in HPE Integrated Lights-Out 7 (iLO 7) may allow an unauthorized access to protected firmware… |
| 2026-12-19 06:41:31 | [CVE-2026-155714](https://nvd.nist.gov/vuln/detail/CVE-2026-155714) | High | 8.5 | A security vulnerability in HPE Integrated Lights-Out 7 (iLO 7) SSH configuration access controls may allow to potentia… |
| 2026-12-19 06:41:31 | [CVE-2026-155715](https://nvd.nist.gov/vuln/detail/CVE-2026-155715) | High | 8.5 | A security vulnerability in HPE Integrated Lights-Out 7 (iLO 7) in webserver privilege management may allow to potentia… |
| 2026-12-19 06:41:31 | [CVE-2026-155716](https://nvd.nist.gov/vuln/detail/CVE-2026-155716) | High | 8.6 | A vulnerability in HPE Integrated Lights-Out 7 (iLO 7) Firmware Update Manager (FUM) may allow an authenticated privile… |
| 2026-12-19 06:41:38 | [CVE-2026-155940](https://nvd.nist.gov/vuln/detail/CVE-2026-155940) | Medium | 4.8 | ### Summary Starlette's router accepted request paths with a trailing newline (`%0A`), allowing a request such as `/adm… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
