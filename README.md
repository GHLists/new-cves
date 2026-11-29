# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 16:18 UTC

New CVEs published between 2026-11-29 15:20 UTC and 2026-11-29 16:18 UTC.

[Full CSV](data/new-cves-2026-11-29T16-18-35-446697Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 16:17:50 | [CVE-2015-20131](https://nvd.nist.gov/vuln/detail/CVE-2015-20131) | High | 7.1 | D-Link DIR-820L rev A before 1.06B02 and rev B before 2.03B01 contain a missing authentication vulnerability in the ncc… |
| 2026-11-29 16:17:51 | [CVE-2017-20292](https://nvd.nist.gov/vuln/detail/CVE-2017-20292) | Critical | 9.3 | Cerio DT-300N CenOS 3.0 firmware through 1.1.12 contains an undocumented operator web account with hard-coded default p… |
| 2026-11-29 16:17:51 | [CVE-2026-138282](https://nvd.nist.gov/vuln/detail/CVE-2026-138282) | High | 7.7 | A vulnerability was identified in Tenda FH1201 1.2.0.19(946). This affects the function TendaAte of the file /goform/at… |
| 2026-11-29 16:17:53 | [CVE-2026-138283](https://nvd.nist.gov/vuln/detail/CVE-2026-138283) | Medium | 5.5 | A security flaw has been discovered in Tenda FH1201 1.2.0.19(946). This vulnerability affects the function UploadCfg of… |
| 2026-11-29 16:17:54 | [CVE-2026-138284](https://nvd.nist.gov/vuln/detail/CVE-2026-138284) | High | 7.7 | A weakness has been identified in Tenda FH1201 1.2.0.19(946). This issue affects the function authSecurityHandler of th… |
| 2026-11-29 16:17:55 | [CVE-2026-138285](https://nvd.nist.gov/vuln/detail/CVE-2026-138285) | High | 7.7 | A security vulnerability has been detected in Tenda FH1201 1.2.0.19(946). Impacted is the function webCgiGetUploadFile… |
| 2026-11-29 16:17:55 | [CVE-2026-138382](https://nvd.nist.gov/vuln/detail/CVE-2026-138382) | High | 7.3 | Open Asset Import Library (assimp) 5.3.0 through 6.0.6 contains a use-after-free and double free vulnerability in the I… |
| 2026-11-29 16:17:55 | [CVE-2026-138383](https://nvd.nist.gov/vuln/detail/CVE-2026-138383) | Low | 2.3 | Gokapi 2.2.4 contains an incomplete fix for CVE-2026-30961 that allows guests holding file request links to bypass the… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
