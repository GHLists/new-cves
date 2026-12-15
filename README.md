# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 03:20 UTC

New CVEs published between 2026-12-15 02:21 UTC and 2026-12-15 03:20 UTC.

[Full CSV](data/new-cves-2026-12-15T03-20-43-137672Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 03:17:50 | [CVE-2026-124634](https://nvd.nist.gov/vuln/detail/CVE-2026-124634) | High | 8.8 | A buffer overflow vulnerability in the ZDP attribute processing function of Zyxel GS1900-8 switch firmware versions thr… |
| 2026-12-15 03:17:51 | [CVE-2026-127228](https://nvd.nist.gov/vuln/detail/CVE-2026-127228) | High | 7.2 | The control interface of the device requires no pairing, bonding, or encryption when receiving commands. Any BLE centra… |
| 2026-12-15 03:17:51 | [CVE-2026-127229](https://nvd.nist.gov/vuln/detail/CVE-2026-127229) | High | 8.7 | The firmware update mechanism uses the standard WCH ISP protocol, which has no field for a signature or digest; its ver… |
| 2026-12-15 03:17:51 | [CVE-2026-127230](https://nvd.nist.gov/vuln/detail/CVE-2026-127230) | High | 7.2 | The device accepts control commands without any authentication or integrity protection. An attacker can craft arbitrary… |
| 2026-12-15 03:17:52 | [CVE-2026-138338](https://nvd.nist.gov/vuln/detail/CVE-2026-138338) | Medium | 5.3 | In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before 1.22.4, an attacker can circumvent the account lockout system by… |
| 2026-12-15 03:17:52 | [CVE-2026-151456](https://nvd.nist.gov/vuln/detail/CVE-2026-151456) | Low | 2.1 | A weakness has been identified in Venipa ytmdesktop2 up to 1.9.1. This impacts the function requireAuth of the file app… |
| 2026-12-15 03:17:52 | [CVE-2026-151457](https://nvd.nist.gov/vuln/detail/CVE-2026-151457) | Medium | 5.5 | A security vulnerability has been detected in Venipa ytmdesktop2 up to 1.9.1. Affected is the function startApiServer o… |
| 2026-12-15 03:17:52 | [CVE-2026-151463](https://nvd.nist.gov/vuln/detail/CVE-2026-151463) | Medium | 5.5 | A vulnerability was detected in rhysmorgan134 react-carplay up to 4.0.5. Affected by this vulnerability is the function… |
| 2026-12-15 03:17:53 | [CVE-2026-151464](https://nvd.nist.gov/vuln/detail/CVE-2026-151464) | Medium | 5.5 | A flaw has been found in rhysmorgan134 react-carplay up to 4.0.5. Affected by this issue is the function sendSettings o… |
| 2026-12-15 03:17:53 | [CVE-2026-151470](https://nvd.nist.gov/vuln/detail/CVE-2026-151470) | Medium | 5.5 | A vulnerability has been found in oretnom23 php-travel-agency-system up to 4e28b8f84d72420373dd15c3ae32900beb7e0635. Th… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
