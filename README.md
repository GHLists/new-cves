# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 17:18 UTC

New CVEs published between 2026-12-29 16:20 UTC and 2026-12-29 17:18 UTC.

[Full CSV](data/new-cves-2026-12-29T17-18-40-646838Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 16:20:18 | [CVE-2026-161728](https://nvd.nist.gov/vuln/detail/CVE-2026-161728) |  |  | In the Linux kernel, the following vulnerability has been resolved: tipc: initialize the whole connect retry delay When… |
| 2026-12-29 16:20:18 | [CVE-2026-161729](https://nvd.nist.gov/vuln/detail/CVE-2026-161729) |  |  | In the Linux kernel, the following vulnerability has been resolved: bpf: Don't use an unset inner transport header A de… |
| 2026-12-29 16:20:18 | [CVE-2026-161730](https://nvd.nist.gov/vuln/detail/CVE-2026-161730) |  |  | In the Linux kernel, the following vulnerability has been resolved: ipv6: skip walkers of other tables when a route lea… |
| 2026-12-29 16:20:18 | [CVE-2026-161731](https://nvd.nist.gov/vuln/detail/CVE-2026-161731) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvmet-auth: store the DH-CHAP key offset instead of… |
| 2026-12-29 16:20:19 | [CVE-2026-161732](https://nvd.nist.gov/vuln/detail/CVE-2026-161732) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't let concurrent teardowns move… |
| 2026-12-29 16:20:19 | [CVE-2026-161733](https://nvd.nist.gov/vuln/detail/CVE-2026-161733) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't let the connection setup over… |
| 2026-12-29 16:20:19 | [CVE-2026-161734](https://nvd.nist.gov/vuln/detail/CVE-2026-161734) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme: guard nvme_strlen() against all-space strings… |
| 2026-12-29 16:20:19 | [CVE-2026-161735](https://nvd.nist.gov/vuln/detail/CVE-2026-161735) |  |  | In the Linux kernel, the following vulnerability has been resolved: firmware: stratix10-svc: Use proper atomic to fix p… |
| 2026-12-29 16:20:19 | [CVE-2026-161736](https://nvd.nist.gov/vuln/detail/CVE-2026-161736) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_printer: use the active RX list in s… |
| 2026-12-29 16:20:19 | [CVE-2026-161737](https://nvd.nist.gov/vuln/detail/CVE-2026-161737) |  |  | In the Linux kernel, the following vulnerability has been resolved: drm/xe/migrate: fix pte_update_cmd_size() for non-4… |
| 2026-12-29 16:20:19 | [CVE-2026-161738](https://nvd.nist.gov/vuln/detail/CVE-2026-161738) |  |  | In the Linux kernel, the following vulnerability has been resolved: ext4: fix the logical block counter overflow in ind… |
| 2026-12-29 16:20:19 | [CVE-2026-161739](https://nvd.nist.gov/vuln/detail/CVE-2026-161739) |  |  | In the Linux kernel, the following vulnerability has been resolved: ext4: check return value of blkdev_issue_flush() wh… |
| 2026-12-29 16:20:20 | [CVE-2026-161740](https://nvd.nist.gov/vuln/detail/CVE-2026-161740) |  |  | In the Linux kernel, the following vulnerability has been resolved: ALSA: hda/realtek: Fix incorrect fixup definitions… |
| 2026-12-29 16:20:20 | [CVE-2026-161741](https://nvd.nist.gov/vuln/detail/CVE-2026-161741) |  |  | In the Linux kernel, the following vulnerability has been resolved: s390/sclp_ocf: Fix calculation GDS values length Fi… |
| 2026-12-29 16:20:20 | [CVE-2026-161742](https://nvd.nist.gov/vuln/detail/CVE-2026-161742) |  |  | In the Linux kernel, the following vulnerability has been resolved: tee: optee: allocate a bitmap for all valid notific… |
| 2026-12-29 16:20:20 | [CVE-2026-161743](https://nvd.nist.gov/vuln/detail/CVE-2026-161743) |  |  | In the Linux kernel, the following vulnerability has been resolved: kprobes: Make optprobe optimizer multi-generational… |
| 2026-12-29 16:20:20 | [CVE-2026-161744](https://nvd.nist.gov/vuln/detail/CVE-2026-161744) |  |  | In the Linux kernel, the following vulnerability has been resolved: misc: fastrpc: remove dead context drain in fastrpc… |
| 2026-12-29 16:20:20 | [CVE-2026-161745](https://nvd.nist.gov/vuln/detail/CVE-2026-161745) |  |  | In the Linux kernel, the following vulnerability has been resolved: ipv6: rpl: unclone the skb before modifying the pac… |
| 2026-12-29 16:20:20 | [CVE-2026-161746](https://nvd.nist.gov/vuln/detail/CVE-2026-161746) |  |  | In the Linux kernel, the following vulnerability has been resolved: ext4: do not accept rec_len 0 for block sizes below… |
| 2026-12-29 16:20:20 | [CVE-2026-161747](https://nvd.nist.gov/vuln/detail/CVE-2026-161747) |  |  | In the Linux kernel, the following vulnerability has been resolved: fou: unclone skb before changing the outer header o… |
| 2026-12-29 16:20:21 | [CVE-2026-161748](https://nvd.nist.gov/vuln/detail/CVE-2026-161748) |  |  | In the Linux kernel, the following vulnerability has been resolved: bpf, sockmap: Don't let an SK_PASS verdict cover th… |
| 2026-12-29 16:20:21 | [CVE-2026-161749](https://nvd.nist.gov/vuln/detail/CVE-2026-161749) |  |  | In the Linux kernel, the following vulnerability has been resolved: tcp: clamp RTT samples in tcp_rtt_estimator() tcp_r… |
| 2026-12-29 16:20:22 | [CVE-2026-161936](https://nvd.nist.gov/vuln/detail/CVE-2026-161936) | Medium | 5.3 | Audiobookshelf before 2.39.0 contains a missing authorization vulnerability in MeController.updateUserEReaderDevices()… |
| 2026-12-29 16:20:22 | [CVE-2026-161937](https://nvd.nist.gov/vuln/detail/CVE-2026-161937) | High | 8.5 | Kitware MetaIO before commit 0202161 contains an out-of-bounds write vulnerability in MetaObject::M_Read() and MET_Init… |
| 2026-12-29 16:20:22 | [CVE-2026-161938](https://nvd.nist.gov/vuln/detail/CVE-2026-161938) | High | 7.1 | msgraphfs before 0.5.1 contains an improper encoding vulnerability in _path_to_url(), _touch() and upload session code… |
| 2026-12-29 16:20:22 | [CVE-2026-161939](https://nvd.nist.gov/vuln/detail/CVE-2026-161939) | High | 8.2 | Glide before 3.2.1 and 4.2.2 contains a path traversal vulnerability in Server::getCachePath() that appends the unvalid… |
| 2026-12-29 16:20:22 | [CVE-2026-161940](https://nvd.nist.gov/vuln/detail/CVE-2026-161940) | High | 8.5 | Operately before 1.12.0 contains a stored cross-site scripting vulnerability that allows authenticated company members… |
| 2026-12-29 16:20:23 | [CVE-2026-161941](https://nvd.nist.gov/vuln/detail/CVE-2026-161941) | High | 7.1 | OpenGRC before 1.1.0 contains a missing authorization vulnerability in the priv-storage, media and survey-attachment do… |
| 2026-12-29 16:20:23 | [CVE-2026-161942](https://nvd.nist.gov/vuln/detail/CVE-2026-161942) | High | 7.1 | NSQ nsqadmin through 1.3.0 contains a cross-site request forgery vulnerability in createTopicChannelHandler() and topic… |
| 2026-12-29 16:20:23 | [CVE-2026-161943](https://nvd.nist.gov/vuln/detail/CVE-2026-161943) | Medium | 5.3 | OrchardCore before 3.0.2 contains a missing authorization vulnerability in the mediaAssets GraphQL query that allows au… |
| 2026-12-29 16:20:23 | [CVE-2026-161944](https://nvd.nist.gov/vuln/detail/CVE-2026-161944) | Medium | 5.3 | OrchardCore before 3.0.2 contains a missing authorization vulnerability in the widgets field of the siteLayers GraphQL… |
| 2026-12-29 16:20:23 | [CVE-2026-161945](https://nvd.nist.gov/vuln/detail/CVE-2026-161945) | Medium | 5.3 | bepasty 0.6.0 before 1.3.0 contains an open redirect vulnerability in display.py that passes the delay query argument u… |
| 2026-12-29 16:20:24 | [CVE-2026-161946](https://nvd.nist.gov/vuln/detail/CVE-2026-161946) | Medium | 5.1 | bepasty 0.6.0 before 1.3.0 contains a stored cross-site scripting vulnerability in the display view for text/x-bepasty-… |
| 2026-12-29 16:20:24 | [CVE-2026-161947](https://nvd.nist.gov/vuln/detail/CVE-2026-161947) | Medium | 5.3 | AKHQ through 0.29.2 contains an incorrect authorization vulnerability in SchemaController that allows authenticated use… |
| 2026-12-29 16:20:24 | [CVE-2026-161948](https://nvd.nist.gov/vuln/detail/CVE-2026-161948) | Medium | 5.3 | Greenbone gvmd before 26.33.2 contains an incorrect authorization vulnerability in modify_asset() and delete_asset() th… |
| 2026-12-29 16:20:24 | [CVE-2026-161949](https://nvd.nist.gov/vuln/detail/CVE-2026-161949) | High | 7.1 | RisingWave before 3.1.0 contains a missing authorization vulnerability in read_rw_sources_info() that allows authentica… |
| 2026-12-29 16:20:24 | [CVE-2026-161950](https://nvd.nist.gov/vuln/detail/CVE-2026-161950) | Critical | 9.1 | Twenty before 2.36.0 contains an improper authentication vulnerability in AuthService.checkAccessForSignIn() that grant… |
| 2026-12-29 16:20:25 | [CVE-2026-161951](https://nvd.nist.gov/vuln/detail/CVE-2026-161951) | Medium | 5.3 | sing-box before 1.14.12 and 1.15.0-alpha.1 before 1.15.0-beta.7 contains a routing rule bypass vulnerability because do… |
| 2026-12-29 16:20:25 | [CVE-2026-161952](https://nvd.nist.gov/vuln/detail/CVE-2026-161952) | High | 8.6 | Nebulynk before 0.8.6 contains a privilege escalation vulnerability that allows authenticated users with create_invites… |
| 2026-12-29 16:20:25 | [CVE-2026-161953](https://nvd.nist.gov/vuln/detail/CVE-2026-161953) | High | 7.1 | Nebulynk before 0.8.6 contains a missing authorization vulnerability in the channels service join method that allows au… |
| 2026-12-29 16:20:25 | [CVE-2026-161954](https://nvd.nist.gov/vuln/detail/CVE-2026-161954) | High | 8.2 | Cua before 0.36.8 contains an improper link resolution vulnerability in read_result() of cua-cluster member.rs that all… |
| 2026-12-29 16:20:25 | [CVE-2026-161955](https://nvd.nist.gov/vuln/detail/CVE-2026-161955) | Medium | 4.8 | Cua before 0.36.8 contains an improper link resolution vulnerability in JobDirs::release() that allows guest jobs to re… |
| 2026-12-29 16:20:26 | [CVE-2026-161956](https://nvd.nist.gov/vuln/detail/CVE-2026-161956) | High | 8.9 | safehttpx before 0.1.8 and 0.2.0 before 0.2.1 contains a server-side request forgery vulnerability in is_public_ip() th… |
| 2026-12-29 16:20:26 | [CVE-2026-161960](https://nvd.nist.gov/vuln/detail/CVE-2026-161960) | High | 8.7 | The Feedback Form Application is an XWiki extension that allows users to give feedback on the wiki. It is not bundled w… |
| 2026-12-29 16:20:26 | [CVE-2026-161962](https://nvd.nist.gov/vuln/detail/CVE-2026-161962) | High | 7.2 | eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management… |
| 2026-12-29 16:20:26 | [CVE-2026-161964](https://nvd.nist.gov/vuln/detail/CVE-2026-161964) | Medium | 4.4 | LibreNMS is a network monitoring system. Prior to 26.11.0, includes/html/pages/device/slas.inc.php renders device-contr… |
| 2026-12-29 16:20:28 | [CVE-2026-81745](https://nvd.nist.gov/vuln/detail/CVE-2026-81745) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-29 16:20:29 | [CVE-2026-81746](https://nvd.nist.gov/vuln/detail/CVE-2026-81746) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-29 16:20:29 | [CVE-2026-81748](https://nvd.nist.gov/vuln/detail/CVE-2026-81748) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-29 16:20:29 | [CVE-2026-81749](https://nvd.nist.gov/vuln/detail/CVE-2026-81749) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-29 16:20:29 | [CVE-2026-81750](https://nvd.nist.gov/vuln/detail/CVE-2026-81750) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-29 16:20:29 | [CVE-2026-81751](https://nvd.nist.gov/vuln/detail/CVE-2026-81751) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
