# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 04:18 UTC

New CVEs published between 2026-12-28 03:18 UTC and 2026-12-28 04:18 UTC.

[Full CSV](data/new-cves-2026-12-28T04-18-47-183904Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 04:18:01 | [CVE-2026-158844](https://nvd.nist.gov/vuln/detail/CVE-2026-158844) | High | 8.6 | A missing authorization vulnerability exists in GROWI. If this vulnerability is exploited, a user with a valid login se… |
| 2026-12-28 04:18:01 | [CVE-2026-160491](https://nvd.nist.gov/vuln/detail/CVE-2026-160491) | Low | 2.1 | A vulnerability was found in eitchtee WYGIWYH up to 0.26.1. This impacts an unknown function of the file app/apps/trans… |
| 2026-12-28 04:18:02 | [CVE-2026-160492](https://nvd.nist.gov/vuln/detail/CVE-2026-160492) | Low | 2.1 | A vulnerability was determined in ikhsan3adi absensi-karyawan-gps-barcode up to 67c69769bc4f9fc399a3f8ddd09e1edcca1694d… |
| 2026-12-28 04:18:02 | [CVE-2026-160493](https://nvd.nist.gov/vuln/detail/CVE-2026-160493) | Medium | 5.3 | A vulnerability was identified in EricLBuehler mistral.rs up to 0.8.4. Affected by this vulnerability is the function u… |
| 2026-12-28 04:18:02 | [CVE-2026-160494](https://nvd.nist.gov/vuln/detail/CVE-2026-160494) | Medium | 6.9 | A security flaw has been discovered in EricLBuehler mistral.rs up to 0.8.17. Affected by this issue is the function par… |
| 2026-12-28 04:18:03 | [CVE-2026-160687](https://nvd.nist.gov/vuln/detail/CVE-2026-160687) | High | 8.7 | Geode Server (geode-sdk/server) 0.1.0 before 0.61.4 does not effectively rate-limit the POST /v1/login/github/poll endp… |
| 2026-12-28 04:18:03 | [CVE-2026-160688](https://nvd.nist.gov/vuln/detail/CVE-2026-160688) | Medium | 5.1 | Geode Server (geode-sdk/server) 0.56.0 before 0.61.4 re-downloads mod files from their original download URLs during th… |
| 2026-12-28 04:18:03 | [CVE-2026-160689](https://nvd.nist.gov/vuln/detail/CVE-2026-160689) | Medium | 5.3 | Geode Server (geode-sdk/server) 0.57.0 before 0.61.4 applies its server-side request forgery (SSRF) destination filter… |
| 2026-12-28 04:18:03 | [CVE-2026-160690](https://nvd.nist.gov/vuln/detail/CVE-2026-160690) | Critical | 9.4 | Geode Server (geode-sdk/server) 0.36.0 before 0.61.2 does not verify that a GitHub access token submitted to the POST /… |
| 2026-12-28 04:18:04 | [CVE-2026-160691](https://nvd.nist.gov/vuln/detail/CVE-2026-160691) | Critical | 9.5 | Geode Server (geode-sdk/server) 0.39.2 before 0.61.2 treats a GitHub app installation token scoped to a single reposito… |
| 2026-12-28 04:18:04 | [CVE-2026-160692](https://nvd.nist.gov/vuln/detail/CVE-2026-160692) | Critical | 9.0 | Geode Server (geode-sdk/server) 0.1.0 before 0.61.3 keys GitHub device-flow login attempts by client IP address, and th… |
| 2026-12-28 04:18:04 | [CVE-2026-160693](https://nvd.nist.gov/vuln/detail/CVE-2026-160693) | Medium | 6.9 | Geode Server (geode-sdk/server) 0.39.2 before 0.61.4 determines the client IP address from the client-controlled Forwar… |
| 2026-12-28 04:18:04 | [CVE-2026-86559](https://nvd.nist.gov/vuln/detail/CVE-2026-86559) | High | 8.8 | The ZTE ZXSCP 1.0 product contains an unauthenticated interface, enabling attackers to spoof certain camera models to a… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
