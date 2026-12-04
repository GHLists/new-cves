# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 03:20 UTC

New CVEs published between 2026-12-04 02:18 UTC and 2026-12-04 03:20 UTC.

[Full CSV](data/new-cves-2026-12-04T03-20-44-146209Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 03:17:03 | [CVE-2026-105101](https://nvd.nist.gov/vuln/detail/CVE-2026-105101) | High | 8.8 | An OS command injection vulnerability in the ping diagnostic function (InternetState.java) in Elinktek UZ801 4G LTE USB… |
| 2026-12-04 03:17:04 | [CVE-2026-105102](https://nvd.nist.gov/vuln/detail/CVE-2026-105102) | High | 8.8 | An authentication bypass vulnerability in the Boa web interface of BDCOM routers allows unauthenticated attackers to do… |
| 2026-12-04 03:17:04 | [CVE-2026-105103](https://nvd.nist.gov/vuln/detail/CVE-2026-105103) | Critical | 9.8 | A backdoor in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows the manufacturer to… |
| 2026-12-04 03:17:04 | [CVE-2026-105104](https://nvd.nist.gov/vuln/detail/CVE-2026-105104) | Critical | 9.8 | Use of hard-coded credentials in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows… |
| 2026-12-04 03:17:04 | [CVE-2026-105108](https://nvd.nist.gov/vuln/detail/CVE-2026-105108) | Medium | 6.8 | An OS command injection vulnerability in the diagnostic utilities (Ping6, Tracert, Ping, Tracert6) of BDCOM routers wit… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
