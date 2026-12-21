# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-21 23:18 UTC

New CVEs published between 2026-12-21 22:18 UTC and 2026-12-21 23:18 UTC.

[Full CSV](data/new-cves-2026-12-21T23-18-55-204209Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-21 22:19:13 | [CVE-2026-102602](https://nvd.nist.gov/vuln/detail/CVE-2026-102602) | Medium | 5.9 | aiosonic is a Python asyncio http and websockets client. In versions 1.0.2 and earlier, aiosonic automatically decompre… |
| 2026-12-21 22:19:13 | [CVE-2026-105419](https://nvd.nist.gov/vuln/detail/CVE-2026-105419) | Medium | 4.8 | The Zephyr DNS resolver checked that an answer's RR type matched the outstanding query type only when the answer was it… |
| 2026-12-21 22:19:14 | [CVE-2026-114589](https://nvd.nist.gov/vuln/detail/CVE-2026-114589) | High | 7.3 | The NXP ADC12 driver (drivers/adc/adc_mcux_adc12.c) did not check that the caller-supplied struct adc_sequence buffer w… |
| 2026-12-21 22:19:14 | [CVE-2026-114590](https://nvd.nist.gov/vuln/detail/CVE-2026-114590) | Medium | 5.3 | The Ethernet bridge transmit handler bridge_iface_send_process() in subsys/net/l2/ethernet/bridge/bridge.c (named bridg… |
| 2026-12-21 22:19:14 | [CVE-2026-114591](https://nvd.nist.gov/vuln/detail/CVE-2026-114591) | High | 7.8 | The full-stack check in z_impl_k_stack_push() (kernel/stack.c) was written with the CHECKIF() macro. When CONFIG_NO_RUN… |
| 2026-12-21 22:19:14 | [CVE-2026-114592](https://nvd.nist.gov/vuln/detail/CVE-2026-114592) | High | 8.1 | The ISO-TP receive path in subsys/canbus/isotp/isotp.c reassembles consecutive frames (CF) into a chain of fixed-size n… |
| 2026-12-21 22:19:15 | [CVE-2026-114593](https://nvd.nist.gov/vuln/detail/CVE-2026-114593) | High | 7.1 | The ISO-TP receive path in subsys/canbus/isotp/isotp.c does not check that a Consecutive Frame (CF) actually contains i… |
| 2026-12-21 22:19:15 | [CVE-2026-115852](https://nvd.nist.gov/vuln/detail/CVE-2026-115852) | Medium | 6.4 | The MAX32 USB device controller driver (drivers/usb/udc/udc_max32.c) obtains the next transfer buffer with udc_buf_peek… |
| 2026-12-21 22:19:15 | [CVE-2026-115853](https://nvd.nist.gov/vuln/detail/CVE-2026-115853) | High | 7.6 | net_if_add_tx_timestamp() in subsys/net/ip/net_if.c published the packet on tx_ts_queue before taking the reference tha… |
| 2026-12-21 22:19:15 | [CVE-2026-115854](https://nvd.nist.gov/vuln/detail/CVE-2026-115854) | Medium | 6.5 | The Bluetooth host drives all outbound ACL traffic from a single TX processor (bt_conn_tx_processor() in subsys/bluetoo… |
| 2026-12-21 22:19:15 | [CVE-2026-115855](https://nvd.nist.gov/vuln/detail/CVE-2026-115855) | Medium | 5.3 | The Nordic Bluetooth LE controller serialises use of the single NRF_ECB AES peripheral in do_ecb() (subsys/bluetooth/co… |
| 2026-12-21 22:19:16 | [CVE-2026-115856](https://nvd.nist.gov/vuln/detail/CVE-2026-115856) | Low | 2.4 | The I2C target register-set library reports the wrong number of readable bytes when a transfer is served in buffer mode… |
| 2026-12-21 22:19:17 | [CVE-2026-115858](https://nvd.nist.gov/vuln/detail/CVE-2026-115858) | Medium | 6.8 | bt_gatt_notify_multiple() in subsys/bluetooth/host/gatt.c miscounts the size of the ATT_MULTIPLE_HANDLE_VALUE_NTF PDU i… |
| 2026-12-21 22:19:18 | [CVE-2026-115859](https://nvd.nist.gov/vuln/detail/CVE-2026-115859) | Medium | 5.3 | gatt_notify_mult_send() in subsys/bluetooth/host/gatt.c released the batched notification buffer itself when bt_att_sen… |
| 2026-12-21 22:19:18 | [CVE-2026-115860](https://nvd.nist.gov/vuln/detail/CVE-2026-115860) | Medium | 4.3 | The extended advertising receive path of the Zephyr software Link Layer walked the fields announced by an extended head… |
| 2026-12-21 22:19:18 | [CVE-2026-115861](https://nvd.nist.gov/vuln/detail/CVE-2026-115861) | Low | 3.8 | The CONFIG_USERSPACE verifier for the net_addr_ntop() syscall, z_vrfy_net_addr_ntop() in subsys/net/ip/utils.c, formatt… |
| 2026-12-21 22:19:18 | [CVE-2026-115862](https://nvd.nist.gov/vuln/detail/CVE-2026-115862) | Low | 3.1 | When CONFIG_BT_EATT is enabled, the Bluetooth host picks the queued ATT request a bearer should carry in get_first_req_… |
| 2026-12-21 22:19:19 | [CVE-2026-118032](https://nvd.nist.gov/vuln/detail/CVE-2026-118032) | Medium | 5.3 | The GATT multiple-notification batching path in subsys/bluetooth/host/gatt.c keeps one pending ATT PDU per connection i… |
| 2026-12-21 22:19:21 | [CVE-2026-130030](https://nvd.nist.gov/vuln/detail/CVE-2026-130030) | High | 8.7 | An out-of-bounds read exists in the SMS PDU parser of affected routers. Insufficient validation of the User Data Header… |
| 2026-12-21 22:19:21 | [CVE-2026-130032](https://nvd.nist.gov/vuln/detail/CVE-2026-130032) | High | 7.2 | Out-of-bounds read and write vulnerabilities exist in the SMS PDU parser of affected routers. Insufficient validation o… |
| 2026-12-21 22:19:23 | [CVE-2026-145449](https://nvd.nist.gov/vuln/detail/CVE-2026-145449) |  |  | An out-of-bounds read was addressed with improved bounds checking. This issue is fixed in macOS Sequoia 15.8.4. Process… |
| 2026-12-21 22:19:25 | [CVE-2026-152582](https://nvd.nist.gov/vuln/detail/CVE-2026-152582) | Medium | 4.3 | Missing Authorization vulnerability in Bold Grid Client Invoicing by Sprout Invoices sprout-invoices allows Exploiting… |
| 2026-12-21 22:19:25 | [CVE-2026-152583](https://nvd.nist.gov/vuln/detail/CVE-2026-152583) | Medium | 4.3 | Missing Authorization vulnerability in Bold Grid Client Invoicing by Sprout Invoices sprout-invoices allows Exploiting… |
| 2026-12-21 22:19:25 | [CVE-2026-152584](https://nvd.nist.gov/vuln/detail/CVE-2026-152584) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Bold Grid weForms… |
| 2026-12-21 22:19:25 | [CVE-2026-152586](https://nvd.nist.gov/vuln/detail/CVE-2026-152586) | High | 8.5 | Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Bold Grid Client… |
| 2026-12-21 22:19:26 | [CVE-2026-152738](https://nvd.nist.gov/vuln/detail/CVE-2026-152738) | Critical | 9.8 | Argument injection in Sitejet Builder for cPanel before 4.15.6 allows remote attackers to execute arbitrary commands as… |
| 2026-12-21 22:19:27 | [CVE-2026-155215](https://nvd.nist.gov/vuln/detail/CVE-2026-155215) | Medium | 5.3 | An out-of-bounds read vulnerability exists in the multicast handling service (igmpd) of TL-MR100 v3. An unauthenticated… |
| 2026-12-21 22:19:28 | [CVE-2026-155403](https://nvd.nist.gov/vuln/detail/CVE-2026-155403) | High | 8.7 | An unauthenticated configuration restore vulnerability exists in the web management interface of TP-Link M8200 v1. The… |
| 2026-12-21 22:19:30 | [CVE-2026-155817](https://nvd.nist.gov/vuln/detail/CVE-2026-155817) | Medium | 6.9 | Komodo Core prior to 2.4.0 contains an insecure default initialization vulnerability in its webhook listener authentica… |
| 2026-12-21 22:19:30 | [CVE-2026-156520](https://nvd.nist.gov/vuln/detail/CVE-2026-156520) | Medium | 5.5 | A security vulnerability has been detected in NASA Core Flight System 7.0.0/7.0.1/7.0.2-rc1. This vulnerability affects… |
| 2026-12-21 22:19:31 | [CVE-2026-156521](https://nvd.nist.gov/vuln/detail/CVE-2026-156521) | Medium | 5.5 | A vulnerability was detected in NASA Core Flight System up to 7.0.2-rc1. This issue affects the function CFE_TIME_TaskP… |
| 2026-12-21 22:19:31 | [CVE-2026-73672](https://nvd.nist.gov/vuln/detail/CVE-2026-73672) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-21 22:19:32 | [CVE-2026-87010](https://nvd.nist.gov/vuln/detail/CVE-2026-87010) | Medium | 6.7 | rarfile is a Python module designed for RAR archive reading. In versions before 4.3, when rarfile parses an untrusted R… |
| 2026-12-21 22:19:32 | [CVE-2026-94558](https://nvd.nist.gov/vuln/detail/CVE-2026-94558) | Medium | 5.5 | nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network device… |
| 2026-12-21 22:19:32 | [CVE-2026-94559](https://nvd.nist.gov/vuln/detail/CVE-2026-94559) | Medium | 5.5 | nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network device… |
| 2026-12-21 22:19:32 | [CVE-2026-97703](https://nvd.nist.gov/vuln/detail/CVE-2026-97703) | Medium | 5.4 | Alchemy is an open source content management system engine written in Ruby on Rails. In affected versions across releas… |
| 2026-12-21 22:19:33 | [CVE-2026-97709](https://nvd.nist.gov/vuln/detail/CVE-2026-97709) | Medium | 6.8 | aiosonic is a Python asyncio http and websockets client. In versions 1.0.2 and earlier, when aiosonic follows redirects… |
| 2026-12-21 22:19:33 | [CVE-2026-97710](https://nvd.nist.gov/vuln/detail/CVE-2026-97710) | Medium | 5.4 | aiosonic is a Python asyncio http and websockets client. In versions 1.0.2 and earlier, aiosonic serializes caller-supp… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
