# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 06:18 UTC

New CVEs published between 2026-12-26 05:18 UTC and 2026-12-26 06:18 UTC.

[Full CSV](data/new-cves-2026-12-26T06-18-45-982091Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 05:19:56 | [CVE-2026-100226](https://nvd.nist.gov/vuln/detail/CVE-2026-100226) | High | 7.8 | In Input Leap (aka input-leap) through 3.0.3 on Windows, local users can execute commands as NT AUTHORITY\SYSTEM becaus… |
| 2026-12-26 05:19:59 | [CVE-2026-50319](https://nvd.nist.gov/vuln/detail/CVE-2026-50319) | Medium | 6.1 | A missing authentication vulnerability in the Stellar Cyber Agent Sensor before 6.4.0 allows a local low-privileged use… |
| 2026-12-26 05:19:59 | [CVE-2026-50320](https://nvd.nist.gov/vuln/detail/CVE-2026-50320) | Low | 3.3 | Insecure storage of sensor registration metadata in the Stellar Cyber Agent Sensor for Windows before 6.4.0 allows a lo… |
| 2026-12-26 05:19:59 | [CVE-2026-71196](https://nvd.nist.gov/vuln/detail/CVE-2026-71196) | High | 8.3 | In OpenStack Glance before 32.0.1, the web-download image import method does not restrict destination hosts by default.… |
| 2026-12-26 05:20:00 | [CVE-2026-78120](https://nvd.nist.gov/vuln/detail/CVE-2026-78120) | High | 7.5 | In HAProxy through 3.4.2, an out-of-bounds write occurs because sample converters advance the sample's data pointer (sm… |
| 2026-12-26 05:20:00 | [CVE-2026-90661](https://nvd.nist.gov/vuln/detail/CVE-2026-90661) | Low | 3.3 | An "Insertion of sensitive information into a log file" issue in the Stellar Cyber Agent Sensor for Windows before 6.6.… |
| 2026-12-26 05:20:00 | [CVE-2026-90662](https://nvd.nist.gov/vuln/detail/CVE-2026-90662) | Medium | 6.1 | Incorrect permission assignment on the sensor configuration directory in the Stellar Cyber Agent Sensor for Windows bef… |
| 2026-12-26 05:20:01 | [CVE-2026-90663](https://nvd.nist.gov/vuln/detail/CVE-2026-90663) | Medium | 5.5 | A protection mechanism failure in the local management and control channel of the Stellar Cyber Agent Sensor for Window… |
| 2026-12-26 05:20:01 | [CVE-2026-90664](https://nvd.nist.gov/vuln/detail/CVE-2026-90664) | Medium | 5.5 | An "exposure of sensitive information to an unauthorized actor" issue in the Stellar Cyber Agent Sensor for Windows bef… |
| 2026-12-26 05:20:01 | [CVE-2026-90665](https://nvd.nist.gov/vuln/detail/CVE-2026-90665) | High | 8.2 | OS command injection in the Stellar Cyber Agent Sensor for Windows before 6.6.0 allows a local attacker who can modify… |
| 2026-12-26 06:17:20 | [CVE-2026-105084](https://nvd.nist.gov/vuln/detail/CVE-2026-105084) | Critical | 9.1 | translate5 before 7.40.6 enables an obsolete worker API endpoint for background processing. |
| 2026-12-26 06:17:27 | [CVE-2026-71197](https://nvd.nist.gov/vuln/detail/CVE-2026-71197) | High | 7.0 | In OpenStack Glance before 32.0.1, the web-download URI validator does not resolve hostnames before checking them again… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
