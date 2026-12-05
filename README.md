# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-05 15:21 UTC

New CVEs published between 2026-12-05 14:18 UTC and 2026-12-05 15:21 UTC.

[Full CSV](data/new-cves-2026-12-05T15-21-10-965036Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-05 15:17:17 | [CVE-2026-137991](https://nvd.nist.gov/vuln/detail/CVE-2026-137991) | Medium | 6.5 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in SpeedyCache SpeedyCache… |
| 2026-12-05 15:17:33 | [CVE-2026-144937](https://nvd.nist.gov/vuln/detail/CVE-2026-144937) | Critical | 9.4 | A vulnerability has been found in Tenda AC5 03.03.14.11. Affected is the function app_set_ucloud_info_manage_en of the… |
| 2026-12-05 15:17:33 | [CVE-2026-144939](https://nvd.nist.gov/vuln/detail/CVE-2026-144939) | High | 8.5 | A vulnerability was found in Tenda AC5 03.03.14.11. Affected by this vulnerability is the function app_set_ucloud_info_… |
| 2026-12-05 15:17:33 | [CVE-2026-145563](https://nvd.nist.gov/vuln/detail/CVE-2026-145563) | High | 8.2 | JaVers javers-persistence-sql 5.13.0 before 7.13.1 contains an sql injection vulnerability that allows attackers to inj… |
| 2026-12-05 15:17:33 | [CVE-2026-145564](https://nvd.nist.gov/vuln/detail/CVE-2026-145564) | High | 8.2 | ClassGraph before 4.8.201, 5.x before 5.0.3, and 6.x before 6.0.3 contains a denial of service vulnerability that allow… |
| 2026-12-05 15:17:34 | [CVE-2026-145565](https://nvd.nist.gov/vuln/detail/CVE-2026-145565) | High | 7.1 | SiYuan before 3.9.0-alpha.14 contains a denial of service vulnerability in processBase64Img() that decodes base64 image… |
| 2026-12-05 15:17:34 | [CVE-2026-145566](https://nvd.nist.gov/vuln/detail/CVE-2026-145566) | Medium | 6.8 | SiYuan before 3.9.0-alpha.14 contains a denial of service vulnerability that allows attackers to exhaust disk space by… |
| 2026-12-05 15:17:34 | [CVE-2026-145567](https://nvd.nist.gov/vuln/detail/CVE-2026-145567) | Medium | 6.8 | SiYuan before 3.9.0-alpha.14 contains a denial of service vulnerability that allows attackers to exhaust disk and memor… |
| 2026-12-05 15:17:34 | [CVE-2026-145568](https://nvd.nist.gov/vuln/detail/CVE-2026-145568) | Medium | 5.3 | rhukster dom-sanitizer 1.0.10 before 1.0.13 contains a CSS filter bypass vulnerability in hasDangerousStyleContent() th… |
| 2026-12-05 15:17:34 | [CVE-2026-145569](https://nvd.nist.gov/vuln/detail/CVE-2026-145569) | Medium | 6.0 | lockfile-lint-api 5.2.1 before 5.10.0 contains a validation bypass vulnerability in ValidatePackageNames.validate() tha… |
| 2026-12-05 15:17:35 | [CVE-2026-145570](https://nvd.nist.gov/vuln/detail/CVE-2026-145570) | Medium | 6.8 | Copier 8.0.0 before 9.17.2 contains an arbitrary file read vulnerability that allows malicious templates to read files… |
| 2026-12-05 15:17:35 | [CVE-2026-145571](https://nvd.nist.gov/vuln/detail/CVE-2026-145571) | High | 8.3 | Mesop before 1.3.5 contains a class-level attribute pollution vulnerability in _recursive_update_dataclass_from_json_ob… |
| 2026-12-05 15:17:35 | [CVE-2026-145572](https://nvd.nist.gov/vuln/detail/CVE-2026-145572) | High | 8.8 | Verbb Formie for Craft CMS 1.4.22 before 1.7.0, 2.x before 2.2.34, and 3.x before 3.1.37 contains a server-side templat… |
| 2026-12-05 15:17:35 | [CVE-2026-145573](https://nvd.nist.gov/vuln/detail/CVE-2026-145573) | Medium | 6.3 | UltraJSON 4.2.0 before 6.0.0 contains a memory leak in Object_beginTypeContext() that fails to release objects returned… |
| 2026-12-05 15:17:35 | [CVE-2026-145574](https://nvd.nist.gov/vuln/detail/CVE-2026-145574) | Medium | 6.9 | Maddy 0.5.0 before 0.9.7 contains a timing discrepancy in the auth.ldap AuthPlain search mode that allows unauthenticat… |
| 2026-12-05 15:17:36 | [CVE-2026-145575](https://nvd.nist.gov/vuln/detail/CVE-2026-145575) | Medium | 5.1 | HAXcms Node.js 25.0.0 before 26.11.0 contains a stored cross-site scripting vulnerability that allows authenticated use… |
| 2026-12-05 15:17:36 | [CVE-2026-145576](https://nvd.nist.gov/vuln/detail/CVE-2026-145576) | Medium | 4.8 | SQLite 3.23.0 before 3.53.2 contains a heap buffer over-read vulnerability in the zipfile extension that allows attacke… |
| 2026-12-05 15:17:36 | [CVE-2026-145577](https://nvd.nist.gov/vuln/detail/CVE-2026-145577) | Low | 2.0 | SQLite before 3.54.0 contains an authorizer bypass vulnerability in xferOptimization() that allows attackers to read pr… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
