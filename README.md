# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 13:19 UTC

New CVEs published between 2026-12-01 12:22 UTC and 2026-12-01 13:19 UTC.

[Full CSV](data/new-cves-2026-12-01T13-19-04-238044Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 13:17:10 | [CVE-2026-108043](https://nvd.nist.gov/vuln/detail/CVE-2026-108043) | Critical | 9.2 | An unauthenticated remote attacker who controls the server responses (e.g. through a man-in-the-middle position or a co… |
| 2026-12-01 13:17:10 | [CVE-2026-108044](https://nvd.nist.gov/vuln/detail/CVE-2026-108044) | Critical | 9.3 | An unauthenticated remote attacker can use the routing service of the VPN client, which runs with elevated privileges,… |
| 2026-12-01 13:17:10 | [CVE-2026-108045](https://nvd.nist.gov/vuln/detail/CVE-2026-108045) | High | 8.5 | An authenticated local attacker with low privileges can use the routing service of the legacy VPN client, which runs wi… |
| 2026-12-01 13:17:11 | [CVE-2026-133350](https://nvd.nist.gov/vuln/detail/CVE-2026-133350) | High | 8.7 | Joomla Extension - joomdonation.com - Unauthenticated stored XSS in document details in EDocman < 4.3 - Document titles… |
| 2026-12-01 13:17:11 | [CVE-2026-133352](https://nvd.nist.gov/vuln/detail/CVE-2026-133352) | Medium | 6.9 | Joomla Extension - joomdonation.com - Unauthenticated mail relay in document sharing in EDocman < 4.3 - The document sh… |
| 2026-12-01 13:17:11 | [CVE-2026-133353](https://nvd.nist.gov/vuln/detail/CVE-2026-133353) | Medium | 6.9 | Joomla Extension - joomdonation.com - Authenticated SQL injection in administrator list filters in EDocman < 4.3 - Date… |
| 2026-12-01 13:17:11 | [CVE-2026-135111](https://nvd.nist.gov/vuln/detail/CVE-2026-135111) | Medium | 5.9 | An **incorrect child count after a failed fork** issue has been found in the smbd_accept_connection() function in sourc… |
| 2026-12-01 13:17:11 | [CVE-2026-136336](https://nvd.nist.gov/vuln/detail/CVE-2026-136336) | High | 8.7 | Joomla Extension - joomdonation.com - Unauthenticated SQL injection in user documents sorting in EDocman < 4.3 - The so… |
| 2026-12-01 13:17:11 | [CVE-2026-136338](https://nvd.nist.gov/vuln/detail/CVE-2026-136338) | Medium | 6.9 | Joomla Extension - joomdonation.com - Missing authorization in document upload in EDocman < 4.3 - The document upload s… |
| 2026-12-01 13:17:12 | [CVE-2026-136339](https://nvd.nist.gov/vuln/detail/CVE-2026-136339) | High | 8.7 | Joomla Extension - joomdonation.com - Download password and licence checks bypassed in alternative download tasks in ED… |
| 2026-12-01 13:17:12 | [CVE-2026-136340](https://nvd.nist.gov/vuln/detail/CVE-2026-136340) | Medium | 6.9 | Joomla Extension - joomdonation.com - Exposure of unpublished documents in media player view in EDocman < 4.3 - The med… |
| 2026-12-01 13:17:12 | [CVE-2026-136343](https://nvd.nist.gov/vuln/detail/CVE-2026-136343) | Medium | 6.9 | Joomla Extension - joomdonation.com - Missing brute force protection for download passwords in EDocman < 4.3 - The down… |
| 2026-12-01 13:17:12 | [CVE-2026-136344](https://nvd.nist.gov/vuln/detail/CVE-2026-136344) | Medium | 5.3 | Joomla Extension - joomdonation.com - Login CSRF in frontend login task in EDocman < 4.3 - The frontend login task did… |
| 2026-12-01 13:17:12 | [CVE-2026-136345](https://nvd.nist.gov/vuln/detail/CVE-2026-136345) | Medium | 6.9 | Joomla Extension - joomdonation.com - Unauthenticated thumbnail deletion in document delete task in EDocman < 4.3 - The… |
| 2026-12-01 13:17:15 | [CVE-2026-140585](https://nvd.nist.gov/vuln/detail/CVE-2026-140585) | Medium | 5.5 | A weakness has been identified in Anurag-cod4fun Voting-System up to 40d49f5728c5936dd5bef9c91ba76a0c67b395f6. Impacted… |
| 2026-12-01 13:17:16 | [CVE-2026-65427](https://nvd.nist.gov/vuln/detail/CVE-2026-65427) |  |  | Improper file permissions vulnerability was discovered in some system files and directories in SR Linux. An authenticat… |
| 2026-12-01 13:17:17 | [CVE-2026-65428](https://nvd.nist.gov/vuln/detail/CVE-2026-65428) |  |  | A vulnerability was discovered in the support daemon service in SR Linux. An authenticated user could modify system fil… |
| 2026-12-01 13:17:17 | [CVE-2026-65429](https://nvd.nist.gov/vuln/detail/CVE-2026-65429) |  |  | User authentication could be bypassed on the JSON-RPC interface when SPIFFE-IDs are configured in an SR Linux system. A… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
