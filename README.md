# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 15:22 UTC

New CVEs published between 2026-12-31 14:23 UTC and 2026-12-31 15:22 UTC.

[Full CSV](data/new-cves-2026-12-31T15-22-59-120453Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-31 15:18:03 | [CVE-2021-46745](https://nvd.nist.gov/vuln/detail/CVE-2021-46745) | Low | 1.8 | Insufficient input validation in the AMD Secure Processor (ASP) may allow an attacker to send malformed structures caus… |
| 2026-12-31 15:18:05 | [CVE-2026-140091](https://nvd.nist.gov/vuln/detail/CVE-2026-140091) |  |  | Net::FTP versions before 3.18 for Perl accept an active mode data connection from any peer. In active mode the client l… |
| 2026-12-31 15:18:05 | [CVE-2026-160808](https://nvd.nist.gov/vuln/detail/CVE-2026-160808) |  |  | Net::FTP versions from 1.28 before 3.19 for Perl accept plaintext replies sent before the TLS handshake as TLS replies… |
| 2026-12-31 15:18:05 | [CVE-2026-160809](https://nvd.nist.gov/vuln/detail/CVE-2026-160809) |  |  | Net::NNTP versions from 3.03 before 3.19 for Perl continue in plaintext after a failed TLS handshake in new. With the S… |
| 2026-12-31 15:18:05 | [CVE-2026-160810](https://nvd.nist.gov/vuln/detail/CVE-2026-160810) |  |  | Net::SMTP versions before 3.19 for Perl allow ESMTP parameter injection via an envelope address containing >. Methods s… |
| 2026-12-31 15:18:06 | [CVE-2026-161207](https://nvd.nist.gov/vuln/detail/CVE-2026-161207) |  |  | Net::Config versions from 1.0607 before 3.19 for Perl run the user's .libnetrc file as Perl code in a set-gid process.… |
| 2026-12-31 15:18:06 | [CVE-2026-162766](https://nvd.nist.gov/vuln/detail/CVE-2026-162766) | Medium | 5.5 | A security flaw has been discovered in Dataelement BiSheng 2.6.0-fix2. This affects the function UserDao.get_user of th… |
| 2026-12-31 15:18:07 | [CVE-2026-162772](https://nvd.nist.gov/vuln/detail/CVE-2026-162772) | Medium | 6.3 | A weakness has been identified in Tencent WeKnora up to 0.9.3. This impacts an unknown function of the file docker-comp… |
| 2026-12-31 15:18:08 | [CVE-2026-162773](https://nvd.nist.gov/vuln/detail/CVE-2026-162773) | Medium | 6.3 | A security vulnerability has been detected in Tencent WeKnora up to 0.9.3. Affected is an unknown function of the file… |
| 2026-12-31 15:18:09 | [CVE-2026-162774](https://nvd.nist.gov/vuln/detail/CVE-2026-162774) | Medium | 6.3 | A vulnerability was detected in Tencent WeKnora up to 0.9.3. Affected by this vulnerability is an unknown functionality… |
| 2026-12-31 15:18:09 | [CVE-2026-163563](https://nvd.nist.gov/vuln/detail/CVE-2026-163563) | High | 7.1 | Cube-studio before 2026.11.01 contains a missing authorization vulnerability in the K8s_View API that allows authentica… |
| 2026-12-31 15:18:10 | [CVE-2026-163565](https://nvd.nist.gov/vuln/detail/CVE-2026-163565) | Medium | 6.9 | The unoserver_launcher.py component in pandora-analysis/pandora (version 1.14.1 per supplied context) fails to recover… |
| 2026-12-31 15:18:10 | [CVE-2026-163566](https://nvd.nist.gov/vuln/detail/CVE-2026-163566) | Medium | 5.3 | Jpom before 2.11.17 contains a cross-workspace information disclosure vulnerability in the whiteList() handler of White… |
| 2026-12-31 15:18:11 | [CVE-2026-163567](https://nvd.nist.gov/vuln/detail/CVE-2026-163567) | Medium | 5.3 | Jpom before 2.11.17 contains an authorization bypass vulnerability in NodeWelcomeController that allows any authenticat… |
| 2026-12-31 15:18:11 | [CVE-2026-163578](https://nvd.nist.gov/vuln/detail/CVE-2026-163578) | High | 7.1 | Jpom before 2.11.17 contains a cross-workspace authorization bypass vulnerability in ScriptController that allows authe… |
| 2026-12-31 15:18:13 | [CVE-2026-93469](https://nvd.nist.gov/vuln/detail/CVE-2026-93469) |  |  | Net::Cmd versions before 3.16 for Perl buffer server responses of any size in memory. getline collects data until a lin… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
