# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 19:22 UTC

New CVEs published between 2026-12-01 18:21 UTC and 2026-12-01 19:22 UTC.

[Full CSV](data/new-cves-2026-12-01T19-22-40-990123Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 19:17:11 | [CVE-2026-136936](https://nvd.nist.gov/vuln/detail/CVE-2026-136936) | Critical | 9.2 | Unverified ownership in WebPros SolusVM 2 WHMCS module before 1.0.75 allows WHMCS clients to take over SolusVM 2 accoun… |
| 2026-12-01 19:17:14 | [CVE-2026-140250](https://nvd.nist.gov/vuln/detail/CVE-2026-140250) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, tar.x incorrectly validates symboli… |
| 2026-12-01 19:17:14 | [CVE-2026-140251](https://nvd.nist.gov/vuln/detail/CVE-2026-140251) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, node-tar contains a path-reservati… |
| 2026-12-01 19:17:15 | [CVE-2026-140252](https://nvd.nist.gov/vuln/detail/CVE-2026-140252) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, during synchronous stream extracti… |
| 2026-12-01 19:17:15 | [CVE-2026-16010](https://nvd.nist.gov/vuln/detail/CVE-2026-16010) | Critical | 9.4 | Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in ABB Ability™ Edge… |
| 2026-12-01 19:17:15 | [CVE-2026-16011](https://nvd.nist.gov/vuln/detail/CVE-2026-16011) | High | 8.9 | Insertion of sensitive information into sent data vulnerability in ABB Ability™ Edgenius Gateway, ABB Ability™ Edgenius… |
| 2026-12-01 19:17:15 | [CVE-2026-16012](https://nvd.nist.gov/vuln/detail/CVE-2026-16012) | High | 8.4 | Client-Side Enforcement of Server-Side Security vulnerability in ABB Ability™ Edgenius Gateway and ABB Ability™ Edgeniu… |
| 2026-12-01 19:17:15 | [CVE-2026-18377](https://nvd.nist.gov/vuln/detail/CVE-2026-18377) | Critical | 9.3 | Authentication Bypass Using an Alternate Path or Channel vulnerability in ABB Ability™ Edgenius Gateway and ABB Ability… |
| 2026-12-01 19:17:16 | [CVE-2026-65682](https://nvd.nist.gov/vuln/detail/CVE-2026-65682) | Low | 2.3 | Plane before 1.4.3 contains a missing authorization vulnerability in the workspace draft-to-issue endpoint that allows… |
| 2026-12-01 19:17:16 | [CVE-2026-65684](https://nvd.nist.gov/vuln/detail/CVE-2026-65684) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-01 19:17:16 | [CVE-2026-66023](https://nvd.nist.gov/vuln/detail/CVE-2026-66023) | Low | 2.3 | GLPI 11.0.0 through 12.0.2 contains an authorization bypass vulnerability in form destination entity resolution that al… |
| 2026-12-01 19:17:16 | [CVE-2026-67202](https://nvd.nist.gov/vuln/detail/CVE-2026-67202) | High | 8.2 | AppFlowy-Cloud through 0.9.64 contains a missing authentication vulnerability in the file storage API that allows unaut… |
| 2026-12-01 19:17:16 | [CVE-2026-88960](https://nvd.nist.gov/vuln/detail/CVE-2026-88960) | Medium | 5.9 | An unauthenticated attacker who has obtained encrypted values from a Grafana database, for example from a backup, can s… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
