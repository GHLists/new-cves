# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-06 15:20 UTC

New CVEs published between 2026-12-06 14:20 UTC and 2026-12-06 15:20 UTC.

[Full CSV](data/new-cves-2026-12-06T15-20-21-677072Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-06 15:16:42 | [CVE-2026-145604](https://nvd.nist.gov/vuln/detail/CVE-2026-145604) | High | 7.1 | Builderz Labs Mission Control 2.1.0 before 2.4.0 contains an authorization bypass vulnerability that allows agent API k… |
| 2026-12-06 15:16:42 | [CVE-2026-145649](https://nvd.nist.gov/vuln/detail/CVE-2026-145649) | Critical | 9.1 | JeecgBoot before 3.9.6 fails to limit verification attempts for the 6-digit SMS code in the anonymous password-reset fl… |
| 2026-12-06 15:16:43 | [CVE-2026-145669](https://nvd.nist.gov/vuln/detail/CVE-2026-145669) | High | 8.6 | JeecgBoot before 3.9.6 contains a missing authorization vulnerability in OnlineBaseExtAPIController that allows low-pri… |
| 2026-12-06 15:16:43 | [CVE-2026-145670](https://nvd.nist.gov/vuln/detail/CVE-2026-145670) | Medium | 5.1 | MediaMTX 0.23.0 before 1.21.4 contains a credential disclosure vulnerability that allows callers with Control API acces… |
| 2026-12-06 15:16:44 | [CVE-2026-145677](https://nvd.nist.gov/vuln/detail/CVE-2026-145677) | Medium | 5.3 | CodeIgniter4 4.0.0 through 4.7.6 contains a cross-site scripting vulnerability in anchor(), anchor_popup() and mailto()… |
| 2026-12-06 15:16:44 | [CVE-2026-145796](https://nvd.nist.gov/vuln/detail/CVE-2026-145796) | High | 8.5 | Lcapy through 1.26 contains a code injection vulnerability that allows attackers to execute Python code by supplying cr… |
| 2026-12-06 15:16:44 | [CVE-2026-145797](https://nvd.nist.gov/vuln/detail/CVE-2026-145797) | High | 8.6 | Pi-hole FTL 6.8 with Pi-hole Core before 6.6 contains an SQL injection vulnerability that allows authenticated admins t… |
| 2026-12-06 15:16:44 | [CVE-2026-145798](https://nvd.nist.gov/vuln/detail/CVE-2026-145798) | Medium | 6.8 | DjVuLibre through 3.5.30.1 contains an uncontrolled recursion vulnerability in DjVuDocument::process_threqs() that allo… |
| 2026-12-06 15:16:45 | [CVE-2026-145799](https://nvd.nist.gov/vuln/detail/CVE-2026-145799) | Medium | 6.8 | DjVuLibre through 3.5.30.1 contains an infinite loop vulnerability in DjVuMessageLite::InsertArg() that allows attacker… |
| 2026-12-06 15:16:45 | [CVE-2026-145800](https://nvd.nist.gov/vuln/detail/CVE-2026-145800) | High | 8.2 | gensio 2.8.15 and 3.0.0 through 3.0.4 contain a heap buffer overflow vulnerability in the msgdelim filter in lib/gensio… |
| 2026-12-06 15:16:45 | [CVE-2026-145801](https://nvd.nist.gov/vuln/detail/CVE-2026-145801) | High | 8.8 | gensio 2.1.2 through 2.8.15 and 3.0.0 before 3.0.5 contains an integer underflow vulnerability in lib/gensio_mux.c that… |
| 2026-12-06 15:16:45 | [CVE-2026-145802](https://nvd.nist.gov/vuln/detail/CVE-2026-145802) | Low | 2.3 | Repowise 0.57.0 through 0.63.0 contains a missing object-level authorization check in get_page() that allows repository… |
| 2026-12-06 15:16:45 | [CVE-2026-145803](https://nvd.nist.gov/vuln/detail/CVE-2026-145803) | High | 7.6 | ACF Frontend Admin 3.30.2 before 3.30.6 contains a missing authorization vulnerability in the add_user branch of main/f… |
| 2026-12-06 15:16:46 | [CVE-2026-145804](https://nvd.nist.gov/vuln/detail/CVE-2026-145804) | Medium | 5.3 | Itthinx Affiliates WordPress plugin before 7.2.0 contains a cross-site request forgery vulnerability in Affiliates_Tota… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
