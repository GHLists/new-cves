# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 02:18 UTC

New CVEs published between 2026-12-14 01:18 UTC and 2026-12-14 02:18 UTC.

[Full CSV](data/new-cves-2026-12-14T02-18-52-442665Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 02:17:42 | [CVE-2026-150780](https://nvd.nist.gov/vuln/detail/CVE-2026-150780) | Medium | 6.9 | A security flaw has been discovered in yuzutech kroki up to 0.34.0. This issue affects some unknown processing of the f… |
| 2026-12-14 02:17:42 | [CVE-2026-150781](https://nvd.nist.gov/vuln/detail/CVE-2026-150781) | Medium | 5.5 | A weakness has been identified in Sakar1601 College-management-system up to 5137e943442677ee08d32b5b329c8794b8eb0631. I… |
| 2026-12-14 02:17:43 | [CVE-2026-150782](https://nvd.nist.gov/vuln/detail/CVE-2026-150782) | Low | 2.1 | A security vulnerability has been detected in py-vobject vobject up to 0.9.10. The affected element is the function get… |
| 2026-12-14 02:17:43 | [CVE-2026-150783](https://nvd.nist.gov/vuln/detail/CVE-2026-150783) | Medium | 5.5 | A vulnerability was detected in itsourcecode Laundry Management System 1.0. The impacted element is an unknown function… |
| 2026-12-14 02:17:44 | [CVE-2026-151147](https://nvd.nist.gov/vuln/detail/CVE-2026-151147) | High | 7.1 | Pangolin 1.25.0-rc.0 before 1.28.0 contains an inefficient regular expression complexity vulnerability in matchesPath()… |
| 2026-12-14 02:17:44 | [CVE-2026-151148](https://nvd.nist.gov/vuln/detail/CVE-2026-151148) | Medium | 5.3 | CodesWhat drydock before 1.9.0-rc.12 contains a reliance on untrusted inputs vulnerability that allows image publishers… |
| 2026-12-14 02:17:44 | [CVE-2026-151149](https://nvd.nist.gov/vuln/detail/CVE-2026-151149) | Medium | 6.9 | pickleDB 1.0 before 1.6.1 contains a link following vulnerability in PickleDB.save() that allows local attackers to ove… |
| 2026-12-14 02:17:44 | [CVE-2026-151150](https://nvd.nist.gov/vuln/detail/CVE-2026-151150) | Medium | 5.1 | Twenty 1.19.0 through 2.71.2 contains a cross-site scripting vulnerability in validateRedirectUri() that allows unauthe… |
| 2026-12-14 02:17:45 | [CVE-2026-151151](https://nvd.nist.gov/vuln/detail/CVE-2026-151151) | High | 7.5 | Dropbear 2026.90 before 2026.95 contains an incorrect permission assignment vulnerability in the scp client sink() func… |
| 2026-12-14 02:17:46 | [CVE-2026-151152](https://nvd.nist.gov/vuln/detail/CVE-2026-151152) | High | 7.1 | pypiserver through 2.4.3 contains a cross-site request forgery vulnerability in the update() handler for POST / that al… |
| 2026-12-14 02:17:46 | [CVE-2026-151153](https://nvd.nist.gov/vuln/detail/CVE-2026-151153) | High | 8.7 | ImageMagick before 6.9.13-63 and 7.x before 7.1.2-38 contains an infinite loop vulnerability in ReadFITSImage() in code… |
| 2026-12-14 02:17:46 | [CVE-2026-151154](https://nvd.nist.gov/vuln/detail/CVE-2026-151154) | Critical | 9.3 | FusionPBX through 5.6.5 contains an OS command injection vulnerability in the inbound fax hangup hook hangup_rx.lua tha… |
| 2026-12-14 02:17:46 | [CVE-2026-151155](https://nvd.nist.gov/vuln/detail/CVE-2026-151155) | Critical | 9.2 | NASA SBN-Client through v1.0_cfe_6.7 contains a stack-based buffer overflow vulnerability in recv_msg() and ingest_app_… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
