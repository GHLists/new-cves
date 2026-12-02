# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 19:19 UTC

New CVEs published between 2026-12-02 18:19 UTC and 2026-12-02 19:19 UTC.

[Full CSV](data/new-cves-2026-12-02T19-19-03-016996Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 19:17:51 | [CVE-2026-107163](https://nvd.nist.gov/vuln/detail/CVE-2026-107163) | High | 7.6 | Apache NiFi 2.0.0 through 2.12.0 replicate authenticated user requests between cluster nodes and identify the user thro… |
| 2026-12-02 19:17:51 | [CVE-2026-107164](https://nvd.nist.gov/vuln/detail/CVE-2026-107164) | Low | 2.1 | Apache NiFi 1.18.0 through 2.12.0 allow a Process Group flow replacement to attach a Parameter Provider to an existing… |
| 2026-12-02 19:17:51 | [CVE-2026-107165](https://nvd.nist.gov/vuln/detail/CVE-2026-107165) | Medium | 5.1 | Apache NiFi 1.18.0 through 2.12.0 can create a Parameter Context while applying parameters from a Parameter Provider. O… |
| 2026-12-02 19:17:52 | [CVE-2026-111725](https://nvd.nist.gov/vuln/detail/CVE-2026-111725) | Medium | 5.3 | Apache NiFi 1.10.0 through 2.12.0 include an advanced user interface for the JoltTransformJSON Processor that evaluates… |
| 2026-12-02 19:18:01 | [CVE-2026-141545](https://nvd.nist.gov/vuln/detail/CVE-2026-141545) | High | 8.7 | Capminal Contracts are the open-source smart contracts powering the Capminal protocol. Prior to commit 3e26129, capmina… |
| 2026-12-02 19:18:01 | [CVE-2026-141546](https://nvd.nist.gov/vuln/detail/CVE-2026-141546) | Medium | 5.0 | KiCad MCP Pro is an MCP server connecting AI agents to KiCad schematic and PCB workflows. Prior to 4.20.1, variant_expo… |
| 2026-12-02 19:18:01 | [CVE-2026-141547](https://nvd.nist.gov/vuln/detail/CVE-2026-141547) | High | 7.0 | PDM is a Python package and dependency manager. From 2.27.0 until 2.29.8, a repository-controlled pdm.toml can override… |
| 2026-12-02 19:18:01 | [CVE-2026-142024](https://nvd.nist.gov/vuln/detail/CVE-2026-142024) | Low | 2.1 | A vulnerability was detected in n8n-io n8n up to 2.50.5. This issue affects the function handleAction of the file packa… |
| 2026-12-02 19:18:01 | [CVE-2026-142025](https://nvd.nist.gov/vuln/detail/CVE-2026-142025) | Low | 2.1 | A flaw has been found in n8n-io n8n up to 2.50.5. Impacted is the function publish of the file packages/cli/src/workflo… |
| 2026-12-02 19:18:02 | [CVE-2026-142029](https://nvd.nist.gov/vuln/detail/CVE-2026-142029) | Medium | 5.5 | A vulnerability was found in TCL UnionTV R609. Impacted is an unknown function of the file /vendor/etc/tbrowser2/config… |
| 2026-12-02 19:18:02 | [CVE-2026-142032](https://nvd.nist.gov/vuln/detail/CVE-2026-142032) | Medium | 6.9 | A weakness has been identified in Frangoteam FUXA up to 1.3.5. This impacts the function getSanitizedSettings of the fi… |
| 2026-12-02 19:18:02 | [CVE-2026-142439](https://nvd.nist.gov/vuln/detail/CVE-2026-142439) | Medium | 5.3 | A flaw was found in Netty's io_uring (a Linux asynchronous input/output framework) transport component. A remote attack… |
| 2026-12-02 19:18:02 | [CVE-2026-142440](https://nvd.nist.gov/vuln/detail/CVE-2026-142440) | High | 7.5 | A flaw was found in netty-codec-dns. A remote attacker could exploit this vulnerability by sending specially crafted Do… |
| 2026-12-02 19:18:02 | [CVE-2026-142442](https://nvd.nist.gov/vuln/detail/CVE-2026-142442) | Medium | 5.3 | A flaw was found in netty-codec-socks. A remote attacker can exploit this issue by sending a Socket Secure 5 (SOCKS5) h… |
| 2026-12-02 19:18:03 | [CVE-2026-142443](https://nvd.nist.gov/vuln/detail/CVE-2026-142443) | High | 7.5 | A flaw was found in netty-codec-http. A remote, unauthenticated attacker could cause a Denial of Service (DoS) by exhau… |
| 2026-12-02 19:18:03 | [CVE-2026-142444](https://nvd.nist.gov/vuln/detail/CVE-2026-142444) | High | 7.5 | A flaw was found in Netty's delimiter-based frame decoder. An unauthenticated remote attacker could exploit this vulner… |
| 2026-12-02 19:18:03 | [CVE-2026-142445](https://nvd.nist.gov/vuln/detail/CVE-2026-142445) | High | 7.5 | A flaw was found in the XmlFrameDecoder component of netty-codec-xml. An unauthenticated remote attacker can exploit th… |
| 2026-12-02 19:18:03 | [CVE-2026-142450](https://nvd.nist.gov/vuln/detail/CVE-2026-142450) | High | 7.5 | A flaw was found in Netty's HTTP/2 codec (netty-codec-http2). An unauthenticated remote attacker could exploit this vul… |
| 2026-12-02 19:18:04 | [CVE-2026-142452](https://nvd.nist.gov/vuln/detail/CVE-2026-142452) | Medium | 5.3 | A flaw was found in netty-codec-http. A remote attacker can exploit this issue by providing file upload metadata contai… |
| 2026-12-02 19:18:04 | [CVE-2026-142453](https://nvd.nist.gov/vuln/detail/CVE-2026-142453) | Medium | 5.3 | A flaw was found in the Netty HTTP/3 codec component. When a header decoding operation waits for missing table entries… |
| 2026-12-02 19:18:04 | [CVE-2026-142454](https://nvd.nist.gov/vuln/detail/CVE-2026-142454) | Medium | 5.3 | A flaw was found in netty-codec-http. A remote attacker can exploit this issue by sending HTTP (Hypertext Transfer Prot… |
| 2026-12-02 19:18:04 | [CVE-2026-142455](https://nvd.nist.gov/vuln/detail/CVE-2026-142455) | Medium | 5.3 | A flaw was found in netty-codec-http. A remote attacker can exploit this vulnerability by sending a Brotli-compressed H… |
| 2026-12-02 19:18:04 | [CVE-2026-142451](https://nvd.nist.gov/vuln/detail/CVE-2026-142451) | Medium | 5.3 | A flaw was found in netty-codec-http. When handling HTTP requests with a null origin value, the component fails to incl… |
| 2026-12-02 19:18:05 | [CVE-2026-142456](https://nvd.nist.gov/vuln/detail/CVE-2026-142456) | High | 8.2 | A flaw was found in netty-codec-haproxy. When processing PROXY v2 header messages containing nested Secure Sockets Laye… |
| 2026-12-02 19:18:05 | [CVE-2026-142457](https://nvd.nist.gov/vuln/detail/CVE-2026-142457) | Medium | 5.3 | Netty's WebSocketServerExtensionHandler keeps a per-connection queue of negotiated WebSocket extensions (validExtension… |
| 2026-12-02 19:18:05 | [CVE-2026-142525](https://nvd.nist.gov/vuln/detail/CVE-2026-142525) | Medium | 6.3 | Improper Output Neutralization for Logs (CWE-117) in add-and-commit from 2.3.0 before 11.1.0 allows a party who control… |
| 2026-12-02 19:18:05 | [CVE-2026-18543](https://nvd.nist.gov/vuln/detail/CVE-2026-18543) | Critical | 9.3 | GoAnywhere MFT contains a stored cross-site scripting (XSS) vulnerability in the Recent Web User Logins dashboard gadge… |
| 2026-12-02 19:18:06 | [CVE-2026-19564](https://nvd.nist.gov/vuln/detail/CVE-2026-19564) | Medium | 5.4 | An authenticated user can bypass Share permission restrictions and re-share accepted Shared Files items through manipul… |
| 2026-12-02 19:18:06 | [CVE-2026-5431](https://nvd.nist.gov/vuln/detail/CVE-2026-5431) | High | 8.1 | The Honeywell Experion PKS contains an improper path sanitation. An attacker could potentially exploit this vulnerabili… |
| 2026-12-02 19:18:06 | [CVE-2026-5432](https://nvd.nist.gov/vuln/detail/CVE-2026-5432) | High | 8.1 | The Honeywell Experion PKS contains an out-of-bounds read. An attacker could potentially exploit this vulnerability by… |
| 2026-12-02 19:18:08 | [CVE-2026-97733](https://nvd.nist.gov/vuln/detail/CVE-2026-97733) | Medium | 6.1 | Apache NiFi 1.0.0 through 2.12.0 provide a Controller Service references REST API method that authorizes component stat… |
| 2026-12-02 19:18:08 | [CVE-2026-97734](https://nvd.nist.gov/vuln/detail/CVE-2026-97734) | Low | 2.3 | Apache NiFi 1.10.0 through 2.12.0 provide Parameter Context update and validation REST API methods that accept a Parame… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
