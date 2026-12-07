# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-07 10:18 UTC

New CVEs published between 2026-12-07 09:19 UTC and 2026-12-07 10:18 UTC.

[Full CSV](data/new-cves-2026-12-07T10-18-35-217671Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-07 10:17:23 | [CVE-2026-125690](https://nvd.nist.gov/vuln/detail/CVE-2026-125690) | Critical | 10.0 | A chain of vulnerabilities in TeamViewer Remote, Tensor and ONE clients could allow an unauthenticated attacker to achi… |
| 2026-12-07 10:17:24 | [CVE-2026-142786](https://nvd.nist.gov/vuln/detail/CVE-2026-142786) | Medium | 5.4 | Pydantic AI's Vercel AI and AG-UI adapters can execute a client-submitted tool call without a model request because his… |
| 2026-12-07 10:17:24 | [CVE-2026-142788](https://nvd.nist.gov/vuln/detail/CVE-2026-142788) | Medium | 6.5 | Pydantic AI's MCP capability can disclose credentials in an MCP server URL's last path segment to authenticated users o… |
| 2026-12-07 10:17:24 | [CVE-2026-144940](https://nvd.nist.gov/vuln/detail/CVE-2026-144940) | High | 8.6 | A vulnerability was determined in Tenda AC5 03.03.14.11_multi_TDE01. Affected by this issue is the function app_set_ucl… |
| 2026-12-07 10:17:24 | [CVE-2026-145878](https://nvd.nist.gov/vuln/detail/CVE-2026-145878) | Medium | 5.5 | A vulnerability was found in jprocms up to 1.7.7. Affected is the function FileServiceImpl.createFile of the file /app-… |
| 2026-12-07 10:17:25 | [CVE-2026-145879](https://nvd.nist.gov/vuln/detail/CVE-2026-145879) | Medium | 5.5 | A vulnerability was determined in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e795… |
| 2026-12-07 10:17:25 | [CVE-2026-145880](https://nvd.nist.gov/vuln/detail/CVE-2026-145880) | Low | 2.0 | A vulnerability was identified in SourceCodester CET-Tally System 1.0. Affected by this issue is the function add_team… |
| 2026-12-07 10:17:25 | [CVE-2026-145881](https://nvd.nist.gov/vuln/detail/CVE-2026-145881) | Medium | 5.5 | A security flaw has been discovered in SourceCodester Student Grading System with Report Card and Gwa 1.0. This affects… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
