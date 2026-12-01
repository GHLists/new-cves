# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 03:21 UTC

New CVEs published between 2026-12-01 02:19 UTC and 2026-12-01 03:21 UTC.

[Full CSV](data/new-cves-2026-12-01T03-21-34-623398Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 03:17:11 | [CVE-2026-105843](https://nvd.nist.gov/vuln/detail/CVE-2026-105843) | High | 7.7 | A flaw was found in OpenShift Router. The regular expression used to validate the haproxy.router.openshift.io/hsts_head… |
| 2026-12-01 03:17:11 | [CVE-2026-109101](https://nvd.nist.gov/vuln/detail/CVE-2026-109101) | Medium | 6.8 | A post-authentication buffer overflow vulnerability in the configuration-restoration CGI program of Zyxel GS1200-5v3 sw… |
| 2026-12-01 03:17:12 | [CVE-2026-109102](https://nvd.nist.gov/vuln/detail/CVE-2026-109102) | High | 8.8 | A buffer overflow vulnerability in the logon CGI program of Zyxel GS1200-5v3 switch firmware versions through 1.00(ACPS… |
| 2026-12-01 03:17:12 | [CVE-2026-109103](https://nvd.nist.gov/vuln/detail/CVE-2026-109103) | Medium | 6.8 | A post-authentication buffer overflow vulnerability in the password modification CGI program of Zyxel GS1200-5v3 switch… |
| 2026-12-01 03:17:12 | [CVE-2026-109104](https://nvd.nist.gov/vuln/detail/CVE-2026-109104) | Medium | 4.5 | A post-authentication out-of-bounds write vulnerability in the ZON function of Zyxel GS1200-5v3 switch firmware version… |
| 2026-12-01 03:17:13 | [CVE-2026-115423](https://nvd.nist.gov/vuln/detail/CVE-2026-115423) | Medium | 6.5 | A flaw was found in FreeIPA. An access control instruction (ACI) intended to allow presence-checking on password and Ke… |
| 2026-12-01 03:17:13 | [CVE-2026-139979](https://nvd.nist.gov/vuln/detail/CVE-2026-139979) | Medium | 5.5 | A security vulnerability has been detected in Frangoteam FUXA up to 1.3.5. This affects an unknown part of the file ser… |
| 2026-12-01 03:17:13 | [CVE-2026-139980](https://nvd.nist.gov/vuln/detail/CVE-2026-139980) | Low | 2.1 | A vulnerability was detected in PerfreeBlog up to 4.0.11. Affected by this issue is the function buildPage of the file… |
| 2026-12-01 03:17:13 | [CVE-2026-139981](https://nvd.nist.gov/vuln/detail/CVE-2026-139981) | Low | 2.1 | A flaw has been found in PerfreeBlog up to 4.0.11. This affects an unknown part of the file CodegenController.java of t… |
| 2026-12-01 03:17:14 | [CVE-2026-139982](https://nvd.nist.gov/vuln/detail/CVE-2026-139982) | Medium | 5.5 | A vulnerability was found in PerfreeBlog up to 4.0.11. This issue affects the function buildPage of the file MyBatisUti… |
| 2026-12-01 03:17:14 | [CVE-2026-140038](https://nvd.nist.gov/vuln/detail/CVE-2026-140038) | Medium | 5.1 | A flaw was found in the gprofng component of binutils. The utility creates temporary directories in shared locations us… |
| 2026-12-01 03:17:14 | [CVE-2026-140039](https://nvd.nist.gov/vuln/detail/CVE-2026-140039) | Medium | 5.7 | A flaw was found in libproxy. When Proxy Auto-Configuration (PAC) or Web Proxy Auto-Discovery (WPAD) is enabled, libpro… |
| 2026-12-01 03:17:14 | [CVE-2026-140063](https://nvd.nist.gov/vuln/detail/CVE-2026-140063) | Medium | 6.5 | A flaw was found in glib2. An authenticated remote attacker can cause a Denial of Service (DoS) by sending a crafted D-… |
| 2026-12-01 03:17:14 | [CVE-2026-140124](https://nvd.nist.gov/vuln/detail/CVE-2026-140124) | Medium | 6.5 | A flaw was found in glib2. When an application initiates a connection to an untrusted D-Bus endpoint, a malicious peer… |
| 2026-12-01 03:17:15 | [CVE-2026-140330](https://nvd.nist.gov/vuln/detail/CVE-2026-140330) | High | 7.4 | A flaw was found in oauth-proxy. An unauthenticated remote attacker can bypass authentication to access protected resou… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
