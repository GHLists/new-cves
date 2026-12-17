# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-17 21:19 UTC

New CVEs published between 2026-12-17 20:21 UTC and 2026-12-17 21:19 UTC.

[Full CSV](data/new-cves-2026-12-17T21-19-48-581941Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-17 21:18:03 | [CVE-2026-152674](https://nvd.nist.gov/vuln/detail/CVE-2026-152674) | High | 8.6 | Incorrect authorization in the identity provider group mapping feature of Loom for AWS before version 1.8.2 might allow… |
| 2026-12-17 21:18:03 | [CVE-2026-152992](https://nvd.nist.gov/vuln/detail/CVE-2026-152992) | High | 8.6 | Authorization bypass through a user-controlled key in the resource group isolation feature of Loom for AWS before versi… |
| 2026-12-17 21:18:03 | [CVE-2026-152993](https://nvd.nist.gov/vuln/detail/CVE-2026-152993) | High | 8.3 | Authorization bypass through a user-controlled key in the tool server credential storage feature of Loom for AWS before… |
| 2026-12-17 21:18:03 | [CVE-2026-152994](https://nvd.nist.gov/vuln/detail/CVE-2026-152994) | High | 8.3 | Incorrect authorization in multiple features of Loom for AWS before version 1.10.6 might allow an authenticated user to… |
| 2026-12-17 21:18:04 | [CVE-2026-152996](https://nvd.nist.gov/vuln/detail/CVE-2026-152996) | High | 8.3 | Cross-site scripting in the OAuth authorization endpoint handling of Loom for AWS before version 1.9.0 might allow a th… |
| 2026-12-17 21:18:06 | [CVE-2026-154223](https://nvd.nist.gov/vuln/detail/CVE-2026-154223) | High | 8.2 | Access of resource using incompatible type in the MQTT5 client in AWS aws-c-mqtt before 1.1.2 might allow a remote acto… |
| 2026-12-17 21:18:06 | [CVE-2026-154269](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) | Medium | 5.3 | Incorrect Authorization vulnerability in Drupal Drupal core allows Forceful Browsing. This issue affects Drupal core ve… |
| 2026-12-17 21:18:06 | [CVE-2026-154271](https://nvd.nist.gov/vuln/detail/CVE-2026-154271) |  |  | Incorrect Authorization vulnerability in Drupal GraphQL allows Forceful Browsing. This issue affects GraphQL versions:… |
| 2026-12-17 21:18:06 | [CVE-2026-154272](https://nvd.nist.gov/vuln/detail/CVE-2026-154272) |  |  | Incorrect Authorization vulnerability in Drupal JSON:API Resources allows Forceful Browsing. This issue affects JSON:AP… |
| 2026-12-17 21:18:06 | [CVE-2026-154273](https://nvd.nist.gov/vuln/detail/CVE-2026-154273) |  |  | Incorrect Authorization vulnerability in Drupal GraphQL Core Schema allows Forceful Browsing. This issue affects GraphQ… |
| 2026-12-17 21:18:06 | [CVE-2026-154274](https://nvd.nist.gov/vuln/detail/CVE-2026-154274) |  |  | Incorrect Authorization vulnerability in Drupal Key auth allows Forceful Browsing. This issue affects Key auth versions… |
| 2026-12-17 21:18:07 | [CVE-2026-154275](https://nvd.nist.gov/vuln/detail/CVE-2026-154275) |  |  | Insertion of Sensitive Information into Log File vulnerability in Drupal REST Log allows Remote Services with Stolen Cr… |
| 2026-12-17 21:18:07 | [CVE-2026-154276](https://nvd.nist.gov/vuln/detail/CVE-2026-154276) |  |  | Incorrect Authorization vulnerability in Drupal JSON:API Search API allows Forceful Browsing. This issue affects JSON:A… |
| 2026-12-17 21:18:07 | [CVE-2026-154393](https://nvd.nist.gov/vuln/detail/CVE-2026-154393) |  |  | VINCE (Vulnerability Information and Coordination Environment) exposes two VinceComm views, ViewStatusView (/vince/comm… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
