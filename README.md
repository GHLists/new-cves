# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 02:20 UTC

New CVEs published between 2026-12-31 01:19 UTC and 2026-12-31 02:20 UTC.

[Full CSV](data/new-cves-2026-12-31T02-20-12-191036Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-31 02:19:27 | [CVE-2026-162554](https://nvd.nist.gov/vuln/detail/CVE-2026-162554) | High | 7.7 | A vulnerability has been found in Tenda AC6 15.03.05.16. This vulnerability affects the function formGetDhcpServer of t… |
| 2026-12-31 02:19:27 | [CVE-2026-162555](https://nvd.nist.gov/vuln/detail/CVE-2026-162555) | High | 7.7 | A vulnerability was found in Tenda AC6 15.03.05.16. This issue affects the function formGetSysToolDDNS of the component… |
| 2026-12-31 02:19:27 | [CVE-2026-162556](https://nvd.nist.gov/vuln/detail/CVE-2026-162556) | High | 7.7 | A vulnerability was determined in Tenda AC6 15.03.05.16. Impacted is the function formGetPortStatus of the component ht… |
| 2026-12-31 02:19:27 | [CVE-2026-162553](https://nvd.nist.gov/vuln/detail/CVE-2026-162553) | Medium | 5.5 | A flaw has been found in Open5GS 2.8.0. This affects the function select_ng_binding_action of the file src/amf/amf-sm.c… |
| 2026-12-31 02:19:28 | [CVE-2026-162870](https://nvd.nist.gov/vuln/detail/CVE-2026-162870) | High | 8.7 | Uncontrolled recursion in HoosatdMessage_GetCurrentNetworkResponse.toAppMessage in the protowire package of HoosatNetwo… |
| 2026-12-31 02:19:28 | [CVE-2026-162871](https://nvd.nist.gov/vuln/detail/CVE-2026-162871) | High | 8.8 | HoosatNetwork HTND 1.0.0 before 2.18.2 binds its unauthenticated gRPC RPC server to all network interfaces when --rpcli… |
| 2026-12-31 02:19:28 | [CVE-2026-162872](https://nvd.nist.gov/vuln/detail/CVE-2026-162872) | High | 7.1 | DRYTRIX TimeTracker 5.16.0 before 5.26.0 contains an incorrect authorization vulnerability in EmailSyncService.match_cr… |
| 2026-12-31 02:19:28 | [CVE-2026-162873](https://nvd.nist.gov/vuln/detail/CVE-2026-162873) | High | 7.1 | DRYTRIX TimeTracker 4.0.0 before 5.25.1 contains a missing authorization vulnerability in /api/v1/inventory endpoints t… |
| 2026-12-31 02:19:29 | [CVE-2026-162874](https://nvd.nist.gov/vuln/detail/CVE-2026-162874) | Medium | 6.0 | DRYTRIX TimeTracker 5.8.3 before 5.26.0 contains a missing authorization vulnerability in connect_integration() and oau… |
| 2026-12-31 02:19:29 | [CVE-2026-162875](https://nvd.nist.gov/vuln/detail/CVE-2026-162875) | High | 8.7 | OpenSign 2.3.2 through 3.3.3 contains a missing authentication vulnerability in the signPdf Parse cloud function that a… |
| 2026-12-31 02:19:29 | [CVE-2026-162876](https://nvd.nist.gov/vuln/detail/CVE-2026-162876) | High | 8.7 | CleanWallet in HoosatNetwork htn-stratum-bridge 1.0.0 before 1.8.1 truncates an over-long miner address at a fixed byte… |
| 2026-12-31 02:19:29 | [CVE-2026-162877](https://nvd.nist.gov/vuln/detail/CVE-2026-162877) | High | 8.3 | yudao-mall-uniapp (yudaocode) before 2026.11 contains a DOM-based cross-site scripting (XSS) vulnerability in sheep/ui/… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
