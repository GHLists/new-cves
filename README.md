# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 21:20 UTC

New CVEs published between 2026-11-29 20:20 UTC and 2026-11-29 21:20 UTC.

[Full CSV](data/new-cves-2026-11-29T21-20-17-0463Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 21:17:00 | [CVE-2026-102961](https://nvd.nist.gov/vuln/detail/CVE-2026-102961) | Medium | 5.9 | Zephyr's IPv6, IPv4 and IEEE 802.15.4 (6LoWPAN) fragment reassembly implementations each keep a global reassembly cache… |
| 2026-11-29 21:17:01 | [CVE-2026-104376](https://nvd.nist.gov/vuln/detail/CVE-2026-104376) | High | 7.7 | The kernel object core framework (kernel/obj_core.c) linked every participating kernel object (semaphores, mutexes, mes… |
| 2026-11-29 21:17:01 | [CVE-2026-104377](https://nvd.nist.gov/vuln/detail/CVE-2026-104377) | Low | 3.7 | The Zephyr TFTP client library (subsys/net/lib/tftp/tftp_client.c) reports server ERROR packets to the application thro… |
| 2026-11-29 21:17:01 | [CVE-2026-104378](https://nvd.nist.gov/vuln/detail/CVE-2026-104378) | High | 8.8 | The Synopsys DesignWare I3C controller driver (drivers/i3c/i3c_dw.c) builds one command descriptor per target when issu… |
| 2026-11-29 21:17:01 | [CVE-2026-104379](https://nvd.nist.gov/vuln/detail/CVE-2026-104379) | Medium | 5.9 | net_if_try_send_data() in subsys/net/ip/net_if.c reads net_pkt_family(pkt) a second time after calling net_ipv6_prepare… |
| 2026-11-29 21:17:01 | [CVE-2026-104929](https://nvd.nist.gov/vuln/detail/CVE-2026-104929) | Medium | 6.5 | The STM32WBA HCI driver (drivers/bluetooth/hci/hci_stm32wba.c) receives every HCI event and ACL/ISO packet from the ST… |
| 2026-11-29 21:17:01 | [CVE-2026-104930](https://nvd.nist.gov/vuln/detail/CVE-2026-104930) | Medium | 5.9 | The STM32 Ethernet driver built with CONFIG_ETH_STM32_HAL_API_V2 can stop receiving permanently after it drops one fram… |
| 2026-11-29 21:17:01 | [CVE-2026-105415](https://nvd.nist.gov/vuln/detail/CVE-2026-105415) | High | 7.0 | The Espressif MCPWM PWM driver (drivers/pwm/pwm_mc_esp32.c) indexed its per-channel configuration array config->channel… |
| 2026-11-29 21:17:02 | [CVE-2026-130477](https://nvd.nist.gov/vuln/detail/CVE-2026-130477) | High | 8.8 | In the kernel's user-mode object management, unref_check() in kernel/userspace/userspace.c frees a dynamically allocate… |
| 2026-11-29 21:17:02 | [CVE-2026-138310](https://nvd.nist.gov/vuln/detail/CVE-2026-138310) | Medium | 5.5 | A security flaw has been discovered in lettoz libnodave up to 0.8.5. This affects the function _daveReadISOPacket of th… |
| 2026-11-29 21:17:02 | [CVE-2026-138311](https://nvd.nist.gov/vuln/detail/CVE-2026-138311) | High | 8.7 | A weakness has been identified in RT-Thread 5.3.0. This impacts the function get_rx_value64_of of the file components/d… |
| 2026-11-29 21:17:02 | [CVE-2026-138312](https://nvd.nist.gov/vuln/detail/CVE-2026-138312) | Low | 1.9 | A security vulnerability has been detected in RT-Thread up to 5.3.0. Affected is the function pipe_fops_ioctl of the fi… |
| 2026-11-29 21:17:02 | [CVE-2026-138313](https://nvd.nist.gov/vuln/detail/CVE-2026-138313) | Low | 1.9 | A vulnerability was detected in RT-Thread up to 5.3.0. Affected by this vulnerability is the function _graphic_read/_gr… |
| 2026-11-29 21:17:02 | [CVE-2026-95821](https://nvd.nist.gov/vuln/detail/CVE-2026-95821) | Medium | 6.5 | The SOCKS5 client in subsys/net/lib/socks/socks.c passes the addresses of two of socks5_tcp_connect()'s own stack varia… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
