# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-13 17:18 UTC

New CVEs published between 2026-12-13 16:18 UTC and 2026-12-13 17:18 UTC.

[Full CSV](data/new-cves-2026-12-13T17-18-33-584935Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-13 17:18:10 | [CVE-2026-112367](https://nvd.nist.gov/vuln/detail/CVE-2026-112367) | High | 7.6 | An insecure direct object reference vulnerability in the API Key Creation API endpoint of Crafty Controller allows a re… |
| 2026-12-13 17:18:11 | [CVE-2026-114465](https://nvd.nist.gov/vuln/detail/CVE-2026-114465) | High | 8.2 | An insecure direct object reference vulnerability in the Server Tasks API component of Crafty Controller allows a remot… |
| 2026-12-13 17:18:11 | [CVE-2026-126600](https://nvd.nist.gov/vuln/detail/CVE-2026-126600) | Medium | 6.3 | An insecure direct object reference vulnerability in the TOTP Controller component of Crafty Controller allows a remote… |
| 2026-12-13 17:18:11 | [CVE-2026-126602](https://nvd.nist.gov/vuln/detail/CVE-2026-126602) | Medium | 5.3 | A resource allocation without limits or throttling vulnerability in the API Login component of Crafty Controller allows… |
| 2026-12-13 17:18:11 | [CVE-2026-126603](https://nvd.nist.gov/vuln/detail/CVE-2026-126603) | High | 8.2 | An insecure direct object reference vulnerability in the Webhook API component of Crafty Controller allows a remote, au… |
| 2026-12-13 17:18:11 | [CVE-2026-130448](https://nvd.nist.gov/vuln/detail/CVE-2026-130448) | Medium | 5.5 | Exported PDU protocol dissector crash in 4.6.0 to 4.6.9 and 4.4.0 to 4.4.19 allows denial of service |
| 2026-12-13 17:18:11 | [CVE-2026-133623](https://nvd.nist.gov/vuln/detail/CVE-2026-133623) | Medium | 5.5 | AMR audio codec crash in 4.6.0 to 4.6.9 and 4.4.0 to 4.4.19 allows denial of service |
| 2026-12-13 17:18:12 | [CVE-2026-144502](https://nvd.nist.gov/vuln/detail/CVE-2026-144502) | Medium | 6.5 | Missing authentication check in RegisterServer2 service of S2OPC Discovery Server allows an unauthenticated or foreign… |
| 2026-12-13 17:18:12 | [CVE-2026-148787](https://nvd.nist.gov/vuln/detail/CVE-2026-148787) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Realtyna Realtyna… |
| 2026-12-13 17:18:12 | [CVE-2026-150725](https://nvd.nist.gov/vuln/detail/CVE-2026-150725) | High | 7.7 | A vulnerability was identified in D-Link E15 1.20.01. This issue affects some unknown processing of the file /bin/httpd… |
| 2026-12-13 17:18:12 | [CVE-2026-150734](https://nvd.nist.gov/vuln/detail/CVE-2026-150734) | Medium | 5.5 | A weakness has been identified in pinpoint-apm pinpoint up to 4.0.1. This issue affects some unknown processing of the… |
| 2026-12-13 17:18:13 | [CVE-2026-150735](https://nvd.nist.gov/vuln/detail/CVE-2026-150735) | Medium | 5.5 | A security vulnerability has been detected in pinpoint-apm pinpoint up to 4.0.1. Impacted is an unknown function of the… |
| 2026-12-13 17:18:13 | [CVE-2026-150736](https://nvd.nist.gov/vuln/detail/CVE-2026-150736) | Low | 2.1 | A vulnerability was detected in pinpoint-apm pinpoint up to 3.1.1/4.0.1. The affected element is an unknown function of… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
