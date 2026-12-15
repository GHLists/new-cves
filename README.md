# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 17:21 UTC

New CVEs published between 2026-12-15 16:19 UTC and 2026-12-15 17:21 UTC.

[Full CSV](data/new-cves-2026-12-15T17-21-23-656517Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 17:17:48 | [CVE-2026-112349](https://nvd.nist.gov/vuln/detail/CVE-2026-112349) | Critical | 9.3 | Imperial College London WACC Reference Compiler, as deployed prior to the December 2026 sandboxing of emulated programs… |
| 2026-12-15 17:17:49 | [CVE-2026-118580](https://nvd.nist.gov/vuln/detail/CVE-2026-118580) |  |  | Improper neutralization of whitespace vulnerability in Apache Tomcat allowed the LockoutRealm to be bypassed. This issu… |
| 2026-12-15 17:17:49 | [CVE-2026-119252](https://nvd.nist.gov/vuln/detail/CVE-2026-119252) |  |  | Error versions before 0.17032 for Perl allow CPU exhaustion via quadratic regex backtracking on the exception message i… |
| 2026-12-15 17:17:49 | [CVE-2026-132614](https://nvd.nist.gov/vuln/detail/CVE-2026-132614) |  |  | Missing release of resource after effective lifetime vulnerability in Apache Tomcat enables DoS via connection exhausti… |
| 2026-12-15 17:17:50 | [CVE-2026-133868](https://nvd.nist.gov/vuln/detail/CVE-2026-133868) |  |  | Missing release of memory after effective lifetime vulnerability in Apache Tomcat. This issue affects Apache Tomcat: fr… |
| 2026-12-15 17:17:50 | [CVE-2026-135103](https://nvd.nist.gov/vuln/detail/CVE-2026-135103) |  |  | Uncontrolled Resource Consumption vulnerability in Apache Tomcat during parsing of h2c connection preface can lead to a… |
| 2026-12-15 17:17:51 | [CVE-2026-135281](https://nvd.nist.gov/vuln/detail/CVE-2026-135281) |  |  | Buffer under-read vulnerability in Apache Tomcat meant that a large non-blocking write could result in the response bod… |
| 2026-12-15 17:17:51 | [CVE-2026-135329](https://nvd.nist.gov/vuln/detail/CVE-2026-135329) |  |  | Inconsistent interpretation of HTTP requests ('HTTP Request/Response smuggling') vulnerability in Apache Tomcat's AJP c… |
| 2026-12-15 17:17:51 | [CVE-2026-135902](https://nvd.nist.gov/vuln/detail/CVE-2026-135902) |  |  | Incorrect implementation of authentication algorithm vulnerability in Apache Tomcat allowed authentication bypass when… |
| 2026-12-15 17:17:51 | [CVE-2026-136450](https://nvd.nist.gov/vuln/detail/CVE-2026-136450) |  |  | Insertion of sensitive information into Externally-Accessible file or directory vulnerability in Apache Tomcat due to m… |
| 2026-12-15 17:17:51 | [CVE-2026-136767](https://nvd.nist.gov/vuln/detail/CVE-2026-136767) |  |  | Inconsistent interpretation of HTTP requests ('HTTP Request/Response smuggling') vulnerability in Apache Tomcat due to… |
| 2026-12-15 17:17:52 | [CVE-2026-136989](https://nvd.nist.gov/vuln/detail/CVE-2026-136989) |  |  | Incorrect object recycling and re-use vulnerability in Apache Tomcat when an HTTP/2 stream is closed during async proce… |
| 2026-12-15 17:17:55 | [CVE-2026-149919](https://nvd.nist.gov/vuln/detail/CVE-2026-149919) |  |  | Clone versions before 0.52 for Perl copy perl-internal and XS extension magic to the clone, causing memory corruption a… |
| 2026-12-15 17:17:58 | [CVE-2026-151076](https://nvd.nist.gov/vuln/detail/CVE-2026-151076) |  |  | Clone versions from 0.48_07 before 0.52 for Perl corrupt hash keys containing non-ASCII bytes when cloning a threads::s… |
| 2026-12-15 17:17:58 | [CVE-2026-151776](https://nvd.nist.gov/vuln/detail/CVE-2026-151776) |  |  | CryptX versions before 0.091_002 for Perl allow CPU exhaustion via an oversized modulus or public exponent in Crypt::PK… |
| 2026-12-15 17:17:58 | [CVE-2026-152762](https://nvd.nist.gov/vuln/detail/CVE-2026-152762) | Critical | 9.3 | XWiki Platform is a generic wiki platform. A vulnerability present in the root parameter of the Children macro allows a… |
| 2026-12-15 17:17:58 | [CVE-2026-152807](https://nvd.nist.gov/vuln/detail/CVE-2026-152807) | Medium | 6.3 | XWiki Platform is a generic wiki platform. The tool used to generate the messageID tokens of the Invitation Application… |
| 2026-12-15 17:17:59 | [CVE-2026-71977](https://nvd.nist.gov/vuln/detail/CVE-2026-71977) | Medium | 6.3 | Instatic before 0.0.18 contains a web cache poisoning vulnerability in the Layer C hole fragment endpoint (/_instatic/h… |
| 2026-12-15 17:17:59 | [CVE-2026-94232](https://nvd.nist.gov/vuln/detail/CVE-2026-94232) |  |  | Improper input validation vulnerability in Apache Tomcat due to incomplete fix for CVE-2026-65637. This issue affects A… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
