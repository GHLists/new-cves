# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-10 13:18 UTC

New CVEs published between 2026-12-10 12:21 UTC and 2026-12-10 13:18 UTC.

[Full CSV](data/new-cves-2026-12-10T13-18-38-23295Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-10 13:17:40 | [CVE-2026-106165](https://nvd.nist.gov/vuln/detail/CVE-2026-106165) |  |  | Race condition in mod_ssl in Apache HTTP Server 2.4.23 through 2.4.71 allows an unauthenticated client to bypass a per-… |
| 2026-12-10 13:17:41 | [CVE-2026-111182](https://nvd.nist.gov/vuln/detail/CVE-2026-111182) |  |  | Affects orjson 2.0.10 through 3.13.0. orjson.loads() caches JSON object keys by their 64-bit hashes. Releases beginning… |
| 2026-12-10 13:17:41 | [CVE-2026-111186](https://nvd.nist.gov/vuln/detail/CVE-2026-111186) |  |  | Affects orjson 3.12.0 and 3.13.0. The default compact serializer reserves output space for a Python list or tuple befor… |
| 2026-12-10 13:17:42 | [CVE-2026-111189](https://nvd.nist.gov/vuln/detail/CVE-2026-111189) |  |  | Affects orjson 3.5.0 through 3.13.0. orjson.loads() reads the buffer address and length from a C-contiguous memoryview… |
| 2026-12-10 13:17:42 | [CVE-2026-112831](https://nvd.nist.gov/vuln/detail/CVE-2026-112831) | Medium | 5.3 | Authentication Bypass by Primary Weakness vulnerability in WebFactory Ltd. Login Lockdown login-lockdown allows Authent… |
| 2026-12-10 13:17:44 | [CVE-2026-121991](https://nvd.nist.gov/vuln/detail/CVE-2026-121991) |  |  | Use after free in mod_ssl in Apache HTTP Server 2.4.26 through 2.4.71 allows a remote unauthenticated attacker to crash… |
| 2026-12-10 13:17:44 | [CVE-2026-128881](https://nvd.nist.gov/vuln/detail/CVE-2026-128881) |  |  | A race condition in the socache retrieval path of mod_authn_socache in Apache HTTP Server 2.4.x through 2.4.71 on all p… |
| 2026-12-10 13:17:44 | [CVE-2026-130807](https://nvd.nist.gov/vuln/detail/CVE-2026-130807) |  |  | Use after free in mod_ssl in Apache Software Foundation Apache HTTP Server 2.4.17 through 2.4.71 on all platforms allow… |
| 2026-12-10 13:17:44 | [CVE-2026-130902](https://nvd.nist.gov/vuln/detail/CVE-2026-130902) |  |  | Race condition enabling link following in htcacheclean in Apache HTTP Server 2.4.71 and earlier on Unix platforms allow… |
| 2026-12-10 13:17:45 | [CVE-2026-133856](https://nvd.nist.gov/vuln/detail/CVE-2026-133856) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPVibes Elementor… |
| 2026-12-10 13:17:45 | [CVE-2026-135118](https://nvd.nist.gov/vuln/detail/CVE-2026-135118) |  |  | Incorrect authorization vulnerability in Apache HTTP Server's mod_authnz_ldap with both of "AuthLDAPCompareDNOnServer O… |
| 2026-12-10 13:17:45 | [CVE-2026-136000](https://nvd.nist.gov/vuln/detail/CVE-2026-136000) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in MetaSlider Respon… |
| 2026-12-10 13:17:45 | [CVE-2026-136088](https://nvd.nist.gov/vuln/detail/CVE-2026-136088) | High | 7.5 | Missing Authorization vulnerability in ThemeGrill User Registration user-registration allows Exploiting Incorrectly Con… |
| 2026-12-10 13:17:46 | [CVE-2026-136097](https://nvd.nist.gov/vuln/detail/CVE-2026-136097) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThemeGrill User R… |
| 2026-12-10 13:17:46 | [CVE-2026-136280](https://nvd.nist.gov/vuln/detail/CVE-2026-136280) |  |  | Race condition in the event MPM of Apache Software Foundation Apache HTTP Server 2.4.28 through 2.4.71 allows an unauth… |
| 2026-12-10 13:17:46 | [CVE-2026-137827](https://nvd.nist.gov/vuln/detail/CVE-2026-137827) |  |  | Missing synchronization in mod_http2 in Apache HTTP Server 2.4.17 through 2.4.71 allows a remote attacker to corrupt he… |
| 2026-12-10 13:17:46 | [CVE-2026-137884](https://nvd.nist.gov/vuln/detail/CVE-2026-137884) |  |  | Use after free (race condition on shared apr_mmap_t state) in mod_http2 in Apache HTTP Server 2.4.55 through 2.4.71 on… |
| 2026-12-10 13:17:46 | [CVE-2026-137986](https://nvd.nist.gov/vuln/detail/CVE-2026-137986) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Col… |
| 2026-12-10 13:17:46 | [CVE-2026-138141](https://nvd.nist.gov/vuln/detail/CVE-2026-138141) | High | 7.5 | Incorrect Privilege Assignment vulnerability in WPMU DEV Defender Security defender-security allows Privilege Escalatio… |
| 2026-12-10 13:17:46 | [CVE-2026-138322](https://nvd.nist.gov/vuln/detail/CVE-2026-138322) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. B… |
| 2026-12-10 13:17:47 | [CVE-2026-138464](https://nvd.nist.gov/vuln/detail/CVE-2026-138464) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CVP Content Views… |
| 2026-12-10 13:17:47 | [CVE-2026-138782](https://nvd.nist.gov/vuln/detail/CVE-2026-138782) |  |  | NULL pointer dereference in mod_http2 in Apache HTTP Server 2.4.47 through 2.4.71 allows an unauthenticated client to c… |
| 2026-12-10 13:17:47 | [CVE-2026-138785](https://nvd.nist.gov/vuln/detail/CVE-2026-138785) |  |  | Race condition in the mod_http2 worker pool in Apache HTTP Server 2.4.55 through 2.4.71 allows a remote client to cause… |
| 2026-12-10 13:17:47 | [CVE-2026-140065](https://nvd.nist.gov/vuln/detail/CVE-2026-140065) |  |  | Improper certificate validation in mod_ssl in Apache HTTP Server 2.4.20 through 2.4.71 allows a client holding a certif… |
| 2026-12-10 13:17:47 | [CVE-2026-141024](https://nvd.nist.gov/vuln/detail/CVE-2026-141024) | Medium | 5.3 | Authentication Bypass Using an Alternate Path or Channel vulnerability in WebFactory Ltd. Advanced Google reCAPTCHA adv… |
| 2026-12-10 13:17:47 | [CVE-2026-141026](https://nvd.nist.gov/vuln/detail/CVE-2026-141026) | Medium | 5.3 | Authentication Bypass by Spoofing vulnerability in WebFactory Ltd. Advanced Google reCAPTCHA advanced-google-recaptcha… |
| 2026-12-10 13:17:48 | [CVE-2026-141404](https://nvd.nist.gov/vuln/detail/CVE-2026-141404) |  |  | Reachable assertion in mod_http2 in Apache HTTP Server 2.4.55 through 2.4.71 allows an unauthenticated client to cause… |
| 2026-12-10 13:17:48 | [CVE-2026-144006](https://nvd.nist.gov/vuln/detail/CVE-2026-144006) | High | 7.3 | Authentication Bypass Using an Alternate Path or Channel vulnerability in EventPrime EventPrime eventprime-event-calend… |
| 2026-12-10 13:17:48 | [CVE-2026-144011](https://nvd.nist.gov/vuln/detail/CVE-2026-144011) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Liquid Web / Stel… |
| 2026-12-10 13:17:48 | [CVE-2026-144017](https://nvd.nist.gov/vuln/detail/CVE-2026-144017) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in YayCommerce YayEx… |
| 2026-12-10 13:17:49 | [CVE-2026-144049](https://nvd.nist.gov/vuln/detail/CVE-2026-144049) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in AdvancedCoding wp… |
| 2026-12-10 13:17:49 | [CVE-2026-144053](https://nvd.nist.gov/vuln/detail/CVE-2026-144053) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pixelite Events M… |
| 2026-12-10 13:17:49 | [CVE-2026-144054](https://nvd.nist.gov/vuln/detail/CVE-2026-144054) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in WebAppick CTX Feed webappick-product-feed-for-woocommerce allows Cro… |
| 2026-12-10 13:17:49 | [CVE-2026-144070](https://nvd.nist.gov/vuln/detail/CVE-2026-144070) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovati… |
| 2026-12-10 13:17:49 | [CVE-2026-144077](https://nvd.nist.gov/vuln/detail/CVE-2026-144077) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CusRev Customer R… |
| 2026-12-10 13:17:49 | [CVE-2026-144081](https://nvd.nist.gov/vuln/detail/CVE-2026-144081) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Elementor Ally po… |
| 2026-12-10 13:17:50 | [CVE-2026-144086](https://nvd.nist.gov/vuln/detail/CVE-2026-144086) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in moomooagency Prod… |
| 2026-12-10 13:17:50 | [CVE-2026-144110](https://nvd.nist.gov/vuln/detail/CVE-2026-144110) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mamunur Rashid Va… |
| 2026-12-10 13:17:50 | [CVE-2026-144132](https://nvd.nist.gov/vuln/detail/CVE-2026-144132) | High | 7.5 | Allocation of Resources Without Limits or Throttling vulnerability in PrecisionWP BackupEase backupease allows HTTP DoS… |
| 2026-12-10 13:17:50 | [CVE-2026-144140](https://nvd.nist.gov/vuln/detail/CVE-2026-144140) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. B… |
| 2026-12-10 13:17:50 | [CVE-2026-144159](https://nvd.nist.gov/vuln/detail/CVE-2026-144159) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dango Web Block U… |
| 2026-12-10 13:17:51 | [CVE-2026-144160](https://nvd.nist.gov/vuln/detail/CVE-2026-144160) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dango Web Block U… |
| 2026-12-10 13:17:51 | [CVE-2026-144162](https://nvd.nist.gov/vuln/detail/CVE-2026-144162) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in mra13 / Team Tips… |
| 2026-12-10 13:17:51 | [CVE-2026-144167](https://nvd.nist.gov/vuln/detail/CVE-2026-144167) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in Kaliforms Kali Forms kali-forms allows Cross Site Request Forgery.Th… |
| 2026-12-10 13:17:51 | [CVE-2026-144750](https://nvd.nist.gov/vuln/detail/CVE-2026-144750) | Medium | 5.1 | A Session fixation vulnerability in Pointsharp GmbH Cryptshare Server exists. This issue affects Cryptshare Server: fro… |
| 2026-12-10 13:17:51 | [CVE-2026-144878](https://nvd.nist.gov/vuln/detail/CVE-2026-144878) | Critical | 9.1 | An authenticated Remote Code Execution (RCE) vulnerability was identified in Administration Console. A user with access… |
| 2026-12-10 13:17:52 | [CVE-2026-144879](https://nvd.nist.gov/vuln/detail/CVE-2026-144879) | Critical | 9.6 | A critical Remote Code Execution (RCE) vulnerability was identified in the server-side template rendering mechanism use… |
| 2026-12-10 13:17:55 | [CVE-2026-148752](https://nvd.nist.gov/vuln/detail/CVE-2026-148752) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Cool Plugins Cryp… |
| 2026-12-10 13:17:55 | [CVE-2026-148753](https://nvd.nist.gov/vuln/detail/CVE-2026-148753) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Cozmoslabs Paid Member S… |
| 2026-12-10 13:17:56 | [CVE-2026-149291](https://nvd.nist.gov/vuln/detail/CVE-2026-149291) | Low | 1.9 | A vulnerability was determined in Nova-Hunting nova-proximity 1.2.0. This impacts the function _scan_scripts_directory… |
| 2026-12-10 13:17:56 | [CVE-2026-25666](https://nvd.nist.gov/vuln/detail/CVE-2026-25666) | High | 7.0 | Ericsson PCG (versions prior to 1.33) and PCC (versions prior to 1.42) contains a vulnerability in the Timer Wheel comp… |
| 2026-12-10 13:17:56 | [CVE-2026-58577](https://nvd.nist.gov/vuln/detail/CVE-2026-58577) |  |  | Incomplete cleanup in mod_http2 in Apache HTTP Server 2.4.58 through 2.4.71 leaves a stale reference to an HTTP/2 strea… |
| 2026-12-10 13:17:57 | [CVE-2026-80468](https://nvd.nist.gov/vuln/detail/CVE-2026-80468) | High | 7.5 | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Talentsoft Yazılı… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
