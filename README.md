# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 13:18 UTC

New CVEs published between 2026-12-28 12:21 UTC and 2026-12-28 13:18 UTC.

[Full CSV](data/new-cves-2026-12-28T13-18-41-233257Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 13:18:07 | [CVE-2026-137904](https://nvd.nist.gov/vuln/detail/CVE-2026-137904) |  |  | Insufficient rate-limiting of server-initiated HTTP/2 stream resets in the HTTP/2 server transport (httpcore5-h2 module… |
| 2026-12-28 13:18:08 | [CVE-2026-141098](https://nvd.nist.gov/vuln/detail/CVE-2026-141098) |  |  | In Apache Calcite Avatica, the server-side JdbcMeta resolved statements by their statement id alone and did not verify… |
| 2026-12-28 13:18:08 | [CVE-2026-151086](https://nvd.nist.gov/vuln/detail/CVE-2026-151086) |  |  | Heap-based buffer overflow vulnerability in Apache Perl. This issue affects Apache Perl: from 1.99_11 through 2.0.14. U… |
| 2026-12-28 13:18:08 | [CVE-2026-154396](https://nvd.nist.gov/vuln/detail/CVE-2026-154396) |  |  | Arbitrary Perl code execution vulnerability in Apache Perl. This issue affects Apache Perl: from 1.99_09 through 2.0.14… |
| 2026-12-28 13:18:09 | [CVE-2026-154397](https://nvd.nist.gov/vuln/detail/CVE-2026-154397) |  |  | Arbitrary shell command execution vulnerability in Apache Perl. This issue affects Apache Perl: from 1.99_09 through 2.… |
| 2026-12-28 13:18:09 | [CVE-2026-154398](https://nvd.nist.gov/vuln/detail/CVE-2026-154398) |  |  | Arbitrary file overwrite vulnerability in Apache Perl. This issue affects Apache Perl: from 1.99_09 through 2.0.14. Use… |
| 2026-12-28 13:18:10 | [CVE-2026-158930](https://nvd.nist.gov/vuln/detail/CVE-2026-158930) | High | 8.7 | Joomla Extension - vcmb.fr - Missing authorization in the XLSX export in ContentBuilder NG extension 6.1.3-6.1.22.5 - T… |
| 2026-12-28 13:18:10 | [CVE-2026-158931](https://nvd.nist.gov/vuln/detail/CVE-2026-158931) | High | 8.8 | Joomla Extension - vcmb.fr - Missing authorization for direct storage access in ContentBuilder NG extension 6.1.8-6.1.2… |
| 2026-12-28 13:18:10 | [CVE-2026-158963](https://nvd.nist.gov/vuln/detail/CVE-2026-158963) | Medium | 6.3 | Joomla Extension - vcmb.fr - Access restrictions bypass through request-controlled preview state in ContentBuilder NG e… |
| 2026-12-28 13:18:11 | [CVE-2026-158964](https://nvd.nist.gov/vuln/detail/CVE-2026-158964) | Medium | 5.3 | Joomla Extension - vcmb.fr - Disclosure of field values of other users in API filter lists in ContentBuilder NG extensi… |
| 2026-12-28 13:18:14 | [CVE-2026-19242](https://nvd.nist.gov/vuln/detail/CVE-2026-19242) | High | 7.4 | Use of Hard-coded Credentials vulnerability in Vadi Kurumsal Bilgi Sistemleri Digismart allows Read Sensitive Constants… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
