# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-25 20:22 UTC

New CVEs published between 2026-12-25 19:18 UTC and 2026-12-25 20:22 UTC.

[Full CSV](data/new-cves-2026-12-25T20-22-17-55468Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-25 20:18:17 | [CVE-2026-132811](https://nvd.nist.gov/vuln/detail/CVE-2026-132811) | Medium | 6.8 | In strongSwan before 6.2.0, a vulnerability in libcharon related to the handling of IKE_AUTH responses without an AUTH… |
| 2026-12-25 20:18:17 | [CVE-2026-132812](https://nvd.nist.gov/vuln/detail/CVE-2026-132812) | Low | 3.1 | In strongSwan before 6.2.0, a vulnerability in libcharon, libstrongswan, and the revocation plugin related to the handl… |
| 2026-12-25 20:18:17 | [CVE-2026-132813](https://nvd.nist.gov/vuln/detail/CVE-2026-132813) | High | 7.5 | In strongSwan before 6.2.0, a vulnerability in libpttls related to the handling of PT-TLS messages can result in a deni… |
| 2026-12-25 20:18:17 | [CVE-2026-132815](https://nvd.nist.gov/vuln/detail/CVE-2026-132815) | Medium | 6.5 | In strongSwan before 6.2.0, a vulnerability in libstrongswan related to the handling of certificate payloads in hash-an… |
| 2026-12-25 20:18:18 | [CVE-2026-132816](https://nvd.nist.gov/vuln/detail/CVE-2026-132816) | Medium | 5.3 | In strongSwan before 6.2.0, a vulnerability in libcharon related to the handling of IKEv1 fragments of the initial mess… |
| 2026-12-25 20:18:18 | [CVE-2026-132817](https://nvd.nist.gov/vuln/detail/CVE-2026-132817) | High | 7.5 | In strongSwan through 6.2.0, a vulnerability in libcharon related to the handling of an INFORMATIONAL request containin… |
| 2026-12-25 20:18:18 | [CVE-2026-132818](https://nvd.nist.gov/vuln/detail/CVE-2026-132818) | Medium | 5.3 | In strongSwan before 6.2.0, a vulnerability in the gmp and botan plugins related to the handling of very large RSA publ… |
| 2026-12-25 20:18:18 | [CVE-2026-132819](https://nvd.nist.gov/vuln/detail/CVE-2026-132819) | Medium | 5.3 | In strongSwan through 6.2.0, a vulnerability in the ha plugin related to the handling of long IKE and EAP identities ca… |
| 2026-12-25 20:18:18 | [CVE-2026-132820](https://nvd.nist.gov/vuln/detail/CVE-2026-132820) | High | 8.2 | In strongSwan before 6.2.0, a vulnerability in libstrongswan related to the parsing of OIDs for X.509 extensions can re… |
| 2026-12-25 20:18:18 | [CVE-2026-132821](https://nvd.nist.gov/vuln/detail/CVE-2026-132821) | Medium | 6.5 | In strongSwan before 6.2.0, a vulnerability in libcharon related to the handling of unprotected IKEv1 INFORMATIONAL mes… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
