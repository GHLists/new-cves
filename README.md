# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 15:21 UTC

New CVEs published between 2026-12-15 14:20 UTC and 2026-12-15 15:21 UTC.

[Full CSV](data/new-cves-2026-12-15T15-21-29-338757Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 15:17:48 | [CVE-2025-33021](https://nvd.nist.gov/vuln/detail/CVE-2025-33021) | Critical | 10.0 | An input validation vulnerability was discovered in ZTS' CLI and SFTP Log Services. The vulnerability could potentially… |
| 2026-12-15 15:17:50 | [CVE-2025-52932](https://nvd.nist.gov/vuln/detail/CVE-2025-52932) | Medium | 6.4 | Path traversal vulnerability was discovered in ZTS CLIserver filesystem, potentially allowing arbitrary file uploads to… |
| 2026-12-15 15:17:55 | [CVE-2026-112932](https://nvd.nist.gov/vuln/detail/CVE-2026-112932) | High | 7.8 | The led_write_channels() system call verifier z_vrfy_led_write_channels() in drivers/led/led_handlers.c checked the dev… |
| 2026-12-15 15:17:57 | [CVE-2026-115818](https://nvd.nist.gov/vuln/detail/CVE-2026-115818) | High | 7.1 | Missing Authorization vulnerability in the Permission Access Requests API in OpenText Identity Manager (IDM), IDM Advan… |
| 2026-12-15 15:18:02 | [CVE-2026-135220](https://nvd.nist.gov/vuln/detail/CVE-2026-135220) | High | 8.4 | In Eclipse Theia versions 1.70.0 up to but not including 1.78.0, the terminal (`@theia/terminal`) honors workspace-scop… |
| 2026-12-15 15:18:06 | [CVE-2026-146477](https://nvd.nist.gov/vuln/detail/CVE-2026-146477) | High | 8.7 | An authentication bypass vulnerability in Security Management Servers and Multi-Domain Servers could expose Remote Acce… |
| 2026-12-15 15:18:13 | [CVE-2026-150877](https://nvd.nist.gov/vuln/detail/CVE-2026-150877) | Medium | 4.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Textmetrics Textmetrics… |
| 2026-12-15 15:18:13 | [CVE-2026-150937](https://nvd.nist.gov/vuln/detail/CVE-2026-150937) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovati… |
| 2026-12-15 15:18:13 | [CVE-2026-150939](https://nvd.nist.gov/vuln/detail/CVE-2026-150939) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HashThemes Easy E… |
| 2026-12-15 15:18:13 | [CVE-2026-150944](https://nvd.nist.gov/vuln/detail/CVE-2026-150944) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WebberZone Top 10… |
| 2026-12-15 15:18:17 | [CVE-2026-152159](https://nvd.nist.gov/vuln/detail/CVE-2026-152159) | Critical | 9.3 | A flaw has been found in Netis NC63 up to 3.0.0.3327. Affected by this vulnerability is the function FUN_0040f7f4 of th… |
| 2026-12-15 15:18:17 | [CVE-2026-152160](https://nvd.nist.gov/vuln/detail/CVE-2026-152160) | Critical | 9.3 | A vulnerability has been found in Netis NC63 3.0.0.3327. Affected by this issue is some unknown functionality of the co… |
| 2026-12-15 15:18:17 | [CVE-2026-152161](https://nvd.nist.gov/vuln/detail/CVE-2026-152161) | Critical | 9.3 | A vulnerability was found in Netis NC63 3.0.0.3327. This affects the function tools_set of the file /bin/netis.cgi of t… |
| 2026-12-15 15:18:18 | [CVE-2026-152679](https://nvd.nist.gov/vuln/detail/CVE-2026-152679) | Critical | 9.3 | XWiki Platform is a generic wiki platform. Three pages of WikiManager (JoinWiki, LeaveWiki and WikiActivityServiceCode)… |
| 2026-12-15 15:18:18 | [CVE-2026-152684](https://nvd.nist.gov/vuln/detail/CVE-2026-152684) | High | 8.6 | XWiki Platform is a generic wiki platform. A vulnerability exists in the XWiki.DeletedDocuments page allowing an attack… |
| 2026-12-15 15:18:19 | [CVE-2026-5421](https://nvd.nist.gov/vuln/detail/CVE-2026-5421) | Critical | 9.6 | A SSRF vulnerability was identified in Nokia NPC SBI Service. The exploitation of the vulnerability could lead to remot… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
