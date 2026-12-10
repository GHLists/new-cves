# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-10 03:21 UTC

New CVEs published between 2026-12-10 02:18 UTC and 2026-12-10 03:21 UTC.

[Full CSV](data/new-cves-2026-12-10T03-21-47-530839Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-10 03:17:29 | [CVE-2026-147814](https://nvd.nist.gov/vuln/detail/CVE-2026-147814) | High | 7.0 | JetBackup plugin for WordPress before 3.1.25.1.5 contains a path traversal vulnerability in Imported::getRealPath() tha… |
| 2026-12-10 03:17:29 | [CVE-2026-147815](https://nvd.nist.gov/vuln/detail/CVE-2026-147815) | Medium | 6.9 | JetBackup plugin for WordPress before 3.1.25.1.5 contains a path traversal vulnerability in Snapshot::importMeta() that… |
| 2026-12-10 03:17:29 | [CVE-2026-147816](https://nvd.nist.gov/vuln/detail/CVE-2026-147816) | Medium | 6.9 | JetBackup plugin for WordPress before 3.1.25.1.5 contains a link following vulnerability that allows an authenticated W… |
| 2026-12-10 03:17:29 | [CVE-2026-147817](https://nvd.nist.gov/vuln/detail/CVE-2026-147817) | High | 7.0 | JetBackup plugin for WordPress before 3.1.25.1.5 contains a path traversal vulnerability in the legacy SGB (BackupGuard… |
| 2026-12-10 03:17:30 | [CVE-2026-149048](https://nvd.nist.gov/vuln/detail/CVE-2026-149048) | Low | 2.1 | A vulnerability was identified in omec-project amf up to 3.3.2. This impacts the function Decode of the file nas/nas_se… |
| 2026-12-10 03:17:31 | [CVE-2026-149119](https://nvd.nist.gov/vuln/detail/CVE-2026-149119) | Low | 1.9 | A vulnerability was detected in PrismorSec Prismor up to 1.68.4. Affected by this vulnerability is the function _resolv… |
| 2026-12-10 03:17:31 | [CVE-2026-149219](https://nvd.nist.gov/vuln/detail/CVE-2026-149219) | High | 8.7 | D-Link DIR-820L rev B1 firmware 2.02B04 through 2.03B01 contains a NULL pointer dereference vulnerability in the jjhttp… |
| 2026-12-10 03:17:31 | [CVE-2026-149220](https://nvd.nist.gov/vuln/detail/CVE-2026-149220) | High | 7.1 | D-Link DIR-865L rev A1 firmware 1.08B01 through 1.20B01 beta01 contains an incorrect authorization vulnerability in the… |
| 2026-12-10 03:17:31 | [CVE-2026-149221](https://nvd.nist.gov/vuln/detail/CVE-2026-149221) | Medium | 6.3 | D-Link DCS-5030L rev A1 firmware 1.06.02 through 1.07.02 contains an authentication bypass by capture-replay vulnerabil… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
