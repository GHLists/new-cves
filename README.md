# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 23:22 UTC

New CVEs published between 2026-11-30 22:20 UTC and 2026-11-30 23:22 UTC.

[Full CSV](data/new-cves-2026-11-30T23-22-42-37467Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 23:17:22 | [CVE-2026-107934](https://nvd.nist.gov/vuln/detail/CVE-2026-107934) | Critical | 9.1 | A privilege escalation from host to domain admin vulnerability was found in the FreeIPA project. The krbPrincipalMatch… |
| 2026-11-30 23:17:22 | [CVE-2026-108122](https://nvd.nist.gov/vuln/detail/CVE-2026-108122) | Critical | 9.8 | A flaw was found in FreeIPA. When NT hash generation is disabled, the `ipaNTHash` attribute written on the next passwor… |
| 2026-11-30 23:17:22 | [CVE-2026-109159](https://nvd.nist.gov/vuln/detail/CVE-2026-109159) | High | 8.2 | A flaw was found in FreeIPA. A directory principal holding only the right to add new entries in the directory can creat… |
| 2026-11-30 23:17:22 | [CVE-2026-115422](https://nvd.nist.gov/vuln/detail/CVE-2026-115422) | Critical | 9.8 | A flaw was found in 389 Directory Server. The Virtual List View (VLV) candidate-list construction evaluates LDAP search… |
| 2026-11-30 23:17:23 | [CVE-2026-138277](https://nvd.nist.gov/vuln/detail/CVE-2026-138277) | Low | 2.3 | Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in Apache Commons BC… |
| 2026-11-30 23:17:23 | [CVE-2026-139861](https://nvd.nist.gov/vuln/detail/CVE-2026-139861) | Medium | 5.5 | A vulnerability was determined in itsourcecode Stock Management System 1.0. Affected is an unknown function of the file… |
| 2026-11-30 23:17:23 | [CVE-2026-139862](https://nvd.nist.gov/vuln/detail/CVE-2026-139862) | Medium | 5.5 | A vulnerability was identified in itsourcecode Stock Management System 1.0. Affected by this vulnerability is an unknow… |
| 2026-11-30 23:17:23 | [CVE-2026-139863](https://nvd.nist.gov/vuln/detail/CVE-2026-139863) | Medium | 5.5 | A weakness has been identified in itsourcecode Stock Management System 1.0. This affects an unknown part of the file ph… |
| 2026-11-30 23:17:23 | [CVE-2026-139886](https://nvd.nist.gov/vuln/detail/CVE-2026-139886) | Medium | 4.8 | A vulnerability has been found in ApodexAI FrontierAgent up to 0.1.0. The impacted element is the function PermissionSt… |
| 2026-11-30 23:17:24 | [CVE-2026-140095](https://nvd.nist.gov/vuln/detail/CVE-2026-140095) | High | 8.7 | python-semver is a Python package for working with Semantic Versioning. Prior to 3.1.3, semver.Version.parse accepted a… |
| 2026-11-30 23:17:24 | [CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) | Critical | 9.1 | Vite is a frontend tooling framework for JavaScript. From 4.0.0 until 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7 in Vite, an… |
| 2026-11-30 23:17:24 | [CVE-2026-140098](https://nvd.nist.gov/vuln/detail/CVE-2026-140098) | Medium | 6.9 | Vite is a frontend tooling framework for JavaScript. In 8.4.0-beta.1, a network-exposed development server can register… |
| 2026-11-30 23:17:24 | [CVE-2026-140099](https://nvd.nist.gov/vuln/detail/CVE-2026-140099) | Low | 3.7 | Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.4, pk… |
| 2026-11-30 23:17:24 | [CVE-2026-140102](https://nvd.nist.gov/vuln/detail/CVE-2026-140102) | High | 7.5 | http-proxy-middleware is node.js http-proxy middleware. From 0.8.0 until 2.0.12, 3.0.11, and 4.2.2, an Upgrade request… |
| 2026-11-30 23:17:24 | [CVE-2026-140103](https://nvd.nist.gov/vuln/detail/CVE-2026-140103) | Medium | 5.4 | http-proxy-middleware is node.js http-proxy middleware. From 2.0.9 until 2.0.11, 3.0.8, and 4.2.1, fixRequestBody treat… |
| 2026-11-30 23:17:27 | [CVE-2026-90958](https://nvd.nist.gov/vuln/detail/CVE-2026-90958) | Critical | 9.1 | A flaw was found in FreeIPA. When AD-trust/SMB support is enabled, SMB/NTLM authentication does not increment the accou… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
