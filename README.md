# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-25 11:19 UTC

New CVEs published between 2026-12-25 10:19 UTC and 2026-12-25 11:19 UTC.

[Full CSV](data/new-cves-2026-12-25T11-19-26-148222Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-25 11:17:59 | [CVE-2022-51037](https://nvd.nist.gov/vuln/detail/CVE-2022-51037) | High | 8.7 | node-fetch 3.0.0 through 3.3.2 and 4.0.0-beta.1 through 4.0.0-beta.4 contains an uncaught exception vulnerability in th… |
| 2026-12-25 11:18:00 | [CVE-2023-54429](https://nvd.nist.gov/vuln/detail/CVE-2023-54429) | High | 8.7 | http-proxy 0.5.10 through 1.18.1 contains an uncaught exception vulnerability in setupOutgoing() in lib/http-proxy/comm… |
| 2026-12-25 11:18:01 | [CVE-2026-108509](https://nvd.nist.gov/vuln/detail/CVE-2026-108509) | Medium | 4.8 | An improper access control vulnerability exists in the multi-screen collaboration module of the ZTE Z80 Ultra product.… |
| 2026-12-25 11:18:01 | [CVE-2026-159658](https://nvd.nist.gov/vuln/detail/CVE-2026-159658) | Medium | 6.9 | A security flaw has been discovered in emqx neuron 2.13.0/2.13.1/2.14.0/2.14.1/2.15.0. Affected by this vulnerability i… |
| 2026-12-25 11:18:01 | [CVE-2026-159659](https://nvd.nist.gov/vuln/detail/CVE-2026-159659) | Medium | 5.1 | A weakness has been identified in emqx neuron up to 2.15.0. Affected by this issue is some unknown functionality of the… |
| 2026-12-25 11:18:02 | [CVE-2026-159660](https://nvd.nist.gov/vuln/detail/CVE-2026-159660) | Medium | 6.9 | A security vulnerability has been detected in COROS APEX 2 Pro up to 3.1808.0. This affects an unknown part of the comp… |
| 2026-12-25 11:18:02 | [CVE-2026-159661](https://nvd.nist.gov/vuln/detail/CVE-2026-159661) | Medium | 6.9 | A vulnerability was detected in COROS APEX 2 Pro up to 3.1808.0. This vulnerability affects unknown code of the compone… |
| 2026-12-25 11:18:02 | [CVE-2026-159683](https://nvd.nist.gov/vuln/detail/CVE-2026-159683) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Cool Plugins Cryp… |
| 2026-12-25 11:18:02 | [CVE-2026-159697](https://nvd.nist.gov/vuln/detail/CVE-2026-159697) | High | 8.7 | NocoBase @nocobase/plugin-file-manager before 2.2.65 contains an incorrect authorization vulnerability in the attachmen… |
| 2026-12-25 11:18:03 | [CVE-2026-159698](https://nvd.nist.gov/vuln/detail/CVE-2026-159698) | High | 8.7 | TastyIgniter ti-theme-orange 4.1.5 before 4.6.2 contains an improper workflow enforcement vulnerability in Checkout::on… |
| 2026-12-25 11:18:03 | [CVE-2026-159699](https://nvd.nist.gov/vuln/detail/CVE-2026-159699) | Medium | 6.9 | TastyIgniter core 4.0.0 before 4.6.5 contains an authorization bypass vulnerability in ListController::index_onDelete()… |
| 2026-12-25 11:18:03 | [CVE-2026-159700](https://nvd.nist.gov/vuln/detail/CVE-2026-159700) | Critical | 9.3 | TastyIgniter core 4.0.0 before 4.6.5 contains a stored cross-site scripting vulnerability in the admin Table widget tha… |
| 2026-12-25 11:18:03 | [CVE-2026-159701](https://nvd.nist.gov/vuln/detail/CVE-2026-159701) | High | 8.6 | TastyIgniter ti-ext-api 4.0.0 before 4.6.6 contains a missing authorization vulnerability in AbstractRepository::setMod… |
| 2026-12-25 11:18:03 | [CVE-2026-159702](https://nvd.nist.gov/vuln/detail/CVE-2026-159702) | High | 8.7 | TastyIgniter ti-ext-user 4.0.0 before 4.4.3 and core 4.0.0 before 4.6.5 contain a mass assignment privilege escalation… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
