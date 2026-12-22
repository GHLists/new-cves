# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 03:18 UTC

New CVEs published between 2026-12-22 02:20 UTC and 2026-12-22 03:18 UTC.

[Full CSV](data/new-cves-2026-12-22T03-18-57-131082Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 03:18:00 | [CVE-2026-156595](https://nvd.nist.gov/vuln/detail/CVE-2026-156595) | Low | 2.0 | A vulnerability was found in elunez eladmin. Impacted is the function updateMenu of the file eladmin/eladmin-system/src… |
| 2026-12-22 03:18:00 | [CVE-2026-156596](https://nvd.nist.gov/vuln/detail/CVE-2026-156596) | Low | 1.9 | A vulnerability was determined in Axiomatic Systems Bento4 up to 1.6.0-641. The affected element is the function AP4_Bi… |
| 2026-12-22 03:18:01 | [CVE-2026-156597](https://nvd.nist.gov/vuln/detail/CVE-2026-156597) | Low | 1.9 | A vulnerability was identified in Axiomatic Systems Bento4 up to 1.6.0-641. The impacted element is the function AP4_Ac… |
| 2026-12-22 03:18:01 | [CVE-2026-156598](https://nvd.nist.gov/vuln/detail/CVE-2026-156598) | Medium | 5.5 | A security flaw has been discovered in Elias-Black Landing-CMS up to f036d8bfa3795e797ca4201f8ef7178fe9084568. This aff… |
| 2026-12-22 03:18:01 | [CVE-2026-156967](https://nvd.nist.gov/vuln/detail/CVE-2026-156967) | High | 7.1 | Open Zaak 1.11.0 before 1.32.0 contains an incorrect authorization vulnerability in ExpandAuthRequired that lets authen… |
| 2026-12-22 03:18:01 | [CVE-2026-157026](https://nvd.nist.gov/vuln/detail/CVE-2026-157026) | High | 8.7 | ReportLab before 5.1.0 contains a sandbox bypass vulnerability in rl_safe_eval that allows attackers to access restrict… |
| 2026-12-22 03:18:01 | [CVE-2026-157027](https://nvd.nist.gov/vuln/detail/CVE-2026-157027) | High | 8.7 | ViniPlay before 0.12.0 contains an OS command injection vulnerability in the GET /api/vod/duration route that allows au… |
| 2026-12-22 03:18:02 | [CVE-2026-157028](https://nvd.nist.gov/vuln/detail/CVE-2026-157028) | Medium | 5.3 | Docspell 0.36.0 before 0.44.0 contains a server-side request forgery vulnerability in OAddons.registerAddon that downlo… |
| 2026-12-22 03:18:02 | [CVE-2026-157029](https://nvd.nist.gov/vuln/detail/CVE-2026-157029) | High | 7.1 | Part-DB before 2.22.2 contains an incorrect authorization vulnerability in UserSettingsController that lets READ_ONLY A… |
| 2026-12-22 03:18:02 | [CVE-2026-157030](https://nvd.nist.gov/vuln/detail/CVE-2026-157030) | High | 7.2 | OrchardCore through 3.0.1 contains a path traversal vulnerability in ManageMediaFolderAuthorizationHandler that allows… |
| 2026-12-22 03:18:02 | [CVE-2026-157031](https://nvd.nist.gov/vuln/detail/CVE-2026-157031) | Critical | 9.3 | Redis-commander 0.7.0 before 1.0.2 contains a missing authentication vulnerability in createApp() that disables authent… |
| 2026-12-22 03:18:02 | [CVE-2026-157032](https://nvd.nist.gov/vuln/detail/CVE-2026-157032) | Critical | 9.3 | OpenSign before 3.3.1 contains an improper restriction of excessive authentication attempts vulnerability in the AuthLo… |
| 2026-12-22 03:18:03 | [CVE-2026-157033](https://nvd.nist.gov/vuln/detail/CVE-2026-157033) | High | 8.8 | OpenSign before 3.3.0 contains a missing authentication vulnerability in the addadmin cloud function that allows unauth… |
| 2026-12-22 03:18:03 | [CVE-2026-157034](https://nvd.nist.gov/vuln/detail/CVE-2026-157034) | High | 8.7 | MailEnable Standard, Professional, Enterprise and Enterprise Premium before 10.63 contain a path traversal vulnerabilit… |
| 2026-12-22 03:18:03 | [CVE-2026-157035](https://nvd.nist.gov/vuln/detail/CVE-2026-157035) | Medium | 5.1 | The Zone Wallet App developed by ZONE Wallet has an Active Debug Code vulnerability. Local attackers with access to the… |
| 2026-12-22 03:18:03 | [CVE-2026-157036](https://nvd.nist.gov/vuln/detail/CVE-2026-157036) | High | 8.7 | The Zone Wallet App developed by ZONE Wallet has an Allocation of Resources Without Limits or Throttling vulnerability.… |
| 2026-12-22 03:18:03 | [CVE-2026-157037](https://nvd.nist.gov/vuln/detail/CVE-2026-157037) | Critical | 9.3 | The Zone Wallet App developed by ZONE Wallet has a Missing Authorization vulnerability. Unauthenticated remote attacker… |
| 2026-12-22 03:18:04 | [CVE-2026-157038](https://nvd.nist.gov/vuln/detail/CVE-2026-157038) | Medium | 6.9 | The Zone Wallet App developed by ZONE Wallet has a Use of Weak Credentials vulnerability. Unauthenticated remote attack… |
| 2026-12-22 03:18:04 | [CVE-2026-157039](https://nvd.nist.gov/vuln/detail/CVE-2026-157039) | Critical | 9.3 | The Zone Wallet App developed by ZONE Wallet has a Use of Weak Credentials vulnerability. Unauthenticated remote attack… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
