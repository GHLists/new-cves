# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 22:20 UTC

New CVEs published between 2026-12-04 21:19 UTC and 2026-12-04 22:20 UTC.

[Full CSV](data/new-cves-2026-12-04T22-20-06-542595Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 22:18:12 | [CVE-2026-135758](https://nvd.nist.gov/vuln/detail/CVE-2026-135758) | Medium | 6.9 | A heap-based buffer overflow in the license file parser of Revenera FlexNet Publisher lmadmin versions 11.19.10 and pri… |
| 2026-12-04 22:18:12 | [CVE-2026-135759](https://nvd.nist.gov/vuln/detail/CVE-2026-135759) | High | 7.0 | A directory traversal vulnerability in the importLicense function of Revenera FlexNet Publisher lmadmin versions 11.19.… |
| 2026-12-04 22:18:12 | [CVE-2026-135760](https://nvd.nist.gov/vuln/detail/CVE-2026-135760) | High | 8.6 | External control of a file path in Revenera FlexNet Publisher lmadmin versions 11.19.10 and prior allows a remote authe… |
| 2026-12-04 22:18:14 | [CVE-2026-144887](https://nvd.nist.gov/vuln/detail/CVE-2026-144887) | Medium | 5.3 | A weakness has been identified in JeecgBoot up to 3.9.5. This impacts the function queryTableDataForLinkRecord of the f… |
| 2026-12-04 22:18:14 | [CVE-2026-144888](https://nvd.nist.gov/vuln/detail/CVE-2026-144888) | Medium | 5.3 | A security vulnerability has been detected in vgmstream up to r2117. Affected is the function fopen_win of the file src… |
| 2026-12-04 22:18:14 | [CVE-2026-144889](https://nvd.nist.gov/vuln/detail/CVE-2026-144889) | Medium | 5.3 | A vulnerability was detected in vgmstream r2117. Affected by this vulnerability is the function vgmstream_tags_reset of… |
| 2026-12-04 22:18:15 | [CVE-2026-144890](https://nvd.nist.gov/vuln/detail/CVE-2026-144890) | Medium | 5.3 | A flaw has been found in vgmstream up to r2117. Affected by this issue is the function unpack_frame of the file src/cod… |
| 2026-12-04 22:18:15 | [CVE-2026-145347](https://nvd.nist.gov/vuln/detail/CVE-2026-145347) | Medium | 5.9 | repmgr 4.0.0 through 5.5.1 is affected by an OS command injection vulnerability (CWE-78) in the pg_basebackup and pg_re… |
| 2026-12-04 22:18:15 | [CVE-2026-145348](https://nvd.nist.gov/vuln/detail/CVE-2026-145348) | Medium | 5.9 | repmgr 4.0.0 through 5.5.1 is affected by an OS command injection vulnerability (CWE-78) in the commands it runs on oth… |
| 2026-12-04 22:18:15 | [CVE-2026-145353](https://nvd.nist.gov/vuln/detail/CVE-2026-145353) | Medium | 5.8 | Avahi through 0.9-rc5 contains an origin validation error in libavahi-client that allows unprivileged local users to de… |
| 2026-12-04 22:18:16 | [CVE-2026-145354](https://nvd.nist.gov/vuln/detail/CVE-2026-145354) | Medium | 6.8 | Avahi through 0.9-rc5 contains an uncontrolled resource allocation vulnerability that allows local users to bypass the… |
| 2026-12-04 22:18:16 | [CVE-2026-145355](https://nvd.nist.gov/vuln/detail/CVE-2026-145355) | Medium | 6.9 | Turso AgentFS 0.4.0 through 0.6.4 contains a path traversal vulnerability that allows NFS clients to escape the overlay… |
| 2026-12-04 22:18:16 | [CVE-2026-145356](https://nvd.nist.gov/vuln/detail/CVE-2026-145356) | Medium | 5.7 | open-multi-agent 1.5.0 before 1.27.0 contains a sandbox escape vulnerability in resolvePathWithinCwd that allows attack… |
| 2026-12-04 22:18:16 | [CVE-2026-145357](https://nvd.nist.gov/vuln/detail/CVE-2026-145357) | Medium | 6.3 | Metorial Platform through commit 1b5ff9b contains an egress policy bypass vulnerability in the MCP runtime OAuth client… |
| 2026-12-04 22:18:16 | [CVE-2026-145358](https://nvd.nist.gov/vuln/detail/CVE-2026-145358) | High | 7.1 | markdownify-mcp before 2.0.0 contains an uncontrolled resource consumption vulnerability that allows attackers to exhau… |
| 2026-12-04 22:18:17 | [CVE-2026-145359](https://nvd.nist.gov/vuln/detail/CVE-2026-145359) | Critical | 9.2 | MCPJungle 0.1.11 through 0.4.7 contains a missing authentication vulnerability in the POST /init endpoint that allows u… |
| 2026-12-04 22:18:17 | [CVE-2026-145360](https://nvd.nist.gov/vuln/detail/CVE-2026-145360) | Critical | 9.1 | bb-browser 0.12.0 through 0.14.2 contains a missing authentication vulnerability that allows remote attackers to invoke… |
| 2026-12-04 22:18:17 | [CVE-2026-145361](https://nvd.nist.gov/vuln/detail/CVE-2026-145361) | Medium | 5.7 | libid3tag through 0.16.4 contains an integer overflow vulnerability in id3_parse_latin1() in src/parse.c that lets atta… |
| 2026-12-04 22:18:17 | [CVE-2026-145364](https://nvd.nist.gov/vuln/detail/CVE-2026-145364) | High | 8.2 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, an operato… |
| 2026-12-04 22:18:18 | [CVE-2026-145366](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) | High | 8.2 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, E… |
| 2026-12-04 22:18:18 | [CVE-2026-145367](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) | High | 7.7 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, i… |
| 2026-12-04 22:18:18 | [CVE-2026-145368](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) | High | 7.7 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, a… |
| 2026-12-04 22:18:18 | [CVE-2026-145369](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) | Medium | 6.4 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, t… |
| 2026-12-04 22:18:18 | [CVE-2026-145370](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) | High | 7.7 | Istio is an open platform to connect, manage, and secure microservices. Prior to 1.30.9, 1.31.5, and 1.32.1, getRemoteC… |
| 2026-12-04 22:18:18 | [CVE-2026-145365](https://nvd.nist.gov/vuln/detail/CVE-2026-145365) | Medium | 6.5 | Istio Ztunnel provides an implementation of the ztunnel component of ambient mesh. From 1.30.0 until 1.30.8 and 1.31.4,… |
| 2026-12-04 22:18:19 | [CVE-2026-145371](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) | High | 7.7 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, i… |
| 2026-12-04 22:18:19 | [CVE-2026-145372](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) | High | 7.7 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, w… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
