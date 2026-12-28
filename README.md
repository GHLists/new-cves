# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 06:20 UTC

New CVEs published between 2026-12-28 05:21 UTC and 2026-12-28 06:20 UTC.

[Full CSV](data/new-cves-2026-12-28T06-20-38-080786Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 06:18:22 | [CVE-2026-160598](https://nvd.nist.gov/vuln/detail/CVE-2026-160598) | Low | 2.1 | A vulnerability was determined in windmill-labs windmill up to 1.884.1. This impacts the function create_schedule of th… |
| 2026-12-28 06:18:22 | [CVE-2026-160599](https://nvd.nist.gov/vuln/detail/CVE-2026-160599) | Low | 2.1 | A vulnerability was identified in usememos memos up to 26.11.3/26.12.0-rc.2. Affected is the function findMemosByUID of… |
| 2026-12-28 06:18:22 | [CVE-2026-160600](https://nvd.nist.gov/vuln/detail/CVE-2026-160600) | Medium | 5.5 | A security flaw has been discovered in OpenBMB ChatDev 0.1.0. Affected by this vulnerability is the function create_loc… |
| 2026-12-28 06:18:23 | [CVE-2026-160601](https://nvd.nist.gov/vuln/detail/CVE-2026-160601) | Medium | 5.5 | A weakness has been identified in embedchain 0.1.128. Affected by this issue is the function Add of the file embedchain… |
| 2026-12-28 06:18:23 | [CVE-2026-17564](https://nvd.nist.gov/vuln/detail/CVE-2026-17564) |  |  | The User Frontend WordPress plugin before 4.3.15 does not properly validate its nonce when processing frontend registra… |
| 2026-12-28 06:18:23 | [CVE-2026-19647](https://nvd.nist.gov/vuln/detail/CVE-2026-19647) |  |  | The analyticswp WordPress plugin before 2.3.0 does not restrict access to an AJAX action that returns stored analytics… |
| 2026-12-28 06:18:23 | [CVE-2026-19648](https://nvd.nist.gov/vuln/detail/CVE-2026-19648) |  |  | The analyticswp WordPress plugin before 2.3.0 does not restrict access to AJAX actions that generate site analytics rep… |
| 2026-12-28 06:18:23 | [CVE-2026-74924](https://nvd.nist.gov/vuln/detail/CVE-2026-74924) |  |  | The MultiVendorX WordPress plugin before 5.0.18 does not correctly authorise requests to its host MultiVendorX WordPres… |
| 2026-12-28 06:18:23 | [CVE-2026-79628](https://nvd.nist.gov/vuln/detail/CVE-2026-79628) |  |  | The WPFunnels WordPress plugin before 3.13.0, wpfunnels-pro WordPress plugin before 2.10.0 do not correctly verify that… |
| 2026-12-28 06:18:24 | [CVE-2026-79629](https://nvd.nist.gov/vuln/detail/CVE-2026-79629) |  |  | The WPFunnels WordPress plugin before 3.13.0, wpfunnels-pro WordPress plugin before 2.10.0 do not validate that the pro… |
| 2026-12-28 06:18:24 | [CVE-2026-79711](https://nvd.nist.gov/vuln/detail/CVE-2026-79711) |  |  | The Breeze Cache WordPress plugin before 2.5.14 does not validate a third-party service identifier it extracts from the… |
| 2026-12-28 06:18:24 | [CVE-2026-81023](https://nvd.nist.gov/vuln/detail/CVE-2026-81023) |  |  | The SupportCandy WordPress plugin before 3.5.4 does not properly validate attachment ownership when a ticket is created… |
| 2026-12-28 06:18:24 | [CVE-2026-84255](https://nvd.nist.gov/vuln/detail/CVE-2026-84255) |  |  | The PrivateContent Free WordPress plugin before 1.6.0, Private Content WordPress plugin before 9.11.0 do not correctly… |
| 2026-12-28 06:18:24 | [CVE-2026-88786](https://nvd.nist.gov/vuln/detail/CVE-2026-88786) |  |  | The Simple Membership WordPress plugin before 4.8.3 does not verify that the code submitted to complete a paid registra… |
| 2026-12-28 06:18:24 | [CVE-2026-88906](https://nvd.nist.gov/vuln/detail/CVE-2026-88906) |  |  | The File Manager for Google Drive WordPress plugin before 1.6.8 does not have proper authorisation on one of its file-r… |
| 2026-12-28 06:18:24 | [CVE-2026-94237](https://nvd.nist.gov/vuln/detail/CVE-2026-94237) |  |  | The Square Gateway for GiveWP by WPExperts WordPress plugin before 1.3.3 does not perform any authorisation, nonce or c… |
| 2026-12-28 06:18:24 | [CVE-2026-96528](https://nvd.nist.gov/vuln/detail/CVE-2026-96528) |  |  | The Optimole WordPress plugin before 4.2.16 does not sanitize SVG files on every upload path while allowing SVG uploads… |
| 2026-12-28 06:18:24 | [CVE-2026-97214](https://nvd.nist.gov/vuln/detail/CVE-2026-97214) |  |  | The MStore API WordPress plugin before 4.22.1 does not restrict access to one of its public review-listing REST routes,… |
| 2026-12-28 06:18:25 | [CVE-2026-97215](https://nvd.nist.gov/vuln/detail/CVE-2026-97215) |  |  | The MStore API WordPress plugin before 4.22.1 does not perform any authorisation check before applying a caller-supplie… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
