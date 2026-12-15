# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 18:18 UTC

New CVEs published between 2026-12-15 17:21 UTC and 2026-12-15 18:18 UTC.

[Full CSV](data/new-cves-2026-12-15T18-18-51-943638Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 18:17:52 | [CVE-2026-137115](https://nvd.nist.gov/vuln/detail/CVE-2026-137115) |  |  | Missing release of memory after effective lifetime vulnerability in Apache Tomcat caused by incorrect processing of the… |
| 2026-12-15 18:17:52 | [CVE-2026-137201](https://nvd.nist.gov/vuln/detail/CVE-2026-137201) | Medium | 6.2 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6.3.2, and 7.8.6, parsing a crafted version range c… |
| 2026-12-15 18:17:52 | [CVE-2026-137599](https://nvd.nist.gov/vuln/detail/CVE-2026-137599) |  |  | Inefficient Algorithmic Complexity vulnerability in Apache Tomact when normalizing the context path after a call to Asy… |
| 2026-12-15 18:17:52 | [CVE-2026-137918](https://nvd.nist.gov/vuln/detail/CVE-2026-137918) |  |  | Missing release of memory after effective lifetime vulnerability in Apache Tomcat. This issue affects Apache Tomcat: fr… |
| 2026-12-15 18:17:53 | [CVE-2026-138046](https://nvd.nist.gov/vuln/detail/CVE-2026-138046) |  |  | Authentication bypass using an alternate path or channel vulnerability in Apache Tomcat processing requests with a trai… |
| 2026-12-15 18:17:53 | [CVE-2026-140028](https://nvd.nist.gov/vuln/detail/CVE-2026-140028) |  |  | Improper enforcement of message integrity during transmission in a communication channel vulnerability in Apache Tomcat… |
| 2026-12-15 18:17:55 | [CVE-2026-147407](https://nvd.nist.gov/vuln/detail/CVE-2026-147407) | High | 7.4 | Netty's PEM certificate loading does not honor the trust settings in OpenSSL `TRUSTED CERTIFICATE` blocks. `PemReader`… |
| 2026-12-15 18:17:55 | [CVE-2026-147409](https://nvd.nist.gov/vuln/detail/CVE-2026-147409) | High | 7.0 | A race condition in `AdaptivePoolingAllocator` in `netty-buffer` can cause a pooled buffer to overrun its allocated ran… |
| 2026-12-15 18:17:56 | [CVE-2026-147410](https://nvd.nist.gov/vuln/detail/CVE-2026-147410) | High | 7.5 | The kqueue transport in Netty fails to handle a TCP connection that the client resets before the server accepts it. On… |
| 2026-12-15 18:17:56 | [CVE-2026-147424](https://nvd.nist.gov/vuln/detail/CVE-2026-147424) | High | 7.5 | `UnpooledDirectByteBuf` and `UnpooledHeapByteBuf` in `netty-buffer` override the typed numeric accessors `setShort`, `s… |
| 2026-12-15 18:17:58 | [CVE-2026-150246](https://nvd.nist.gov/vuln/detail/CVE-2026-150246) | High | 8.8 | A flaw was found in shadow-utils. The prefix option processing in the account management utilities scans the full comma… |
| 2026-12-15 18:18:10 | [CVE-2026-150963](https://nvd.nist.gov/vuln/detail/CVE-2026-150963) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in PluginUs.Net Tabl… |
| 2026-12-15 18:18:11 | [CVE-2026-150965](https://nvd.nist.gov/vuln/detail/CVE-2026-150965) | Medium | 4.3 | Missing Authorization vulnerability in Mamunur Rashid Radius Booking — Booking Calendar for Appointments &amp; Services… |
| 2026-12-15 18:18:15 | [CVE-2026-151982](https://nvd.nist.gov/vuln/detail/CVE-2026-151982) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: CVE-2026-141020 Reason: This candidate is a… |
| 2026-12-15 18:18:15 | [CVE-2026-152603](https://nvd.nist.gov/vuln/detail/CVE-2026-152603) | High | 8.6 | A vulnerability was detected in D-Link DIR-629 1.03.B01_CN. This issue affects the function pigwidgeoncgi_main of the f… |
| 2026-12-15 18:18:15 | [CVE-2026-152604](https://nvd.nist.gov/vuln/detail/CVE-2026-152604) | Medium | 5.5 | A flaw has been found in SourceCodester Food Ordering System 1.0. Impacted is an unknown function of the file database.… |
| 2026-12-15 18:18:16 | [CVE-2026-152605](https://nvd.nist.gov/vuln/detail/CVE-2026-152605) | Low | 2.1 | A vulnerability has been found in awinogrodzki next-firebase-auth-edge up to 1.12.1. The affected element is the functi… |
| 2026-12-15 18:18:17 | [CVE-2026-152639](https://nvd.nist.gov/vuln/detail/CVE-2026-152639) | Medium | 5.3 | Advanced Shipping Rates for WooCommerce before 2.3.3 contains a missing authorization vulnerability in the ajax_wizard_… |
| 2026-12-15 18:18:17 | [CVE-2026-152809](https://nvd.nist.gov/vuln/detail/CVE-2026-152809) | High | 7.1 | Neovim 0.10.0 before 0.13.0 contains a stack-based buffer overflow in the TUI client that allows a malicious server to… |
| 2026-12-15 18:18:17 | [CVE-2026-152810](https://nvd.nist.gov/vuln/detail/CVE-2026-152810) | Medium | 6.9 | Soulteary webhook before 7.4.4 contains a fail-open trigger-rule evaluation flaw that allows unauthenticated attackers… |
| 2026-12-15 18:18:18 | [CVE-2026-18389](https://nvd.nist.gov/vuln/detail/CVE-2026-18389) | High | 8.6 | A flaw was found in the Red Hat Dependency Analytics VS Code extension. The extension processes tool executable paths f… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
