# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 19:18 UTC

New CVEs published between 2026-11-29 18:18 UTC and 2026-11-29 19:18 UTC.

[Full CSV](data/new-cves-2026-11-29T19-18-44-394706Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 19:16:57 | [CVE-2026-138297](https://nvd.nist.gov/vuln/detail/CVE-2026-138297) | Low | 2.1 | A vulnerability was detected in MayDay-wpf snow-cli up to 0.9.14. This issue affects the function checkAndApproveTools… |
| 2026-11-29 19:16:57 | [CVE-2026-138298](https://nvd.nist.gov/vuln/detail/CVE-2026-138298) | Low | 1.9 | A flaw has been found in MayDay-wpf snow-cli up to 0.9.14. Impacted is the function executeTeammate of the file source/… |
| 2026-11-29 19:17:00 | [CVE-2026-138304](https://nvd.nist.gov/vuln/detail/CVE-2026-138304) | Medium | 5.5 | A security vulnerability has been detected in Espruino up to 2v29. Affected by this issue is the function matchhere of… |
| 2026-11-29 19:17:00 | [CVE-2026-138305](https://nvd.nist.gov/vuln/detail/CVE-2026-138305) | Low | 1.9 | A vulnerability was detected in Espruino up to 2v29. This affects the function jsfReadFile of the file src/jsflash.c of… |
| 2026-11-29 19:17:01 | [CVE-2026-138306](https://nvd.nist.gov/vuln/detail/CVE-2026-138306) | Medium | 5.5 | A flaw has been found in Youzan ZanProxy up to 5.1.0. This vulnerability affects the function Add of the file src/core/… |
| 2026-11-29 19:17:01 | [CVE-2026-138404](https://nvd.nist.gov/vuln/detail/CVE-2026-138404) | Medium | 6.3 | With Debug or CommLog on, psqlODBC writes its log files to a shared directory under predictable names. By default that… |
| 2026-11-29 19:17:02 | [CVE-2026-138405](https://nvd.nist.gov/vuln/detail/CVE-2026-138405) | Medium | 5.0 | Before psqlODBC writes a connection string to its debug log, it masks the password. It masked only a keyword written ex… |
| 2026-11-29 19:17:02 | [CVE-2026-138406](https://nvd.nist.gov/vuln/detail/CVE-2026-138406) | High | 7.3 | psqlODBC uses pgenlist.dll, which is installed with the driver, for MSDTC enlistment. It loads the DLL the first time a… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
