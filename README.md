# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 10:20 UTC

New CVEs published between 2026-12-26 09:18 UTC and 2026-12-26 10:20 UTC.

[Full CSV](data/new-cves-2026-12-26T10-20-22-401532Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 10:17:50 | [CVE-2026-152341](https://nvd.nist.gov/vuln/detail/CVE-2026-152341) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in ThemeGrill Masteriyo - LMS learning-management-system allows Cross S… |
| 2026-12-26 10:17:51 | [CVE-2026-158751](https://nvd.nist.gov/vuln/detail/CVE-2026-158751) | Medium | 6.5 | Missing Authorization vulnerability in Jose Mortellaro Freesoul Deactivate Plugins – Plugin manager and cleanup freesou… |
| 2026-12-26 10:17:51 | [CVE-2026-158772](https://nvd.nist.gov/vuln/detail/CVE-2026-158772) | High | 8.8 | Deserialization of Untrusted Data vulnerability in AtlasAiDev Text To Speech TTS Accessibility text-to-audio allows Obj… |
| 2026-12-26 10:17:52 | [CVE-2026-159106](https://nvd.nist.gov/vuln/detail/CVE-2026-159106) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Muralidharan Rama… |
| 2026-12-26 10:17:52 | [CVE-2026-159300](https://nvd.nist.gov/vuln/detail/CVE-2026-159300) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Rymera Web Co WC… |
| 2026-12-26 10:17:52 | [CVE-2026-159307](https://nvd.nist.gov/vuln/detail/CVE-2026-159307) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Rymera Web Co WC… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
