# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 11:20 UTC

New CVEs published between 2026-12-22 10:18 UTC and 2026-12-22 11:20 UTC.

[Full CSV](data/new-cves-2026-12-22T11-20-56-130721Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 11:18:21 | [CVE-2017-20293](https://nvd.nist.gov/vuln/detail/CVE-2017-20293) | Critical | 9.3 | localeval before 15.3.0 contains a sandbox escape vulnerability in localeval() and the child.js message handler that al… |
| 2026-12-22 11:18:24 | [CVE-2018-25446](https://nvd.nist.gov/vuln/detail/CVE-2018-25446) | High | 8.7 | Servedir before 1.0.1 contains a path traversal vulnerability in lib/servedir.js that allows unauthenticated remote att… |
| 2026-12-22 11:18:24 | [CVE-2019-25787](https://nvd.nist.gov/vuln/detail/CVE-2019-25787) | Critical | 9.3 | require-node 1.1.5 before 1.3.4 and 2.0.0 before 2.0.4 contains a path traversal vulnerability in getModuleInstance() i… |
| 2026-12-22 11:18:24 | [CVE-2019-25788](https://nvd.nist.gov/vuln/detail/CVE-2019-25788) | Critical | 9.3 | wiki-plugin-datalog 0.1.0 before 0.1.6 contains an unauthenticated OS command injection vulnerability in the GET /plugi… |
| 2026-12-22 11:18:25 | [CVE-2019-25789](https://nvd.nist.gov/vuln/detail/CVE-2019-25789) | Critical | 9.3 | node-wifi before 2.0.12 contains an OS command injection vulnerability that allows attackers to execute operating syste… |
| 2026-12-22 11:18:26 | [CVE-2020-37291](https://nvd.nist.gov/vuln/detail/CVE-2020-37291) | Medium | 6.9 | json-merge-patch before 1.0.1 contains a prototype pollution vulnerability in the apply() function in lib/apply.js that… |
| 2026-12-22 11:18:27 | [CVE-2020-37292](https://nvd.nist.gov/vuln/detail/CVE-2020-37292) | Critical | 9.3 | git-tags-remote before 1.0.4 contains an OS command injection vulnerability in the lsRemoteTags() helper that allows at… |
| 2026-12-22 11:18:27 | [CVE-2020-37293](https://nvd.nist.gov/vuln/detail/CVE-2020-37293) | Critical | 9.3 | Keymetrics vizion before 2.1.0 contains an OS command injection vulnerability in git.revert() that concatenates the rev… |
| 2026-12-22 11:18:28 | [CVE-2021-48010](https://nvd.nist.gov/vuln/detail/CVE-2021-48010) | Critical | 9.3 | find-process 1.0.1 before 1.4.5 contains an OS command injection vulnerability in lib/find_process.js that allows attac… |
| 2026-12-22 11:18:28 | [CVE-2021-48031](https://nvd.nist.gov/vuln/detail/CVE-2021-48031) | Medium | 6.9 | rfc6902-ordered 0.1.0 before 11.1.1 contains a prototype pollution vulnerability in applyPatch() that allows attackers… |
| 2026-12-22 11:18:29 | [CVE-2026-116077](https://nvd.nist.gov/vuln/detail/CVE-2026-116077) | Medium | 6.3 | A flaw was found in ai-gateway-payload-processing. The default deployment configuration assigns excessive cluster-wide… |
| 2026-12-22 11:18:29 | [CVE-2026-126710](https://nvd.nist.gov/vuln/detail/CVE-2026-126710) | High | 8.8 | A flaw was found in models-as-a-service. The service incorrectly uses mutable display names rather than immutable ident… |
| 2026-12-22 11:18:30 | [CVE-2026-134857](https://nvd.nist.gov/vuln/detail/CVE-2026-134857) | Critical | 9.9 | A flaw was found in trustyai-service-operator. Overly permissive role-based access control (RBAC) permissions and missi… |
| 2026-12-22 11:18:34 | [CVE-2026-146965](https://nvd.nist.gov/vuln/detail/CVE-2026-146965) | Medium | 6.8 | The Advanced Order Export For WooCommerce WordPress plugin before 4.1.3 does not properly escape a sorting setting befo… |
| 2026-12-22 11:18:35 | [CVE-2026-149109](https://nvd.nist.gov/vuln/detail/CVE-2026-149109) | Critical | 9.1 | BookStack 0.28.0 before 26.12.1 contains an improper certificate validation vulnerability that allows man-in-the-middle… |
| 2026-12-22 11:18:35 | [CVE-2026-150101](https://nvd.nist.gov/vuln/detail/CVE-2026-150101) | Medium | 6.0 | yii2-grid places value of the valid integrity token in logs and error messages. An attacker who obtains the application… |
| 2026-12-22 11:18:35 | [CVE-2026-150102](https://nvd.nist.gov/vuln/detail/CVE-2026-150102) | High | 8.2 | yii2-grid uses a weak algorithm with a default salt to generate the token hash. This allows an attacker who obtains tok… |
| 2026-12-22 11:18:36 | [CVE-2026-151466](https://nvd.nist.gov/vuln/detail/CVE-2026-151466) | Critical | 9.3 | yii2-grid is vulnerable to an unrestricted file upload in its export download endpoint. The endpoint has no access cont… |
| 2026-12-22 11:18:37 | [CVE-2026-155128](https://nvd.nist.gov/vuln/detail/CVE-2026-155128) | High | 8.5 | A flaw was found in OADP self-service. When non-admin backups are enabled, a namespace tenant can supply an AWS credent… |
| 2026-12-22 11:18:37 | [CVE-2026-155471](https://nvd.nist.gov/vuln/detail/CVE-2026-155471) | Low | 2.0 | Creation of Temporary File in Directory with Insecure Permissions vulnerability in Plug.Upload in elixir-plug plug allo… |
| 2026-12-22 11:18:37 | [CVE-2026-156836](https://nvd.nist.gov/vuln/detail/CVE-2026-156836) | Low | 1.9 | A flaw has been found in code-projects Patient Management System 1.0. The affected element is the function informAllPat… |
| 2026-12-22 11:18:38 | [CVE-2026-156837](https://nvd.nist.gov/vuln/detail/CVE-2026-156837) | Low | 2.1 | A vulnerability has been found in umami-software Umami 3.4.1/3.5.0. The impacted element is the function canViewWebsite… |
| 2026-12-22 11:18:38 | [CVE-2026-156838](https://nvd.nist.gov/vuln/detail/CVE-2026-156838) | Medium | 5.5 | A vulnerability was found in BRF-Tech FileX up to 0.61.2. This affects the function HandleDownload of the file backend/… |
| 2026-12-22 11:18:38 | [CVE-2026-156839](https://nvd.nist.gov/vuln/detail/CVE-2026-156839) | Medium | 5.5 | A vulnerability was determined in Plasmic up to 595917ff483c0c8523863b6e656d1dbdc7f7cf56. This impacts the function get… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
