# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-10 23:18 UTC

New CVEs published between 2026-12-10 22:19 UTC and 2026-12-10 23:18 UTC.

[Full CSV](data/new-cves-2026-12-10T23-18-34-202329Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-10 22:20:29 | [CVE-2026-137676](https://nvd.nist.gov/vuln/detail/CVE-2026-137676) | High | 7.2 | LimeSurvey Community Edition versions 7.12.1 through 7.14.0 contain a stored cross-site scripting vulnerability in the… |
| 2026-12-10 22:20:31 | [CVE-2026-139933](https://nvd.nist.gov/vuln/detail/CVE-2026-139933) | Critical | 9.1 | Improper verification of cryptographic signature in Microsoft Teams SDK allows an unauthorized attacker to perform spoo… |
| 2026-12-10 22:21:03 | [CVE-2026-147819](https://nvd.nist.gov/vuln/detail/CVE-2026-147819) | High | 7.6 | Zerogic SMS Forwarder for Android prior to 10.09.24 contains a missing authentication vulnerability in the PC Sync feat… |
| 2026-12-10 22:21:03 | [CVE-2026-149920](https://nvd.nist.gov/vuln/detail/CVE-2026-149920) | Critical | 9.3 | If you have a Craft site with a public GraphQL endpoint that allows anonymous queries, you should update immediately. I… |
| 2026-12-10 22:21:06 | [CVE-2026-73527](https://nvd.nist.gov/vuln/detail/CVE-2026-73527) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-10 22:21:08 | [CVE-2026-97044](https://nvd.nist.gov/vuln/detail/CVE-2026-97044) |  |  | Conversion of Unicode hostnames to ASCII did not limit the maximum size of DNS labels, resulting in potential excessive… |
| 2026-12-10 22:21:08 | [CVE-2026-97047](https://nvd.nist.gov/vuln/detail/CVE-2026-97047) |  |  | A malicious backend returning a very large number of trailers could cause excessive consumption in ReverseProxy, due to… |
| 2026-12-10 22:21:08 | [CVE-2026-97048](https://nvd.nist.gov/vuln/detail/CVE-2026-97048) |  |  | A maliciously-crafted Content-Type or Content-Disposition header could cause excessive allocations in parsing, by inclu… |
| 2026-12-10 22:21:08 | [CVE-2026-97049](https://nvd.nist.gov/vuln/detail/CVE-2026-97049) |  |  | A Content-Disposition header containing a small field and/or file name in a long header value (filled with spaces or ot… |
| 2026-12-10 22:21:08 | [CVE-2026-97050](https://nvd.nist.gov/vuln/detail/CVE-2026-97050) |  |  | When using the ReportErrorsWithLegacySemantics(true) option (always set by encoding/json, off by default in encoding/js… |
| 2026-12-10 22:21:08 | [CVE-2026-97053](https://nvd.nist.gov/vuln/detail/CVE-2026-97053) |  |  | Under certain circumstances, an HTTPS proxy could observe the content of HTTPS requests sent by a net/http client. If t… |
| 2026-12-10 23:17:28 | [CVE-2026-125296](https://nvd.nist.gov/vuln/detail/CVE-2026-125296) | Medium | 5.7 | A potential security vulnerability has been identified in certain HP PageWide XL printers that could potentially allow… |
| 2026-12-10 23:17:28 | [CVE-2026-146831](https://nvd.nist.gov/vuln/detail/CVE-2026-146831) | Medium | 6.0 | Reachable Assertion (CWE-617) in TCPlp TCP input handling (tcplp_input() in third_party/tcplp/bsdtcp/tcp_input.c) in Th… |
| 2026-12-10 23:17:31 | [CVE-2026-149921](https://nvd.nist.gov/vuln/detail/CVE-2026-149921) | High | 8.3 | The MongoDB Python Driver's GridFS file API does not validate the type of a caller-supplied file name before using it t… |
| 2026-12-10 23:17:31 | [CVE-2026-149993](https://nvd.nist.gov/vuln/detail/CVE-2026-149993) | High | 8.1 | Postiz has a public endpoint that streams a video from a URL, used when picking a frame of a video in the media setting… |
| 2026-12-10 23:17:31 | [CVE-2026-149994](https://nvd.nist.gov/vuln/detail/CVE-2026-149994) | High | 8.5 | Postiz notifications name the channel a post failed on, and the notification list rendered that text as HTML without es… |
| 2026-12-10 23:17:31 | [CVE-2026-149995](https://nvd.nist.gov/vuln/detail/CVE-2026-149995) | Medium | 6.9 | Postiz checks URLs supplied by users (webhooks, media imports, the public video stream) against a list of internal addr… |
| 2026-12-10 23:17:32 | [CVE-2026-79612](https://nvd.nist.gov/vuln/detail/CVE-2026-79612) | High | 7.1 | Postiz limited only the invoice list of an organization's billing to its administrators. The other billing actions, suc… |
| 2026-12-10 23:17:33 | [CVE-2026-85275](https://nvd.nist.gov/vuln/detail/CVE-2026-85275) | High | 8.7 | Hashview is a web front end for password cracking and analytics. Prior to 0.8.3, Hashview's hashview/utils/utils.py sav… |
| 2026-12-10 23:17:33 | [CVE-2026-85280](https://nvd.nist.gov/vuln/detail/CVE-2026-85280) | High | 8.2 | go-openapi swag provides utility packages used by go-openapi projects. Prior to 0.27.1, yamlutils.YAMLToJSON repeatedly… |
| 2026-12-10 23:17:33 | [CVE-2026-85727](https://nvd.nist.gov/vuln/detail/CVE-2026-85727) | Medium | 5.9 | TinyWeb is a web server for Windows written in Delphi. Prior to 2.05, TinyWeb accepts requests with a non-empty Transfe… |
| 2026-12-10 23:17:33 | [CVE-2026-85728](https://nvd.nist.gov/vuln/detail/CVE-2026-85728) | Medium | 5.3 | TinyWeb is a web server for Windows written in Delphi. Prior to 2.05, TinyWeb writes the decoded URI path and other use… |
| 2026-12-10 23:17:33 | [CVE-2026-85729](https://nvd.nist.gov/vuln/detail/CVE-2026-85729) | High | 7.5 | TinyWeb is a web server for Windows written in Delphi. Prior to 2.05, TinyWeb's TSocket.Destroy method decrements the g… |
| 2026-12-10 23:17:33 | [CVE-2026-86010](https://nvd.nist.gov/vuln/detail/CVE-2026-86010) | High | 8.7 | Move Examples Gallery is a web application for browsing and rendering Move language example projects. Prior to 0.1.1, t… |
| 2026-12-10 23:17:34 | [CVE-2026-96779](https://nvd.nist.gov/vuln/detail/CVE-2026-96779) | Critical | 9.8 | NewClaw is a local-first cognitive assistant with persistent semantic memory, native tool calling, provider fallback, a… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
