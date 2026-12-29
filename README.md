# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 04:22 UTC

New CVEs published between 2026-12-29 03:18 UTC and 2026-12-29 04:22 UTC.

[Full CSV](data/new-cves-2026-12-29T04-22-33-235514Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 04:18:09 | [CVE-2026-118877](https://nvd.nist.gov/vuln/detail/CVE-2026-118877) | Low | 2.0 | ZTE Z80 Ultra has an improper privilege control vulnerability in the App Center detail page component. Successful explo… |
| 2026-12-29 04:18:10 | [CVE-2026-156984](https://nvd.nist.gov/vuln/detail/CVE-2026-156984) | Critical | 9.6 | The debug server under /debug/ is limited to root-org SERVER_ADMIN users. The server displays a number of debug "profil… |
| 2026-12-29 04:18:10 | [CVE-2026-156985](https://nvd.nist.gov/vuln/detail/CVE-2026-156985) | Medium | 5.5 | When a child org uses a secret shared from the root org, Velociraptor returns a mutable Secret object itself. secret_mo… |
| 2026-12-29 04:18:10 | [CVE-2026-156986](https://nvd.nist.gov/vuln/detail/CVE-2026-156986) | Medium | 6.8 | Velociraptor allows accessing files on the server's file store using the fs accessor. To prevent access to sensitive da… |
| 2026-12-29 04:18:11 | [CVE-2026-161378](https://nvd.nist.gov/vuln/detail/CVE-2026-161378) | Medium | 4.2 | ZTE Z80 Ultra has an improper access control vulnerability in its location-related interface. Successful exploitation m… |
| 2026-12-29 04:18:11 | [CVE-2026-161379](https://nvd.nist.gov/vuln/detail/CVE-2026-161379) | Low | 3.1 | ZTE Z80 Ultra has an improper access control vulnerability in the application center's link redirection entry. Successf… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
