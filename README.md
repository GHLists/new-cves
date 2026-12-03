# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 11:19 UTC

New CVEs published between 2026-12-03 10:19 UTC and 2026-12-03 11:19 UTC.

[Full CSV](data/new-cves-2026-12-03T11-19-05-770317Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 11:17:18 | [CVE-2026-109578](https://nvd.nist.gov/vuln/detail/CVE-2026-109578) | High | 7.1 | A denial of service vulnerability was discovered in the Bluetooth Low Energy (BLE) capture functionality of Guardian Ai… |
| 2026-12-03 11:17:20 | [CVE-2026-109845](https://nvd.nist.gov/vuln/detail/CVE-2026-109845) | High | 7.1 | A denial of service vulnerability was discovered in the WPA handshake processing functionality of Guardian Air due to i… |
| 2026-12-03 11:17:20 | [CVE-2026-115488](https://nvd.nist.gov/vuln/detail/CVE-2026-115488) |  |  | TLS 1.2 renegotiation can disclose memory during output buffer resize |
| 2026-12-03 11:17:20 | [CVE-2026-115489](https://nvd.nist.gov/vuln/detail/CVE-2026-115489) |  |  | Non-null-terminated output from `mbedtls_x509_dn_gets()` |
| 2026-12-03 11:17:20 | [CVE-2026-115490](https://nvd.nist.gov/vuln/detail/CVE-2026-115490) |  |  | TLS client completes a TLS 1.3 handshake without secret keying material |
| 2026-12-03 11:17:21 | [CVE-2026-115491](https://nvd.nist.gov/vuln/detail/CVE-2026-115491) |  |  | TLS 1.3 session ticket rejection resource leak |
| 2026-12-03 11:17:21 | [CVE-2026-115492](https://nvd.nist.gov/vuln/detail/CVE-2026-115492) |  |  | AES timing side channel through flash reads to ROM table |
| 2026-12-03 11:17:21 | [CVE-2026-115493](https://nvd.nist.gov/vuln/detail/CVE-2026-115493) |  |  | Spectre-PHT bypass of hardware AES and GCM |
| 2026-12-03 11:17:21 | [CVE-2026-116375](https://nvd.nist.gov/vuln/detail/CVE-2026-116375) |  |  | TLS 1.3 HRR can bypass SNI-based client authentication |
| 2026-12-03 11:17:21 | [CVE-2026-116462](https://nvd.nist.gov/vuln/detail/CVE-2026-116462) |  |  | Strict name matching in certificate revocation |
| 2026-12-03 11:17:21 | [CVE-2026-118472](https://nvd.nist.gov/vuln/detail/CVE-2026-118472) | High | 7.5 | A flaw was found in 389 Directory Server. A missing validation check in the Virtual List View (VLV) byValue candidate-t… |
| 2026-12-03 11:17:21 | [CVE-2026-119584](https://nvd.nist.gov/vuln/detail/CVE-2026-119584) | High | 7.5 | A memory leak was found in 389 Directory Server (389-ds-base). When processing an LDAP SearchRequest whose SubstringFil… |
| 2026-12-03 11:17:33 | [CVE-2026-143823](https://nvd.nist.gov/vuln/detail/CVE-2026-143823) | Medium | 4.3 | A flaw was found in MLflow where credential-redaction regular expressions used when handling skill registration errors… |
| 2026-12-03 11:17:33 | [CVE-2026-143881](https://nvd.nist.gov/vuln/detail/CVE-2026-143881) | Medium | 6.3 | The MongoDB PHP Driver does not neutralize NUL characters in the user name and password values it places into the messa… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
