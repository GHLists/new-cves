# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 03:20 UTC

New CVEs published between 2026-12-14 02:18 UTC and 2026-12-14 03:20 UTC.

[Full CSV](data/new-cves-2026-12-14T03-20-04-29205Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 03:17:41 | [CVE-2026-144686](https://nvd.nist.gov/vuln/detail/CVE-2026-144686) | Medium | 5.3 | GROWI contains a missing authorization vulnerability, which allows an authenticated attacker to retrieve the content an… |
| 2026-12-14 03:17:42 | [CVE-2026-150784](https://nvd.nist.gov/vuln/detail/CVE-2026-150784) | Medium | 5.5 | A flaw has been found in itsourcecode Laundry Management System 1.0. This affects an unknown function of the file manag… |
| 2026-12-14 03:17:42 | [CVE-2026-150785](https://nvd.nist.gov/vuln/detail/CVE-2026-150785) | Low | 2.0 | A vulnerability has been found in janhq jan up to 0.8.7 on Windows. This impacts the function std::process::Command::ne… |
| 2026-12-14 03:17:42 | [CVE-2026-150786](https://nvd.nist.gov/vuln/detail/CVE-2026-150786) | Medium | 5.5 | A vulnerability was found in LyricTian gin-admin 10.0.0/10.0.1/10.0.2. Affected is an unknown function of the file conf… |
| 2026-12-14 03:17:43 | [CVE-2026-151173](https://nvd.nist.gov/vuln/detail/CVE-2026-151173) | Medium | 5.3 | PDFKit through 0.21.0 contains a PDF object injection vulnerability that allows attackers supplying a font to inject ar… |
| 2026-12-14 03:17:43 | [CVE-2026-151174](https://nvd.nist.gov/vuln/detail/CVE-2026-151174) | High | 8.7 | Fontkit through 3.0.0 contains an uncontrolled resource allocation vulnerability that allows attackers supplying a font… |
| 2026-12-14 03:17:43 | [CVE-2026-151175](https://nvd.nist.gov/vuln/detail/CVE-2026-151175) | High | 8.7 | fontkit through 3.0.0 contains an uncontrolled recursion vulnerability in OTProcessor.applyLookupList() that allows att… |
| 2026-12-14 03:17:43 | [CVE-2026-151176](https://nvd.nist.gov/vuln/detail/CVE-2026-151176) | High | 8.7 | fontkit through 3.0.0 contains an uncontrolled recursion vulnerability in CFFGlyph._getPath() that allows attackers to… |
| 2026-12-14 03:17:43 | [CVE-2026-151177](https://nvd.nist.gov/vuln/detail/CVE-2026-151177) | Medium | 6.9 | S-UI 1.6.1 before 1.6.11 contains an improper restriction of excessive authentication attempts vulnerability that allow… |
| 2026-12-14 03:17:44 | [CVE-2026-151178](https://nvd.nist.gov/vuln/detail/CVE-2026-151178) | High | 8.2 | YurunHttp before 5.1.1 contains an insufficiently protected credentials vulnerability in the Curl handler that forwards… |
| 2026-12-14 03:17:44 | [CVE-2026-151179](https://nvd.nist.gov/vuln/detail/CVE-2026-151179) | High | 8.3 | YurunHttp before 5.1.1 contains a cookie leakage vulnerability in CookieManager that sends host-only cookies to every h… |
| 2026-12-14 03:17:44 | [CVE-2026-151180](https://nvd.nist.gov/vuln/detail/CVE-2026-151180) | High | 8.7 | YurunHttp before 5.1.1 contains a server-side request forgery vulnerability that allows remote attackers to reach non-H… |
| 2026-12-14 03:17:44 | [CVE-2026-151181](https://nvd.nist.gov/vuln/detail/CVE-2026-151181) | Critical | 9.1 | YurunHttp before 5.2.0 contains an improper certificate validation vulnerability because HttpRequest::$isVerifyCA defau… |
| 2026-12-14 03:17:44 | [CVE-2026-151182](https://nvd.nist.gov/vuln/detail/CVE-2026-151182) | Medium | 6.9 | YurunHttp before 5.1.1 contains a CRLF injection vulnerability in FormDataBuilder::build() that allows attackers to inj… |
| 2026-12-14 03:17:44 | [CVE-2026-151183](https://nvd.nist.gov/vuln/detail/CVE-2026-151183) | Medium | 6.9 | YurunHttp before 5.1.1 contains a CRLF injection vulnerability in AbstractMessage that allows attackers to inject heade… |
| 2026-12-14 03:17:45 | [CVE-2026-151184](https://nvd.nist.gov/vuln/detail/CVE-2026-151184) | Critical | 9.1 | YurunHttp before 5.1.1 contains an improper certificate validation vulnerability in the Swoole handler that skips TLS v… |
| 2026-12-14 03:17:45 | [CVE-2026-151185](https://nvd.nist.gov/vuln/detail/CVE-2026-151185) | High | 8.4 | Vim 9.2.0839 before 9.2.1346 contains an OS command injection vulnerability in runtime/ftplugin/ps1.vim that allows att… |
| 2026-12-14 03:17:45 | [CVE-2026-151186](https://nvd.nist.gov/vuln/detail/CVE-2026-151186) | High | 7.1 | mcp-memory-service 12.4.0 before 12.11.0 contains an incorrect authorization vulnerability that allows store-scoped wri… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
