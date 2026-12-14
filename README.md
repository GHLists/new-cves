# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 14:19 UTC

New CVEs published between 2026-12-14 13:22 UTC and 2026-12-14 14:19 UTC.

[Full CSV](data/new-cves-2026-12-14T14-19-19-884968Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 14:17:11 | [CVE-2026-137813](https://nvd.nist.gov/vuln/detail/CVE-2026-137813) | Low | 2.3 | Missing authorization in the REST API endpoint for updating hosts in Checkmk <2.5.0p24, <2.4.0p44 and 2.3.0 (EOL) allow… |
| 2026-12-14 14:17:11 | [CVE-2026-135412](https://nvd.nist.gov/vuln/detail/CVE-2026-135412) | High | 8.7 | Inefficient algorithmic complexity in the certificate verification error path in OpenVPN version 2.6.0 through 2.6.23 a… |
| 2026-12-14 14:17:12 | [CVE-2026-150218](https://nvd.nist.gov/vuln/detail/CVE-2026-150218) | High | 8.7 | Nagios XI before 2026R2.1 contains an unauthenticated server-side request forgery vulnerability in the legacy dashlet w… |
| 2026-12-14 14:17:13 | [CVE-2026-150219](https://nvd.nist.gov/vuln/detail/CVE-2026-150219) | Medium | 5.1 | Nagios XI before 2026R2.1 contains a reflected cross-site scripting vulnerability in the legacy RSS dashlet where rss_d… |
| 2026-12-14 14:17:15 | [CVE-2026-151117](https://nvd.nist.gov/vuln/detail/CVE-2026-151117) | High | 8.6 | A vulnerability has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this issue is the function ping_test/… |
| 2026-12-14 14:17:15 | [CVE-2026-151118](https://nvd.nist.gov/vuln/detail/CVE-2026-151118) | Critical | 9.3 | A vulnerability was found in TRENDnet TEW-635BRM up to 20261115. This affects the function addPortForward/delPortForwar… |
| 2026-12-14 14:17:15 | [CVE-2026-151156](https://nvd.nist.gov/vuln/detail/CVE-2026-151156) | Critical | 9.3 | A security vulnerability has been detected in Ruijie ReyeeOS 2.248. Impacted is an unknown function of the component Ea… |
| 2026-12-14 14:17:16 | [CVE-2026-151157](https://nvd.nist.gov/vuln/detail/CVE-2026-151157) | Medium | 5.3 | A vulnerability was detected in Suwayomi Suwayomi-Server up to 2.4.2372. The affected element is the function installFi… |
| 2026-12-14 14:17:16 | [CVE-2026-151407](https://nvd.nist.gov/vuln/detail/CVE-2026-151407) | Medium | 6.5 | A flaw was found in Red Hat OpenShift Logging's LokiStack gateway. The gateway authorizes LogQL queries using selector… |
| 2026-12-14 14:17:16 | [CVE-2026-151414](https://nvd.nist.gov/vuln/detail/CVE-2026-151414) | High | 8.7 | XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be ins… |
| 2026-12-14 14:17:16 | [CVE-2026-151442](https://nvd.nist.gov/vuln/detail/CVE-2026-151442) | Medium | 4.3 | A flaw was found in the keycloak-services component of Keycloak, which handles authentication and authorization service… |
| 2026-12-14 14:17:16 | [CVE-2026-151563](https://nvd.nist.gov/vuln/detail/CVE-2026-151563) | Critical | 9.3 | XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be ins… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
