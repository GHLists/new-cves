# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-13 06:20 UTC

New CVEs published between 2026-12-13 05:18 UTC and 2026-12-13 06:20 UTC.

[Full CSV](data/new-cves-2026-12-13T06-20-22-612876Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-13 05:19:00 | [CVE-2026-102958](https://nvd.nist.gov/vuln/detail/CVE-2026-102958) | Medium | 5.5 | i3c_do_ccc() is a system call. Its verification handler, z_vrfy_i3c_do_ccc() in drivers/i3c/i3c_handlers.c, range-check… |
| 2026-12-13 05:19:07 | [CVE-2026-108512](https://nvd.nist.gov/vuln/detail/CVE-2026-108512) | Medium | 4.8 | The Quectel BG9x offloaded modem driver strips the +QCCID: prefix from the modem's ICCID response in on_cmd_atcmdinfo_i… |
| 2026-12-13 05:19:07 | [CVE-2026-110731](https://nvd.nist.gov/vuln/detail/CVE-2026-110731) | Medium | 5.5 | The system-call verifiers z_vrfy_i2c_target_driver_register() and z_vrfy_i2c_target_driver_unregister() in drivers/i2c/… |
| 2026-12-13 05:19:08 | [CVE-2026-111176](https://nvd.nist.gov/vuln/detail/CVE-2026-111176) | High | 8.1 | The PTP stack's tlv_mgmt_pre_send() in subsys/net/lib/ptp/tlv.c recovers the TLV container for a CLOCK_DESCRIPTION mana… |
| 2026-12-13 05:19:09 | [CVE-2026-112925](https://nvd.nist.gov/vuln/detail/CVE-2026-112925) | Low | 3.7 | The PTP stack's management TLV parser, tlv_mgmt_post_recv() in subsys/net/lib/ptp/tlv.c, finds the struct ptp_tlv_conta… |
| 2026-12-13 05:19:10 | [CVE-2026-150617](https://nvd.nist.gov/vuln/detail/CVE-2026-150617) | Low | 2.1 | A vulnerability was detected in elunez eladmin up to 2.7. This vulnerability affects the function updateUser of the fil… |
| 2026-12-13 05:19:12 | [CVE-2026-150618](https://nvd.nist.gov/vuln/detail/CVE-2026-150618) | Medium | 5.5 | A flaw has been found in Jinher OA 1.0. This issue affects some unknown processing of the file /C6/jhsoft.web.workflat/… |
| 2026-12-13 06:17:40 | [CVE-2026-150619](https://nvd.nist.gov/vuln/detail/CVE-2026-150619) | Low | 2.1 | A vulnerability has been found in deepseek-ai deepseek-harness up to 0.2.3-alpha.4. Impacted is the function seatbeltPr… |
| 2026-12-13 06:17:41 | [CVE-2026-150620](https://nvd.nist.gov/vuln/detail/CVE-2026-150620) | Medium | 5.5 | A vulnerability was found in mattn http-server up to f843caf214d32c3b1bb243852e85c8c5f32ee274. The affected element is… |
| 2026-12-13 06:17:41 | [CVE-2026-150621](https://nvd.nist.gov/vuln/detail/CVE-2026-150621) | Low | 2.1 | A vulnerability was determined in kaybi-gh K7 up to 1.9.0. The impacted element is an unknown function of the file src/… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
