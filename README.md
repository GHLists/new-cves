# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 21:19 UTC

New CVEs published between 2026-12-03 20:21 UTC and 2026-12-03 21:19 UTC.

[Full CSV](data/new-cves-2026-12-03T21-19-21-419968Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 21:17:52 | [CVE-2026-108183](https://nvd.nist.gov/vuln/detail/CVE-2026-108183) | Critical | 9.8 | IBM i 7.3, 7.4, 7.5, and 7.6 could allow an unauthenticated remote attacker to execute arbitrary commands in Advanced J… |
| 2026-12-03 21:17:53 | [CVE-2026-111268](https://nvd.nist.gov/vuln/detail/CVE-2026-111268) | Medium | 5.3 | Insufficient validation of Z-Wave SUC Node ID notifications in Silicon Labs Z-Wave SDK VERSION 8.1.1 and earlier may al… |
| 2026-12-03 21:17:53 | [CVE-2026-112767](https://nvd.nist.gov/vuln/detail/CVE-2026-112767) | High | 7.0 | A privileged executable search-path vulnerability in the UpdateParam.bat script included with Silicon Labs CP210x Unive… |
| 2026-12-03 21:18:00 | [CVE-2026-141356](https://nvd.nist.gov/vuln/detail/CVE-2026-141356) | High | 8.2 | apko versions before 1.5.6 and melange versions before 0.66.1 can expose HTTP Basic Authentication credentials embedded… |
| 2026-12-03 21:18:04 | [CVE-2026-143935](https://nvd.nist.gov/vuln/detail/CVE-2026-143935) | High | 8.5 | A vulnerability has been found in Edimax BR-6208AC 1.03. This affects the function formWlbasic of the file /goform/form… |
| 2026-12-03 21:18:06 | [CVE-2026-144226](https://nvd.nist.gov/vuln/detail/CVE-2026-144226) | Medium | 6.8 | Incorrect default permissions in the local data stores in Kiro Crew before 0.9.0 on macOS and Linux might allow a local… |
| 2026-12-03 21:18:08 | [CVE-2026-144272](https://nvd.nist.gov/vuln/detail/CVE-2026-144272) | Medium | 6.1 | osTicket before 1.17.9 and 1.18.x before 1.18.5 contains an incorrect authorization vulnerability in Ticket::manageMerg… |
| 2026-12-03 21:18:12 | [CVE-2026-144425](https://nvd.nist.gov/vuln/detail/CVE-2026-144425) | High | 8.2 | In melange versions 0.46.0 through 0.66.0, melange initramfs can log credentials embedded in APK repository and keyring… |
| 2026-12-03 21:18:12 | [CVE-2026-144437](https://nvd.nist.gov/vuln/detail/CVE-2026-144437) | High | 8.7 | PAPPL through 1.4.13 contains a divide-by-zero vulnerability in papplJobFilterImage() in pappl/job-filter.c that allows… |
| 2026-12-03 21:18:13 | [CVE-2026-144438](https://nvd.nist.gov/vuln/detail/CVE-2026-144438) | High | 8.7 | PAPPL 1.2.0 through 1.4.13 contains an integer overflow vulnerability in papplJobFilterImage() in pappl/job-filter.c wh… |
| 2026-12-03 21:18:13 | [CVE-2026-144440](https://nvd.nist.gov/vuln/detail/CVE-2026-144440) | Medium | 6.9 | Medusa 2.0.0 before 2.22.5 contains a prototype pollution vulnerability in remoteQueryObjectFromString() in packages/co… |
| 2026-12-03 21:18:13 | [CVE-2026-144441](https://nvd.nist.gov/vuln/detail/CVE-2026-144441) | High | 8.7 | Medusa 2.0.0 before 2.18.0 contains a prototype pollution vulnerability in buildOrder() in packages/core/utils/src/comm… |
| 2026-12-03 21:18:14 | [CVE-2026-84216](https://nvd.nist.gov/vuln/detail/CVE-2026-84216) | Medium | 4.3 | IBM Guardium Data Protection 12.1 and 12.2 could allow a remote authenticated attacker to cause a denial of service due… |
| 2026-12-03 21:18:14 | [CVE-2026-91207](https://nvd.nist.gov/vuln/detail/CVE-2026-91207) | Medium | 6.1 | IBM i 7.3, 7.4, 7.5, and 7.6 is vulnerable to an authenticated attacker gaining elevated privileges on the system due t… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
