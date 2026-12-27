# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 04:19 UTC

New CVEs published between 2026-12-27 03:18 UTC and 2026-12-27 04:19 UTC.

[Full CSV](data/new-cves-2026-12-27T04-19-27-427914Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 04:18:04 | [CVE-2026-159221](https://nvd.nist.gov/vuln/detail/CVE-2026-159221) | High | 8.4 | DBMail before 3.5.7 is vulnerable to an unauthenticated IMAP client sending an empty CRAM-MD5 response to log into any… |
| 2026-12-27 04:18:04 | [CVE-2026-159222](https://nvd.nist.gov/vuln/detail/CVE-2026-159222) | Medium | 6.9 | DBMail before 3.5.7 has an integer overflow that leads to an out-of-bounds write in memcpy, and a dbmail-imapd process… |
| 2026-12-27 04:18:04 | [CVE-2026-160142](https://nvd.nist.gov/vuln/detail/CVE-2026-160142) | Low | 2.1 | A security vulnerability has been detected in doramart DoraCMS up to 1.1.1. The affected element is the function setTem… |
| 2026-12-27 04:18:04 | [CVE-2026-160143](https://nvd.nist.gov/vuln/detail/CVE-2026-160143) | Low | 2.0 | A vulnerability was detected in doramart DoraCMS up to 1.1.1. The impacted element is an unknown function of the file r… |
| 2026-12-27 04:18:05 | [CVE-2026-160144](https://nvd.nist.gov/vuln/detail/CVE-2026-160144) | Low | 2.1 | A flaw has been found in doramart DoraCMS up to 1.1.1. This affects an unknown function of the file routes/admin.js. Th… |
| 2026-12-27 04:18:05 | [CVE-2026-160145](https://nvd.nist.gov/vuln/detail/CVE-2026-160145) | Medium | 5.5 | A vulnerability has been found in doramart DoraCMS up to 1.1.1. This impacts the function updateOneByID of the file rou… |
| 2026-12-27 04:18:05 | [CVE-2026-160445](https://nvd.nist.gov/vuln/detail/CVE-2026-160445) | High | 8.8 | Mouthful 1.1.1 through 1.2.0 contains an authentication bypass vulnerability in Router.Login() that ignores the disable… |
| 2026-12-27 04:18:05 | [CVE-2026-160446](https://nvd.nist.gov/vuln/detail/CVE-2026-160446) | High | 8.7 | L-Shop 1.0.0-beta2 contains an insufficient verification of data authenticity vulnerability that allows unauthenticated… |
| 2026-12-27 04:18:05 | [CVE-2026-160447](https://nvd.nist.gov/vuln/detail/CVE-2026-160447) | Medium | 6.9 | VaulTLS 1.2.0 before 1.5.0 contains an improper certificate validation vulnerability in the ACME revoke_cert handler th… |
| 2026-12-27 04:18:06 | [CVE-2026-160448](https://nvd.nist.gov/vuln/detail/CVE-2026-160448) | Medium | 5.3 | Grav API Plugin 1.0.0 before 1.1.41 contains an incorrect authorization vulnerability in BlueprintUploadController that… |
| 2026-12-27 04:18:06 | [CVE-2026-160449](https://nvd.nist.gov/vuln/detail/CVE-2026-160449) | High | 8.3 | Portabase 1.38.0 before 1.39.3 contains an incorrect authorization vulnerability in restoreKeyFor() that allows organiz… |
| 2026-12-27 04:18:06 | [CVE-2026-160450](https://nvd.nist.gov/vuln/detail/CVE-2026-160450) | Medium | 5.3 | Wagtail 8.0 through 8.1.1 contains a missing authorization vulnerability in the API v3 copy_for_translation action that… |
| 2026-12-27 04:18:06 | [CVE-2026-160451](https://nvd.nist.gov/vuln/detail/CVE-2026-160451) | Low | 2.3 | Django-allauth 65.22.0 through 65.23.3 contains an insufficient session expiration vulnerability in the OpenID Connect… |
| 2026-12-27 04:18:06 | [CVE-2026-160452](https://nvd.nist.gov/vuln/detail/CVE-2026-160452) | High | 7.1 | Yunion Cloudpods through 4.1.0-rc.4 contains an external control of file name vulnerability in the image service becaus… |
| 2026-12-27 04:18:07 | [CVE-2026-160453](https://nvd.nist.gov/vuln/detail/CVE-2026-160453) | Medium | 4.8 | LibreNMS before 26.10.0 contains a stored cross-site scripting vulnerability in Url::overlibContent() and Url::overlibL… |
| 2026-12-27 04:18:07 | [CVE-2026-160454](https://nvd.nist.gov/vuln/detail/CVE-2026-160454) | Medium | 6.9 | Headplane before 0.8.4 contains an incorrect privilege assignment vulnerability that allows users with the write_users… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
