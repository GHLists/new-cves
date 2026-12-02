# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 18:19 UTC

New CVEs published between 2026-12-02 17:18 UTC and 2026-12-02 18:19 UTC.

[Full CSV](data/new-cves-2026-12-02T18-19-27-894037Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 18:18:50 | [CVE-2026-116607](https://nvd.nist.gov/vuln/detail/CVE-2026-116607) | Medium | 5.3 | Apache NiFi 1.0.0 through 2.12.0 include the JoltTransformJSON Processor, which provides an advanced configuration user… |
| 2026-12-02 18:18:50 | [CVE-2026-116636](https://nvd.nist.gov/vuln/detail/CVE-2026-116636) | Medium | 6.0 | Apache NiFi 1.14.0 through 2.12.0 apply Cross-Site Request Forgery protection to REST API requests only when the reques… |
| 2026-12-02 18:18:57 | [CVE-2026-141271](https://nvd.nist.gov/vuln/detail/CVE-2026-141271) |  |  | When updating a configuration that has no backing file yet, the Karaf config service used the felix.fileinstall.filenam… |
| 2026-12-02 18:18:57 | [CVE-2026-142014](https://nvd.nist.gov/vuln/detail/CVE-2026-142014) | Low | 1.9 | A vulnerability was identified in usememos memos up to 0.31.0. Affected by this vulnerability is the function handleSig… |
| 2026-12-02 18:18:57 | [CVE-2026-142023](https://nvd.nist.gov/vuln/detail/CVE-2026-142023) | Medium | 5.7 | A security vulnerability has been detected in BolinTech Dream FTP Server 1.02. This vulnerability affects unknown code… |
| 2026-12-02 18:18:59 | [CVE-2026-142105](https://nvd.nist.gov/vuln/detail/CVE-2026-142105) | Medium | 5.3 | A flaw was found in python-jwcrypto. A remote attacker can trigger a Denial of Service (DoS) by sending crafted JSON We… |
| 2026-12-02 18:18:59 | [CVE-2026-142107](https://nvd.nist.gov/vuln/detail/CVE-2026-142107) | Medium | 6.5 | A flaw was found in gtk-vnc. A malicious Virtual Network Computing (VNC) server can exploit an integer overflow vulnera… |
| 2026-12-02 18:18:59 | [CVE-2026-142158](https://nvd.nist.gov/vuln/detail/CVE-2026-142158) | Low | 2.3 | Mission MCP (@gomission/mcp) 0.2.0 before 0.2.2 and 0.3.0-beta.1 contains an authorization bypass vulnerability in src/… |
| 2026-12-02 18:18:59 | [CVE-2026-142159](https://nvd.nist.gov/vuln/detail/CVE-2026-142159) | Medium | 5.1 | datagouv-mcp before 1.0.0 contains a server-side request forgery vulnerability in the get_dataservice_openapi_spec tool… |
| 2026-12-02 18:19:00 | [CVE-2026-142382](https://nvd.nist.gov/vuln/detail/CVE-2026-142382) | Low | 2.1 | Cleartext Transmission of Sensitive Information (CWE-319) in whatstk/data.py in whatstk from 0.3.0 before 0.9.0 allows… |
| 2026-12-02 18:19:00 | [CVE-2026-142394](https://nvd.nist.gov/vuln/detail/CVE-2026-142394) | Medium | 6.5 | A flaw was found in observatorium/api. An authenticated remote attacker can exploit this issue by submitting a speciall… |
| 2026-12-02 18:19:00 | [CVE-2026-142487](https://nvd.nist.gov/vuln/detail/CVE-2026-142487) | Critical | 9.3 | Joinly 0.3.2 before 0.5.4 contains an unsafe reflection vulnerability in the MCP server that allows unauthenticated net… |
| 2026-12-02 18:19:00 | [CVE-2026-142488](https://nvd.nist.gov/vuln/detail/CVE-2026-142488) | High | 8.8 | Weborf before 1.8 contains a missing authentication and path traversal vulnerability in the WebDAV copy_move() function… |
| 2026-12-02 18:19:00 | [CVE-2026-142489](https://nvd.nist.gov/vuln/detail/CVE-2026-142489) | Critical | 9.3 | Weborf before 1.8 contains a CRLF injection vulnerability in auth_check_request() in auth.c that allows unauthenticated… |
| 2026-12-02 18:19:00 | [CVE-2026-142490](https://nvd.nist.gov/vuln/detail/CVE-2026-142490) | High | 8.5 | Bagpipes through 1.4.1 contains an eval injection vulnerability in bagpipes/fitting/fit.py and posterior.py that allows… |
| 2026-12-02 18:19:01 | [CVE-2026-142491](https://nvd.nist.gov/vuln/detail/CVE-2026-142491) | High | 8.5 | eole through 0.6.8 contains an eval injection vulnerability in pydantic configuration validators that allows attackers… |
| 2026-12-02 18:19:01 | [CVE-2026-142492](https://nvd.nist.gov/vuln/detail/CVE-2026-142492) | High | 8.5 | FCEUX through 2.8.0 contains a heap buffer overflow vulnerability in ApplyIPS() in src/file.cpp that allows attackers t… |
| 2026-12-02 18:19:01 | [CVE-2026-142493](https://nvd.nist.gov/vuln/detail/CVE-2026-142493) | Medium | 5.3 | libheif 1.21.0 before 1.23.4 contains an out-of-bounds read vulnerability in the WebCodecs HEVC decoder plugin that all… |
| 2026-12-02 18:19:01 | [CVE-2026-142494](https://nvd.nist.gov/vuln/detail/CVE-2026-142494) | High | 7.1 | libheif 1.20.0 before 1.23.4 contains a memory leak vulnerability in Track::get_next_sample_raw_data() that allows atta… |
| 2026-12-02 18:19:01 | [CVE-2026-142495](https://nvd.nist.gov/vuln/detail/CVE-2026-142495) | High | 7.1 | libheif 1.19.0 before 1.23.4 contains an allocation of resources without limits vulnerability in Box_iinf::parse() and… |
| 2026-12-02 18:19:01 | [CVE-2026-142496](https://nvd.nist.gov/vuln/detail/CVE-2026-142496) | High | 7.1 | libheif 1.16.0 before 1.23.4 contains an uncontrolled recursion vulnerability in HeifFile::check_for_ref_cycle_recursio… |
| 2026-12-02 18:19:02 | [CVE-2026-142497](https://nvd.nist.gov/vuln/detail/CVE-2026-142497) | High | 7.1 | libheif 1.22.0 before 1.23.4 contains a deadlock vulnerability in ImageItem::decode_image() that allows attackers to ha… |
| 2026-12-02 18:19:02 | [CVE-2026-142498](https://nvd.nist.gov/vuln/detail/CVE-2026-142498) | Low | 2.3 | libheif 1.22.0 before 1.23.4 contains a heap out-of-bounds read vulnerability in aom_encode_sequence_frame() and x265_e… |
| 2026-12-02 18:19:02 | [CVE-2026-142499](https://nvd.nist.gov/vuln/detail/CVE-2026-142499) | High | 7.1 | libheif 1.20.0 before 1.23.6 contains a null pointer dereference vulnerability in Track_Visual::decode_next_image_sampl… |
| 2026-12-02 18:19:02 | [CVE-2026-142500](https://nvd.nist.gov/vuln/detail/CVE-2026-142500) | High | 7.1 | libheif 1.22.0 before 1.23.6 contains a memory exhaustion vulnerability in the uncompressed (unci) codec that bypasses… |
| 2026-12-02 18:19:02 | [CVE-2026-142501](https://nvd.nist.gov/vuln/detail/CVE-2026-142501) | High | 7.1 | libheif 1.19.0 before 1.23.6 contains a CPU exhaustion vulnerability in the uncompressed (unci) codec that re-decompres… |
| 2026-12-02 18:19:02 | [CVE-2026-142502](https://nvd.nist.gov/vuln/detail/CVE-2026-142502) | High | 7.1 | libheif 1.16.0 before 1.23.6 contains an out-of-bounds read vulnerability in Op_Any_RGB_to_YCbCr_420_Sharp::convert_col… |
| 2026-12-02 18:19:03 | [CVE-2026-142503](https://nvd.nist.gov/vuln/detail/CVE-2026-142503) | Medium | 6.0 | libheif 1.22.0 before 1.23.6 contains a reachable assertion in ImageItem_Grid::decode_and_paste_tile_image() that allow… |
| 2026-12-02 18:19:03 | [CVE-2026-142504](https://nvd.nist.gov/vuln/detail/CVE-2026-142504) | Medium | 6.0 | libheif before 1.23.6 fails to verify that decoded images match the bit depth reported by the image handle, causing out… |
| 2026-12-02 18:19:03 | [CVE-2026-142505](https://nvd.nist.gov/vuln/detail/CVE-2026-142505) | High | 7.1 | CyberPanel before 3.0.9 contains a missing authorization vulnerability in the SaveBackupSchedule and AddWPsiteforRemote… |
| 2026-12-02 18:19:03 | [CVE-2026-142506](https://nvd.nist.gov/vuln/detail/CVE-2026-142506) | High | 7.0 | CyberPanel before 3.0.9 contains a path traversal vulnerability in the cancelRemoteBackup handler in backup/backupManag… |
| 2026-12-02 18:19:03 | [CVE-2026-142507](https://nvd.nist.gov/vuln/detail/CVE-2026-142507) | Medium | 6.3 | CyberPanel 2.4.2 before 3.0.12 contains a missing authentication vulnerability in the AI Scanner live-progress endpoint… |
| 2026-12-02 18:19:04 | [CVE-2026-17579](https://nvd.nist.gov/vuln/detail/CVE-2026-17579) | Medium | 6.9 | An improper access control vulnerability in a named pipe used by the Symantec Management Agent in IT Management Suite c… |
| 2026-12-02 18:19:05 | [CVE-2026-76811](https://nvd.nist.gov/vuln/detail/CVE-2026-76811) | High | 7.5 | CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.110, the sparql_query tool does not… |
| 2026-12-02 18:19:05 | [CVE-2026-76812](https://nvd.nist.gov/vuln/detail/CVE-2026-76812) | Critical | 9.3 | CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.110, on the project's shipped HTTP… |
| 2026-12-02 18:19:05 | [CVE-2026-76813](https://nvd.nist.gov/vuln/detail/CVE-2026-76813) | High | 7.5 | CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.111, makeCkanRequest fetches upstre… |
| 2026-12-02 18:19:05 | [CVE-2026-76895](https://nvd.nist.gov/vuln/detail/CVE-2026-76895) | Medium | 6.9 | CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.109, tool output is assembled from… |
| 2026-12-02 18:19:05 | [CVE-2026-76896](https://nvd.nist.gov/vuln/detail/CVE-2026-76896) | Medium | 4.0 | CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.109, ckan_list_resources (with chec… |
| 2026-12-02 18:19:05 | [CVE-2026-76897](https://nvd.nist.gov/vuln/detail/CVE-2026-76897) | Medium | 6.1 | CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.109, the Express-based HTTP transpo… |
| 2026-12-02 18:19:06 | [CVE-2026-92146](https://nvd.nist.gov/vuln/detail/CVE-2026-92146) | Medium | 6.8 | CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.119, there is one missing normaliza… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
