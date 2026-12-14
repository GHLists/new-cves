# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 23:20 UTC

New CVEs published between 2026-12-14 22:19 UTC and 2026-12-14 23:20 UTC.

[Full CSV](data/new-cves-2026-12-14T23-20-24-413561Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 23:17:46 | [CVE-2026-111177](https://nvd.nist.gov/vuln/detail/CVE-2026-111177) | Medium | 4.8 | The udc_rpi_pico and udc_renesas_ra USB device controller drivers handle a failed transfer start incorrectly. rpi_pico_… |
| 2026-12-14 23:17:47 | [CVE-2026-112926](https://nvd.nist.gov/vuln/detail/CVE-2026-112926) | Medium | 6.8 | hci_cmd_done() in subsys/bluetooth/host/hci_core.c copies the return parameters of an HCI Command Complete event into t… |
| 2026-12-14 23:17:47 | [CVE-2026-112927](https://nvd.nist.gov/vuln/detail/CVE-2026-112927) | High | 7.7 | The NET_CMSG_NXTHDR() macro in include/zephyr/net/net_ip.h advances to the next ancillary-data header by the cmsg_len v… |
| 2026-12-14 23:17:47 | [CVE-2026-112928](https://nvd.nist.gov/vuln/detail/CVE-2026-112928) | High | 7.5 | ptp_msg_alloc() in subsys/net/lib/ptp/msg.c allocates every PTP message from a fixed k_mem_slab (CONFIG_PTP_MSG_POLL_SI… |
| 2026-12-14 23:17:47 | [CVE-2026-112929](https://nvd.nist.gov/vuln/detail/CVE-2026-112929) | High | 7.5 | The PTP stack in subsys/net/lib/ptp allocates one TLV container from the fixed-size tlv_slab (default 2 * CONFIG_PTP_MS… |
| 2026-12-14 23:17:47 | [CVE-2026-112930](https://nvd.nist.gov/vuln/detail/CVE-2026-112930) | High | 7.5 | websocket_recv_msg() in subsys/net/lib/websocket/websocket.c called websocket_internal_disconnect() whenever the parsed… |
| 2026-12-14 23:17:48 | [CVE-2026-112931](https://nvd.nist.gov/vuln/detail/CVE-2026-112931) | High | 7.4 | In the Zephyr IPv6 stack, net_ipv6_input() passes every unicast packet not addressed to the receiving interface to ipv6… |
| 2026-12-14 23:18:03 | [CVE-2026-151342](https://nvd.nist.gov/vuln/detail/CVE-2026-151342) | High | 8.6 | A vulnerability was detected in D-Link DIR-600L 2.17b02. This affects an unknown function of the file /etc/services/INE… |
| 2026-12-14 23:18:03 | [CVE-2026-151344](https://nvd.nist.gov/vuln/detail/CVE-2026-151344) | Low | 2.1 | A flaw has been found in Webkul UnoPim up to 2.0.4. This impacts the function store of the file packages/Webkul/Admin/s… |
| 2026-12-14 23:18:03 | [CVE-2026-151345](https://nvd.nist.gov/vuln/detail/CVE-2026-151345) | Low | 2.0 | A vulnerability has been found in Webkul UnoPim up to 2.0.3. Affected is the function update of the file packages/Webku… |
| 2026-12-14 23:18:03 | [CVE-2026-151346](https://nvd.nist.gov/vuln/detail/CVE-2026-151346) | Medium | 5.5 | A vulnerability was found in Webkul UnoPim up to 2.0.3. Affected by this vulnerability is the function store of the fil… |
| 2026-12-14 23:18:04 | [CVE-2026-151760](https://nvd.nist.gov/vuln/detail/CVE-2026-151760) | High | 8.7 | Kemal is a web framework for Crystal. From version 1.7.0 until 1.13.0, `parse_ranges()` does not bound the number or ag… |
| 2026-12-14 23:18:04 | [CVE-2026-151761](https://nvd.nist.gov/vuln/detail/CVE-2026-151761) | Medium | 5.3 | Kemal is a web framework for Crystal. From version 0.24.0 until 1.13.0, Kemal passes exception text to its development-… |
| 2026-12-14 23:18:04 | [CVE-2026-151805](https://nvd.nist.gov/vuln/detail/CVE-2026-151805) | Medium | 6.5 | Hacdias WebDAV is a standalone WebDAV server. From version 5.2.0 until 5.16.0, the server treats replacement of an exis… |
| 2026-12-14 23:18:05 | [CVE-2026-151897](https://nvd.nist.gov/vuln/detail/CVE-2026-151897) | High | 8.5 | AllenInstitute bmtk through 1.2.0 contains an eval injection vulnerability in filter_table() in ecephys_module.py that… |
| 2026-12-14 23:18:05 | [CVE-2026-151902](https://nvd.nist.gov/vuln/detail/CVE-2026-151902) | High | 7.7 | CountBot through 1.1.0 contains an authentication bypass vulnerability in RemoteAuthMiddleware.dispatch() that allows r… |
| 2026-12-14 23:18:05 | [CVE-2026-151905](https://nvd.nist.gov/vuln/detail/CVE-2026-151905) | High | 7.7 | frago before 1.5.151 contains an authentication bypass vulnerability in AccessZoneMiddleware that admits loopback reque… |
| 2026-12-14 23:18:05 | [CVE-2026-151930](https://nvd.nist.gov/vuln/detail/CVE-2026-151930) | High | 8.5 | Phonopy through 4.14.0 contains an insecure deserialization vulnerability in load_yaml() and related YAML readers that… |
| 2026-12-14 23:18:06 | [CVE-2026-151931](https://nvd.nist.gov/vuln/detail/CVE-2026-151931) | High | 8.5 | osxphotos through 0.78.3 contains an argument injection vulnerability in ExifTool.run_commands() that allows attackers… |
| 2026-12-14 23:18:06 | [CVE-2026-151932](https://nvd.nist.gov/vuln/detail/CVE-2026-151932) | High | 8.5 | LF Tools (QGIS plugin) before 2.18.7 contains an eval injection vulnerability in the Import photos with geotag algorith… |
| 2026-12-14 23:18:06 | [CVE-2026-151933](https://nvd.nist.gov/vuln/detail/CVE-2026-151933) | High | 8.5 | pycel through 1.0b30 contains a code injection vulnerability in OperandNode.emit() in excelformula.py that allows attac… |
| 2026-12-14 23:18:06 | [CVE-2026-151964](https://nvd.nist.gov/vuln/detail/CVE-2026-151964) | High | 8.5 | NegMAS before 0.19.0 contains an unsafe deserialization vulnerability in negmas.serialization.deserialize() that allows… |
| 2026-12-14 23:18:06 | [CVE-2026-151965](https://nvd.nist.gov/vuln/detail/CVE-2026-151965) | High | 8.5 | pm4py before 2.7.23.17 contains a code injection vulnerability in evaluate_guard() that allows attackers to execute Pyt… |
| 2026-12-14 23:18:07 | [CVE-2026-151966](https://nvd.nist.gov/vuln/detail/CVE-2026-151966) | Medium | 6.9 | Parsimonious through 0.11.0 contains an uncontrolled recursion vulnerability in Expression.match_core() that allows rem… |
| 2026-12-14 23:18:07 | [CVE-2026-151967](https://nvd.nist.gov/vuln/detail/CVE-2026-151967) | Medium | 4.8 | InvoicePlane through 1.7.2 contains a stored cross-site scripting vulnerability that allows administrators to inject Ja… |
| 2026-12-14 23:18:07 | [CVE-2026-151968](https://nvd.nist.gov/vuln/detail/CVE-2026-151968) | High | 8.7 | ION-DTN through 4.2.1-a.2 contains a reachable assertion vulnerability in BPv7 bundle acquisition that allows unauthent… |
| 2026-12-14 23:18:07 | [CVE-2026-151969](https://nvd.nist.gov/vuln/detail/CVE-2026-151969) | High | 8.7 | ION-DTN through 4.2.1-a.2 contains an improper validation of specified quantity vulnerability in the BPv7 IMC destinati… |
| 2026-12-14 23:18:07 | [CVE-2026-151970](https://nvd.nist.gov/vuln/detail/CVE-2026-151970) | High | 8.7 | ION-DTN through 4.2.1-a.2 contains an integer overflow vulnerability in handleFileDataPdu() in cfdp/library/libcfdpP.c… |
| 2026-12-14 23:18:08 | [CVE-2026-151971](https://nvd.nist.gov/vuln/detail/CVE-2026-151971) | High | 8.7 | ION-DTN through 4.2.1-a.2 contains an integer overflow vulnerability in insertDataSegment() that allows unauthenticated… |
| 2026-12-14 23:18:08 | [CVE-2026-151972](https://nvd.nist.gov/vuln/detail/CVE-2026-151972) | High | 8.7 | ION-DTN through 4.2.1-a.2 contains a memory leak in ltpei_parse_extension() that allows unauthenticated remote attacker… |
| 2026-12-14 23:18:08 | [CVE-2026-151973](https://nvd.nist.gov/vuln/detail/CVE-2026-151973) | Critical | 9.3 | Net-SNMP snmpd 5.10.pre2 before 5.10.rc2 contains a missing authorization vulnerability where Linux builds lacking netl… |
| 2026-12-14 23:18:08 | [CVE-2026-151974](https://nvd.nist.gov/vuln/detail/CVE-2026-151974) | High | 8.7 | Net-SNMP snmpd 5.10.pre1 before 5.10.rc2 contains an improper privilege management vulnerability that allows SNMP write… |
| 2026-12-14 23:18:08 | [CVE-2026-151975](https://nvd.nist.gov/vuln/detail/CVE-2026-151975) | Medium | 6.9 | GPAC MP4Box through 26.07.0 contains a use-after-free vulnerability in gf_filter_packet_destroy() that allows attackers… |
| 2026-12-14 23:18:09 | [CVE-2026-151976](https://nvd.nist.gov/vuln/detail/CVE-2026-151976) | Medium | 6.8 | GPAC MP4Box through 26.07.0 contains a NULL pointer dereference vulnerability in gf_filter_pid_send_event_downstream()… |
| 2026-12-14 23:18:09 | [CVE-2026-151977](https://nvd.nist.gov/vuln/detail/CVE-2026-151977) | Medium | 5.3 | Readeck through 0.23.6 contains a server-side request forgery vulnerability in the Wallabag importer that allows authen… |
| 2026-12-14 23:18:09 | [CVE-2026-69699](https://nvd.nist.gov/vuln/detail/CVE-2026-69699) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-14 23:18:09 | [CVE-2026-69700](https://nvd.nist.gov/vuln/detail/CVE-2026-69700) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-14 23:18:10 | [CVE-2026-92242](https://nvd.nist.gov/vuln/detail/CVE-2026-92242) | Medium | 6.5 | The GOEP (OBEX) L2CAP transport in subsys/bluetooth/host/classic/goep.c supplies l2cap_alloc_buf() as the .alloc_buf re… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
