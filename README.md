# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-17 22:19 UTC

New CVEs published between 2026-12-17 21:19 UTC and 2026-12-17 22:19 UTC.

[Full CSV](data/new-cves-2026-12-17T22-19-18-210067Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-17 22:17:56 | [CVE-2026-123793](https://nvd.nist.gov/vuln/detail/CVE-2026-123793) | Critical | 9.3 | An unauthenticated attacker can fully view and modify the device's network and Modbus configuration through unprotected… |
| 2026-12-17 22:17:56 | [CVE-2026-125131](https://nvd.nist.gov/vuln/detail/CVE-2026-125131) | Medium | 6.9 | Affected versions of DCMTK do not release previously allocated memory when an A-ASSOCIATE request contains duplicate Us… |
| 2026-12-17 22:18:06 | [CVE-2026-147536](https://nvd.nist.gov/vuln/detail/CVE-2026-147536) | Critical | 9.3 | In all versions of Crebri ERP, an unauthenticated attacker can access the password reset token for any user allowing th… |
| 2026-12-17 22:18:07 | [CVE-2026-147700](https://nvd.nist.gov/vuln/detail/CVE-2026-147700) | High | 8.3 | The dsrcts_server service listens on TCP port 8887 without authentication. It accepts a port number and data from netwo… |
| 2026-12-17 22:18:07 | [CVE-2026-147701](https://nvd.nist.gov/vuln/detail/CVE-2026-147701) | High | 8.8 | The dsrcts_server service listens on TCP port 8887 and exposes critical file creation functionality without requiring a… |
| 2026-12-17 22:18:07 | [CVE-2026-147761](https://nvd.nist.gov/vuln/detail/CVE-2026-147761) | Critical | 9.4 | The Tozed ZLT X300 5G CPE router contains an OS command injection vulnerability in the TR-069/CWMP client daemon. A spe… |
| 2026-12-17 22:18:13 | [CVE-2026-154293](https://nvd.nist.gov/vuln/detail/CVE-2026-154293) | Critical | 9.2 | XStream's RecordConverter incorrectly bypasses the configured type-permission whitelist when deserializing XML into Jav… |
| 2026-12-17 22:18:13 | [CVE-2026-154294](https://nvd.nist.gov/vuln/detail/CVE-2026-154294) | High | 8.7 | A flaw in XStream’s collectionUpdateLimit defense mechanism allows attackers to bypass the Denial of Service guard and… |
| 2026-12-17 22:18:13 | [CVE-2026-154491](https://nvd.nist.gov/vuln/detail/CVE-2026-154491) | Medium | 4.8 | Vim is an open source, command line text editor. Prior to 9.2.1540, the C omni-completion script runtime/autoload/ccomp… |
| 2026-12-17 22:18:15 | [CVE-2026-155334](https://nvd.nist.gov/vuln/detail/CVE-2026-155334) | Medium | 6.8 | Vim is an open source, command line text editor. Prior to 9.2.1541, when the output of a job running in a terminal wind… |
| 2026-12-17 22:18:15 | [CVE-2026-86072](https://nvd.nist.gov/vuln/detail/CVE-2026-86072) | High | 7.1 | Kata Containers is an open source implementation of lightweight Virtual Machines (VMs) that perform like containers. In… |
| 2026-12-17 22:18:16 | [CVE-2026-93417](https://nvd.nist.gov/vuln/detail/CVE-2026-93417) | Critical | 9.0 | Kata Containers is an open source implementation of lightweight Virtual Machines (VMs) that perform like containers. In… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
