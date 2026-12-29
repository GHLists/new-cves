# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 21:18 UTC

New CVEs published between 2026-12-29 20:18 UTC and 2026-12-29 21:18 UTC.

[Full CSV](data/new-cves-2026-12-29T21-18-36-441627Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 20:19:05 | [CVE-2026-107495](https://nvd.nist.gov/vuln/detail/CVE-2026-107495) |  |  | Issue summary: When associated data (AAD) for a CCM cipher is supplied in more than one EVP_EncryptUpdate() or EVP_Decr… |
| 2026-12-29 20:19:08 | [CVE-2026-126501](https://nvd.nist.gov/vuln/detail/CVE-2026-126501) | Medium | 6.9 | The Omada Controller contains a hardcoded cryptographic key vulnerability in its internal gRPC service when operating i… |
| 2026-12-29 20:19:08 | [CVE-2026-126502](https://nvd.nist.gov/vuln/detail/CVE-2026-126502) | Critical | 9.3 | The Omada Controller contains an arbitrary code execution vulnerability in its internal cluster-coordination service du… |
| 2026-12-29 20:19:08 | [CVE-2026-126503](https://nvd.nist.gov/vuln/detail/CVE-2026-126503) | Medium | 5.9 | The Omada Controller contains an unsalted password hashing vulnerability that makes stored administrator credentials su… |
| 2026-12-29 20:19:09 | [CVE-2026-126504](https://nvd.nist.gov/vuln/detail/CVE-2026-126504) | High | 8.8 | The Omada Controller contains a missing authentication vulnerability in its internal cluster gRPC service. The affected… |
| 2026-12-29 20:19:09 | [CVE-2026-126505](https://nvd.nist.gov/vuln/detail/CVE-2026-126505) | High | 8.3 | The Omada Controller contains a sensitive information exposure vulnerability that causes session-identifying data to be… |
| 2026-12-29 20:19:09 | [CVE-2026-126506](https://nvd.nist.gov/vuln/detail/CVE-2026-126506) | High | 8.3 | The Omada Controller contains a cryptographic vulnerability in its internal cluster communication channel due to missin… |
| 2026-12-29 20:19:10 | [CVE-2026-133887](https://nvd.nist.gov/vuln/detail/CVE-2026-133887) | Medium | 5.9 | Issue summary: Verifying an RSA signature with X9.31 padding may dereference a NULL pointer when the RSA operation prod… |
| 2026-12-29 20:19:11 | [CVE-2026-136763](https://nvd.nist.gov/vuln/detail/CVE-2026-136763) |  |  | Issue summary: A server that uses GOST key exchange cipher suites and requests a client certificate may complete a rene… |
| 2026-12-29 20:19:18 | [CVE-2026-160797](https://nvd.nist.gov/vuln/detail/CVE-2026-160797) | High | 8.7 | Simple Client Dashboard (WordPress plugin webmaster-user-role) through 2.1.7.30 contains a privilege escalation vulnera… |
| 2026-12-29 20:19:18 | [CVE-2026-161295](https://nvd.nist.gov/vuln/detail/CVE-2026-161295) | Critical | 9.2 | Rocket Terminal Emulator Web Edition (RTE Web) and Rocket Web Deployment Manager (WDM) store a hard-coded secret servic… |
| 2026-12-29 20:19:18 | [CVE-2026-161296](https://nvd.nist.gov/vuln/detail/CVE-2026-161296) | Medium | 6.9 | Rocket Terminal Emulator Web Edition (RTE Web) and Rocket Web Deployment Manager (WDM) disables authentication by defau… |
| 2026-12-29 20:19:19 | [CVE-2026-161504](https://nvd.nist.gov/vuln/detail/CVE-2026-161504) | Medium | 4.8 | A vulnerability was identified in IDRIX VeraCrypt up to 1.26.31. This impacts the function TCOpenVolume of the file src… |
| 2026-12-29 20:19:19 | [CVE-2026-161506](https://nvd.nist.gov/vuln/detail/CVE-2026-161506) | Medium | 5.5 | A security flaw has been discovered in CodeIgniter up to 4.7.6. Affected is the function URI::filterPath/Router::handle… |
| 2026-12-29 20:19:19 | [CVE-2026-161523](https://nvd.nist.gov/vuln/detail/CVE-2026-161523) | Low | 2.1 | A weakness has been identified in smithyhq sqladmin up to 0.34.0. Affected by this vulnerability is the function Admin.… |
| 2026-12-29 20:19:19 | [CVE-2026-161525](https://nvd.nist.gov/vuln/detail/CVE-2026-161525) | Low | 2.1 | A security vulnerability has been detected in doramart DoraCMS up to 1.1.1. Affected by this issue is the function sent… |
| 2026-12-29 20:19:20 | [CVE-2026-162110](https://nvd.nist.gov/vuln/detail/CVE-2026-162110) | High | 7.5 | HTML Minifier is a highly effective, configurable, and well-tested web page minifier. Prior to 5.6.1, HTML Minifier use… |
| 2026-12-29 20:19:20 | [CVE-2026-162111](https://nvd.nist.gov/vuln/detail/CVE-2026-162111) | Medium | 6.1 | HTML Minifier is an HTML minifier written in JavaScript. From 1.5.0 until 5.6.0, the minifiers can decode escaped closi… |
| 2026-12-29 20:19:21 | [CVE-2026-162112](https://nvd.nist.gov/vuln/detail/CVE-2026-162112) | Medium | 4.7 | HTML Minifier is an HTML minifier written in JavaScript. From 0.6.7 until 5.6.0, the minifyURLs option compares and sho… |
| 2026-12-29 20:19:21 | [CVE-2026-162114](https://nvd.nist.gov/vuln/detail/CVE-2026-162114) | Medium | 5.3 | janeczku Calibre-Web before 0.6.28 contains a missing authorization vulnerability that allows authenticated users witho… |
| 2026-12-29 20:19:21 | [CVE-2026-162115](https://nvd.nist.gov/vuln/detail/CVE-2026-162115) | Medium | 4.7 | HTML Minifier is an HTML minifier written in JavaScript. From 5.0.0 until 5.5.1, minifyCSS can decode CSS escapes in st… |
| 2026-12-29 20:19:21 | [CVE-2026-162116](https://nvd.nist.gov/vuln/detail/CVE-2026-162116) | Medium | 4.8 | Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. From 6.0.0-0 until 6.13.15,… |
| 2026-12-29 20:19:21 | [CVE-2026-162117](https://nvd.nist.gov/vuln/detail/CVE-2026-162117) | Medium | 5.3 | UAParser.js is a JavaScript library to detect browsers, operating systems, CPUs, and devices from user-agent data. From… |
| 2026-12-29 20:19:22 | [CVE-2026-54392](https://nvd.nist.gov/vuln/detail/CVE-2026-54392) | High | 8.7 | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the SMS notification module (lib/Notify/s… |
| 2026-12-29 20:19:22 | [CVE-2026-56108](https://nvd.nist.gov/vuln/detail/CVE-2026-56108) | High | 8.7 | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the fping_loop() function of the nmisd da… |
| 2026-12-29 20:19:22 | [CVE-2026-56110](https://nvd.nist.gov/vuln/detail/CVE-2026-56110) | High | 8.7 | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the netsend escalation method of process_… |
| 2026-12-29 20:19:22 | [CVE-2026-58117](https://nvd.nist.gov/vuln/detail/CVE-2026-58117) | High | 8.7 | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in port-based service monitoring in lib/NMIS… |
| 2026-12-29 20:19:22 | [CVE-2026-72896](https://nvd.nist.gov/vuln/detail/CVE-2026-72896) |  |  | Issue summary: An application that installs a CCM key before setting the IV length, tag length or L value may have its… |
| 2026-12-29 20:19:23 | [CVE-2026-82505](https://nvd.nist.gov/vuln/detail/CVE-2026-82505) | Medium | 6.0 | MediaCMS 7.7.0 through 9.10.3 contains an incorrect authorization vulnerability in the course_cleanup action of the bul… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
