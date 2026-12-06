# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-06 16:22 UTC

New CVEs published between 2026-12-06 15:20 UTC and 2026-12-06 16:22 UTC.

[Full CSV](data/new-cves-2026-12-06T16-22-02-993862Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-06 16:17:53 | [CVE-2026-107467](https://nvd.nist.gov/vuln/detail/CVE-2026-107467) | Medium | 6.3 | The Bluetooth Mesh Firmware Distribution Server handles Receivers Get in handle_receivers_get() (subsys/bluetooth/mesh/… |
| 2026-12-06 16:17:53 | [CVE-2026-107468](https://nvd.nist.gov/vuln/detail/CVE-2026-107468) | Medium | 4.8 | The RFC 6528 initial sequence number (ISN) generator in the Zephyr TCP stack (subsys/net/ip/tcp.c, tcpv4_init_isn() / t… |
| 2026-12-06 16:17:53 | [CVE-2026-107469](https://nvd.nist.gov/vuln/detail/CVE-2026-107469) | High | 7.2 | The LwM2M client in subsys/net/lib/lwm2m enforces authorization in handle_request() only against the path in the CoAP r… |
| 2026-12-06 16:17:53 | [CVE-2026-107470](https://nvd.nist.gov/vuln/detail/CVE-2026-107470) | Medium | 6.5 | The WINC1500 Wi-Fi offload driver (drivers/wifi/winc1500/wifi_winc1500.c) keeps per-socket state in w1500_data.socket_d… |
| 2026-12-06 16:17:55 | [CVE-2026-93466](https://nvd.nist.gov/vuln/detail/CVE-2026-93466) | High | 7.8 | The BBRAM system call verifiers z_vrfy_bbram_read() and z_vrfy_bbram_write() in drivers/bbram/bbram_handlers.c validate… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
