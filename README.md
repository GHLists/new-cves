# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 18:19 UTC

New CVEs published between 2026-12-18 17:18 UTC and 2026-12-18 18:19 UTC.

[Full CSV](data/new-cves-2026-12-18T18-19-51-436698Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-18 18:18:45 | [CVE-2026-102526](https://nvd.nist.gov/vuln/detail/CVE-2026-102526) | High | 8.1 | Application ActivityPub is an implementation of the ActivityPub protocol for XWiki. Starting in version 1.5 and prior t… |
| 2026-12-18 18:18:48 | [CVE-2026-130084](https://nvd.nist.gov/vuln/detail/CVE-2026-130084) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. Reason: This candidate was issued in error. Notes: All… |
| 2026-12-18 18:18:48 | [CVE-2026-132558](https://nvd.nist.gov/vuln/detail/CVE-2026-132558) | Low | 2.1 | Temporal Server authorizes the OperatorService operations AddSearchAttributes and RemoveSearchAttributes as namespace-s… |
| 2026-12-18 18:18:51 | [CVE-2026-137003](https://nvd.nist.gov/vuln/detail/CVE-2026-137003) | High | 8.7 | Temporal Server does not apply its internode TLS settings to the HTTP API port of the internal frontend service, which… |
| 2026-12-18 18:19:07 | [CVE-2026-152331](https://nvd.nist.gov/vuln/detail/CVE-2026-152331) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pepro Dev. Group… |
| 2026-12-18 18:19:07 | [CVE-2026-152332](https://nvd.nist.gov/vuln/detail/CVE-2026-152332) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pepro Dev. Group… |
| 2026-12-18 18:19:07 | [CVE-2026-152337](https://nvd.nist.gov/vuln/detail/CVE-2026-152337) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Booknetic Booknet… |
| 2026-12-18 18:19:14 | [CVE-2026-153640](https://nvd.nist.gov/vuln/detail/CVE-2026-153640) |  |  | tecnick tcpdf <6.9.3 is vulnerable to Deserialization of Untrusted Data. |
| 2026-12-18 18:19:14 | [CVE-2026-153641](https://nvd.nist.gov/vuln/detail/CVE-2026-153641) |  |  | tecnick tcpdf <6.9.1 is vulnerable to Directory Traversal. |
| 2026-12-18 18:19:17 | [CVE-2026-155266](https://nvd.nist.gov/vuln/detail/CVE-2026-155266) | High | 8.5 | hiyouga/llamafactory deserializes pickle objects insecurely, which can invoke any arbitrary Python callables named in t… |
| 2026-12-18 18:19:18 | [CVE-2026-155336](https://nvd.nist.gov/vuln/detail/CVE-2026-155336) | Medium | 6.8 | Vim is an open source, command line text editor. Prior to 9.2.1543, a crafted spell file with a shared node reference w… |
| 2026-12-18 18:19:18 | [CVE-2026-155352](https://nvd.nist.gov/vuln/detail/CVE-2026-155352) | Low | 1.9 | A flaw was found in shim. When boot image loading fails, improper error handling leaves system protocol handlers regist… |
| 2026-12-18 18:19:19 | [CVE-2026-155735](https://nvd.nist.gov/vuln/detail/CVE-2026-155735) | Medium | 4.6 | A flaw was found in Dogtag PKI. An authenticated user with permissions to create user accounts can embed malicious scri… |
| 2026-12-18 18:19:19 | [CVE-2026-155736](https://nvd.nist.gov/vuln/detail/CVE-2026-155736) | Medium | 5.3 | A flaw was found in Dogtag PKI within its Automated Certificate Management Environment (ACME) responder. Specific endpo… |
| 2026-12-18 18:19:19 | [CVE-2026-155762](https://nvd.nist.gov/vuln/detail/CVE-2026-155762) | Medium | 5.1 | Lexar F35 Pro exposes a user password in plaintext over USB. An attacker with physical possession of a drive can obtain… |
| 2026-12-18 18:19:19 | [CVE-2026-155765](https://nvd.nist.gov/vuln/detail/CVE-2026-155765) | Medium | 5.5 | A flaw was found in Edinburgh Speech Tools (speech-tools). Waveform loaders in EST_wave_io.cc use unchecked header samp… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
