# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 23:20 UTC

New CVEs published between 2026-11-29 22:18 UTC and 2026-11-29 23:20 UTC.

[Full CSV](data/new-cves-2026-11-29T23-20-37-51122Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 23:17:00 | [CVE-2026-138257](https://nvd.nist.gov/vuln/detail/CVE-2026-138257) |  |  | HTTP::Message::Signature versions before 0.0.4 for Perl do not limit the number of public keys read from a signatures d… |
| 2026-11-29 23:17:00 | [CVE-2026-138258](https://nvd.nist.gov/vuln/detail/CVE-2026-138258) |  |  | HTTP::Message::Signature versions before 0.1.1 for Perl download public keys from a client-named host without a respons… |
| 2026-11-29 23:17:00 | [CVE-2026-138259](https://nvd.nist.gov/vuln/detail/CVE-2026-138259) |  |  | HTTP::Message::Signature versions from 0.1.0 before 0.1.1 for Perl decompress a downloaded signatures directory without… |
| 2026-11-29 23:17:00 | [CVE-2026-138329](https://nvd.nist.gov/vuln/detail/CVE-2026-138329) | Low | 2.1 | A vulnerability was determined in jackwener OpenCLI up to 1.8.8. This issue affects the function installSinglePlugin/in… |
| 2026-11-29 23:17:00 | [CVE-2026-138330](https://nvd.nist.gov/vuln/detail/CVE-2026-138330) | Low | 1.9 | A vulnerability was identified in Anil-matcha open-duet up to 0.8.1. Impacted is the function classify_bash_command of… |
| 2026-11-29 23:17:01 | [CVE-2026-138331](https://nvd.nist.gov/vuln/detail/CVE-2026-138331) | Medium | 5.5 | A security flaw has been discovered in GopeedLab Gopeed up to 2.0.0-beta.3. The affected element is the function DoProx… |
| 2026-11-29 23:17:01 | [CVE-2026-138332](https://nvd.nist.gov/vuln/detail/CVE-2026-138332) | Medium | 5.5 | A weakness has been identified in xlang-ai OpenAgents up to ff2e46440699af1324eb25655b622c4a131265bb. The impacted elem… |
| 2026-11-29 23:17:01 | [CVE-2026-138443](https://nvd.nist.gov/vuln/detail/CVE-2026-138443) | Low | 2.3 | uvwt agentdock through 1.2.0 contains a missing authentication vulnerability in the GET /context endpoint that allows a… |
| 2026-11-29 23:17:01 | [CVE-2026-138444](https://nvd.nist.gov/vuln/detail/CVE-2026-138444) | High | 8.4 | CHGNet through 0.4.2 contains an insecure deserialization vulnerability that allows attackers to execute code because C… |
| 2026-11-29 23:17:01 | [CVE-2026-138445](https://nvd.nist.gov/vuln/detail/CVE-2026-138445) | Critical | 9.4 | Umami through 3.5.0 contains an sql injection vulnerability that allows share token holders or authenticated users to i… |
| 2026-11-29 23:17:02 | [CVE-2026-40558](https://nvd.nist.gov/vuln/detail/CVE-2026-40558) |  |  | Net::FTP versions before 3.17 for Perl connect the passive data channel to the address named in the server's PASV reply… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
