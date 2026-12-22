# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 10:18 UTC

New CVEs published between 2026-12-22 09:19 UTC and 2026-12-22 10:18 UTC.

[Full CSV](data/new-cves-2026-12-22T10-18-48-300724Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 10:18:00 | [CVE-2026-107939](https://nvd.nist.gov/vuln/detail/CVE-2026-107939) | High | 7.5 | A security vulnerability in HCL Commerce Transaction Server can allow an unauthenticated attacker to access user profil… |
| 2026-12-22 10:18:01 | [CVE-2026-137688](https://nvd.nist.gov/vuln/detail/CVE-2026-137688) | High | 8.2 | A flaw was found in QEMU's vhost-net implementation. A guest with a virtio-net device on the vhost-net data path can re… |
| 2026-12-22 10:18:02 | [CVE-2026-156832](https://nvd.nist.gov/vuln/detail/CVE-2026-156832) | Low | 1.9 | A security flaw has been discovered in MervinPraison PraisonAI up to 4.8.7. This affects the function _init_autonomy of… |
| 2026-12-22 10:18:02 | [CVE-2026-156833](https://nvd.nist.gov/vuln/detail/CVE-2026-156833) | Critical | 9.3 | A weakness has been identified in D-Link DIR-882 4.0.1. This vulnerability affects the function stun_udp_conn_req_handl… |
| 2026-12-22 10:18:02 | [CVE-2026-156834](https://nvd.nist.gov/vuln/detail/CVE-2026-156834) | Medium | 5.1 | A security vulnerability has been detected in xuxueli xxl-job up to 3.5.0. This issue affects the function doAlarm of t… |
| 2026-12-22 10:18:02 | [CVE-2026-156835](https://nvd.nist.gov/vuln/detail/CVE-2026-156835) | Low | 2.1 | A vulnerability was detected in go-vela Vela up to 0.28.10. Impacted is the function Login of the file scm/github/authe… |
| 2026-12-22 10:18:03 | [CVE-2026-157175](https://nvd.nist.gov/vuln/detail/CVE-2026-157175) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in POSIMYTH Innovations Nex… |
| 2026-12-22 10:18:03 | [CVE-2026-157176](https://nvd.nist.gov/vuln/detail/CVE-2026-157176) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in POSIMYTH Innovations Nex… |
| 2026-12-22 10:18:04 | [CVE-2026-85041](https://nvd.nist.gov/vuln/detail/CVE-2026-85041) | High | 7.8 | A flaw was found in insights-core. Insufficient validation of executable paths derived from running process information… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
