# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 21:19 UTC

New CVEs published between 2026-12-01 20:21 UTC and 2026-12-01 21:19 UTC.

[Full CSV](data/new-cves-2026-12-01T21-19-11-849132Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 21:16:50 | [CVE-2025-15707](https://nvd.nist.gov/vuln/detail/CVE-2025-15707) | Medium | 4.9 | An issue was discovered in Elastic Agent where configuration values marked as secret are not consistently redacted from… |
| 2026-12-01 21:16:51 | [CVE-2025-15709](https://nvd.nist.gov/vuln/detail/CVE-2025-15709) | Medium | 6.5 | An issue was discovered in Elasticsearch where a specific ES\|QL function does not properly control memory allocation. A… |
| 2026-12-01 21:16:51 | [CVE-2025-15710](https://nvd.nist.gov/vuln/detail/CVE-2025-15710) | Medium | 4.9 | An issue was discovered in Elasticsearch where a specially crafted machine learning model could read files accessible t… |
| 2026-12-01 21:16:52 | [CVE-2026-113871](https://nvd.nist.gov/vuln/detail/CVE-2026-113871) | Medium | 6.9 | An out-of-bounds write in viona allows a bhyve guest to corrupt host kernel heap memory and panic the host. viona is th… |
| 2026-12-01 21:16:52 | [CVE-2026-113880](https://nvd.nist.gov/vuln/detail/CVE-2026-113880) | Critical | 9.5 | An out-of-bounds write in the illumos NFS server allows a remote attacker to corrupt kernel memory. xdr_inline_decode_n… |
| 2026-12-01 21:16:52 | [CVE-2026-114586](https://nvd.nist.gov/vuln/detail/CVE-2026-114586) | High | 8.5 | Three memory-safety flaws in illumos STREAMS processing allow a local user to read and modify kernel heap memory and ga… |
| 2026-12-01 21:16:53 | [CVE-2026-115530](https://nvd.nist.gov/vuln/detail/CVE-2026-115530) | Medium | 6.9 | A use after free in the illumos IPv4 ICMP error generation path allows a remote attacker to cause the kernel to read fr… |
| 2026-12-01 21:16:53 | [CVE-2026-115531](https://nvd.nist.gov/vuln/detail/CVE-2026-115531) | Low | 2.3 | An out-of-bounds read in illumos ICMPv6 Packet Too Big processing allows kernel heap memory to be disclosed to local us… |
| 2026-12-01 21:16:53 | [CVE-2026-115532](https://nvd.nist.gov/vuln/detail/CVE-2026-115532) | Medium | 6.9 | An out-of-bounds read in the illumos SCTP implementation allows a remote attacker to obtain four bytes of kernel heap m… |
| 2026-12-01 21:16:54 | [CVE-2026-119257](https://nvd.nist.gov/vuln/detail/CVE-2026-119257) | Medium | 6.5 | An issue was discovered in Kibana where a specially crafted request to an API endpoint can lead to the unbounded alloca… |
| 2026-12-01 21:16:54 | [CVE-2026-127155](https://nvd.nist.gov/vuln/detail/CVE-2026-127155) | High | 7.1 | Uncontrolled resource consumption in the upload API endpoints of Canonical LXD before 6.10.2 allows an authenticated at… |
| 2026-12-01 21:16:54 | [CVE-2026-127156](https://nvd.nist.gov/vuln/detail/CVE-2026-127156) | Medium | 6.5 | Improper access control in image unpacking in Canonical LXD before 4.0.16, 5.0.12, 5.21.10, 6.10.2 allows a project-sco… |
| 2026-12-01 21:16:55 | [CVE-2026-127159](https://nvd.nist.gov/vuln/detail/CVE-2026-127159) | High | 7.1 | Uncontrolled resource consumption in the migration protocol of Canonical LXD before 6.10.2 allows an authenticated atta… |
| 2026-12-01 21:16:57 | [CVE-2026-134177](https://nvd.nist.gov/vuln/detail/CVE-2026-134177) | High | 7.7 | The illumos IPv4 input path mishandles self-encapsulated packets received without IPsec protection, allowing a remote a… |
| 2026-12-01 21:16:57 | [CVE-2026-136232](https://nvd.nist.gov/vuln/detail/CVE-2026-136232) | Medium | 4.8 | An out-of-bounds read in viona allows a bhyve guest to cause host kernel memory outside the guest to be interpreted as… |
| 2026-12-01 21:16:58 | [CVE-2026-136233](https://nvd.nist.gov/vuln/detail/CVE-2026-136233) | Medium | 6.8 | A reachable assertion in the illumos IP Filter Ethernet hook allows a bhyve guest to panic the host. ipf_hook_ether() i… |
| 2026-12-01 21:16:58 | [CVE-2026-136234](https://nvd.nist.gov/vuln/detail/CVE-2026-136234) | Medium | 4.8 | An unchecked return value in the illumos bhyve virtio implementation allows a guest to write to memory of the bhyve pro… |
| 2026-12-01 21:16:58 | [CVE-2026-136235](https://nvd.nist.gov/vuln/detail/CVE-2026-136235) | High | 8.5 | An out-of-bounds write in the illumos bhyve virtio implementation allows a guest to corrupt heap memory of the bhyve pr… |
| 2026-12-01 21:16:58 | [CVE-2026-136236](https://nvd.nist.gov/vuln/detail/CVE-2026-136236) | High | 8.5 | An integer underflow in the illumos bhyve virtio-blk device model allows a guest to cause block I/O to be performed on… |
| 2026-12-01 21:16:59 | [CVE-2026-136237](https://nvd.nist.gov/vuln/detail/CVE-2026-136237) | Medium | 4.8 | An out-of-bounds read in the illumos bhyve virtio implementation allows a guest to cause the bhyve process to read heap… |
| 2026-12-01 21:16:59 | [CVE-2026-136238](https://nvd.nist.gov/vuln/detail/CVE-2026-136238) | Medium | 6.0 | A missing authorization check in viona allows a process in a non-global zone to attach to a datalink that is not assign… |
| 2026-12-01 21:17:01 | [CVE-2026-136587](https://nvd.nist.gov/vuln/detail/CVE-2026-136587) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. This candidate is a reservation duplicate of an unpubli… |
| 2026-12-01 21:17:06 | [CVE-2026-139851](https://nvd.nist.gov/vuln/detail/CVE-2026-139851) | Medium | 6.5 | Incorrect authorization in Elasticsearch transform configuration migration can bypass document-level security. An autom… |
| 2026-12-01 21:17:06 | [CVE-2026-139853](https://nvd.nist.gov/vuln/detail/CVE-2026-139853) | Medium | 4.3 | A missing authorization flaw was discovered in Kibana when Fleet space awareness is enabled. An attacker with both Inte… |
| 2026-12-01 21:17:06 | [CVE-2026-139865](https://nvd.nist.gov/vuln/detail/CVE-2026-139865) | Medium | 6.5 | A missing authorization flaw in Kibana allows an authenticated user with low privileges to retrieve stream-derived outp… |
| 2026-12-01 21:17:06 | [CVE-2026-139867](https://nvd.nist.gov/vuln/detail/CVE-2026-139867) | Medium | 4.3 | A missing authorization flaw was discovered in Kibana. An attacker with access to the Security Solution Entity Analytic… |
| 2026-12-01 21:17:07 | [CVE-2026-139870](https://nvd.nist.gov/vuln/detail/CVE-2026-139870) | Medium | 6.5 | An issue was discovered in Kibana where a specially crafted request can lead to uncontrolled resource consumption. An a… |
| 2026-12-01 21:17:07 | [CVE-2026-139879](https://nvd.nist.gov/vuln/detail/CVE-2026-139879) | Medium | 5.4 | An incorrect authorization flaw in Kibana Fleet allows an authenticated user with Fleet Agent policies: Read privileges… |
| 2026-12-01 21:17:07 | [CVE-2026-139896](https://nvd.nist.gov/vuln/detail/CVE-2026-139896) | Medium | 6.5 | A vulnerability was identified in the Machine Learning feature of Kibana. An authenticated attacker with the required M… |
| 2026-12-01 21:17:07 | [CVE-2026-139899](https://nvd.nist.gov/vuln/detail/CVE-2026-139899) | Medium | 6.5 | An issue in Kibana Fleet allows an authenticated user with Agent policies: All privileges to modify an agent policy in… |
| 2026-12-01 21:17:07 | [CVE-2026-139906](https://nvd.nist.gov/vuln/detail/CVE-2026-139906) | Medium | 4.3 | An issue was discovered in Kibana where a user with privileges to create an index could supply a specially crafted inde… |
| 2026-12-01 21:17:07 | [CVE-2026-139907](https://nvd.nist.gov/vuln/detail/CVE-2026-139907) | High | 7.5 | An uncontrolled resource consumption vulnerability was identified in the Filebeat http_endpoint input component. When H… |
| 2026-12-01 21:17:07 | [CVE-2026-139908](https://nvd.nist.gov/vuln/detail/CVE-2026-139908) | Medium | 6.5 | An issue was discovered in Kibana where the allowlist validation for HTTP-based connectors can be bypassed. When the co… |
| 2026-12-01 21:17:08 | [CVE-2026-139909](https://nvd.nist.gov/vuln/detail/CVE-2026-139909) | Medium | 5.3 | A missing authorization issue was discovered in Kibana. An attacker with privileges to enable or disable detection rule… |
| 2026-12-01 21:17:08 | [CVE-2026-140083](https://nvd.nist.gov/vuln/detail/CVE-2026-140083) | Critical | 9.1 | Improper certificate validation in HTTPS session creation in Canonical pylxd before 2.4.3 allows an active network atta… |
| 2026-12-01 21:17:08 | [CVE-2026-140084](https://nvd.nist.gov/vuln/detail/CVE-2026-140084) | Medium | 6.5 | Incorrect authorization in the resource-creation endpoints in Canonical LXD 5.21.0 through 5.21.9 allows an authenticat… |
| 2026-12-01 21:17:09 | [CVE-2026-140085](https://nvd.nist.gov/vuln/detail/CVE-2026-140085) | High | 7.3 | Uncontrolled search path element in the run-host command wrapper in Canonical LXD 6.10 before 6.10.2 allows any local u… |
| 2026-12-01 21:17:09 | [CVE-2026-140086](https://nvd.nist.gov/vuln/detail/CVE-2026-140086) | High | 7.5 | Improper link resolution before file access in the lxc image export command in Canonical LXD before 4.0.16, 5.0.12, 5.2… |
| 2026-12-01 21:17:09 | [CVE-2026-141149](https://nvd.nist.gov/vuln/detail/CVE-2026-141149) | Medium | 4.3 | A missing authorization vulnerability in Kibana Fleet allows a user with Integrations All and Agent Policies All privil… |
| 2026-12-01 21:17:09 | [CVE-2026-141150](https://nvd.nist.gov/vuln/detail/CVE-2026-141150) | Medium | 5.3 | An authorization bypass vulnerability in Elasticsearch allows an authenticated user with read access to an index to man… |
| 2026-12-01 21:17:09 | [CVE-2026-141152](https://nvd.nist.gov/vuln/detail/CVE-2026-141152) | Medium | 4.3 | An incorrect authorization vulnerability in Kibana Fleet allows a user with the Fleet Settings All sub-feature privileg… |
| 2026-12-01 21:17:10 | [CVE-2026-141219](https://nvd.nist.gov/vuln/detail/CVE-2026-141219) | Medium | 6.5 | An issue was discovered in the Packetbeat MySQL protocol parser. Specially crafted network traffic can cause an out-of-… |
| 2026-12-01 21:17:10 | [CVE-2026-141416](https://nvd.nist.gov/vuln/detail/CVE-2026-141416) | Medium | 6.1 | Bootstrap is the most popular HTML, CSS, and JavaScript framework for developing responsive, mobile-first projects on t… |
| 2026-12-01 21:17:10 | [CVE-2026-141468](https://nvd.nist.gov/vuln/detail/CVE-2026-141468) | Medium | 6.1 | Bootstrap is the most popular HTML, CSS, and JavaScript framework for developing responsive, mobile-first projects on t… |
| 2026-12-01 21:17:10 | [CVE-2026-141469](https://nvd.nist.gov/vuln/detail/CVE-2026-141469) | Medium | 5.3 | fast-xml-parser allows users to process XML from JS object without C/C++ based libraries or callbacks. Prior to version… |
| 2026-12-01 21:17:10 | [CVE-2026-141470](https://nvd.nist.gov/vuln/detail/CVE-2026-141470) | High | 8.2 | Mongoose is an embedded web server and network library. From 7.21 until 7.24, Mongoose's built-in TCP/IP stack with MG_… |
| 2026-12-01 21:17:11 | [CVE-2026-141471](https://nvd.nist.gov/vuln/detail/CVE-2026-141471) | Critical | 9.1 | Mongoose is an embedded web server and network library. From 7.17 until 7.24, Mongoose's MG_TLS_BUILTIN client in src/t… |
| 2026-12-01 21:17:11 | [CVE-2026-141472](https://nvd.nist.gov/vuln/detail/CVE-2026-141472) | High | 8.7 | Mongoose is an embedded web server and network library. Prior to 7.24, a remote unauthenticated TLS client can cause a… |
| 2026-12-01 21:17:11 | [CVE-2026-141510](https://nvd.nist.gov/vuln/detail/CVE-2026-141510) | Medium | 5.9 | Mongoose is an embedded web server and network library. In 7.23, Mongoose's mg_http_parse_headers() in src/http.c can a… |
| 2026-12-01 21:17:11 | [CVE-2026-141511](https://nvd.nist.gov/vuln/detail/CVE-2026-141511) | High | 8.7 | Mongoose is an embedded web server and network library. Prior to 7.22, the Mongoose MQTT broker tutorial's mg_mqtt_next… |
| 2026-12-01 21:17:11 | [CVE-2026-141514](https://nvd.nist.gov/vuln/detail/CVE-2026-141514) | Low | 3.7 | minimatch is a minimal matching utility for converting glob expressions into JavaScript RegExp objects. From 11.0.6 unt… |
| 2026-12-01 21:17:11 | [CVE-2026-141523](https://nvd.nist.gov/vuln/detail/CVE-2026-141523) | Medium | 6.5 | Ruby JSON is a JSON implementation for Ruby. From 2.18.0 until 2.18.2 and 2.19.3, JSON.parse can perform an out-of-boun… |
| 2026-12-01 21:17:11 | [CVE-2026-141524](https://nvd.nist.gov/vuln/detail/CVE-2026-141524) | Low | 3.7 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 21:17:12 | [CVE-2026-141525](https://nvd.nist.gov/vuln/detail/CVE-2026-141525) | Medium | 5.9 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 21:17:12 | [CVE-2026-141526](https://nvd.nist.gov/vuln/detail/CVE-2026-141526) | Medium | 5.9 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 21:17:12 | [CVE-2026-141527](https://nvd.nist.gov/vuln/detail/CVE-2026-141527) | Medium | 5.9 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 21:17:12 | [CVE-2026-141528](https://nvd.nist.gov/vuln/detail/CVE-2026-141528) | Medium | 5.9 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 21:17:12 | [CVE-2026-141529](https://nvd.nist.gov/vuln/detail/CVE-2026-141529) | Low | 3.7 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 21:17:13 | [CVE-2026-16344](https://nvd.nist.gov/vuln/detail/CVE-2026-16344) | Medium | 4.1 | A race condition in the SMB/CIFS open() can yield a used-after-freed control block that in theory could be rewired to a… |
| 2026-12-01 21:17:19 | [CVE-2026-58996](https://nvd.nist.gov/vuln/detail/CVE-2026-58996) |  |  | In multiple functions of SubscriptionManagerService.java, there is a possible permission bypass due to a missing permis… |
| 2026-12-01 21:17:19 | [CVE-2026-58999](https://nvd.nist.gov/vuln/detail/CVE-2026-58999) |  |  | In multiple locations, there is a possible permission bypass due to a confused deputy. This could lead to local escalat… |
| 2026-12-01 21:17:19 | [CVE-2026-59009](https://nvd.nist.gov/vuln/detail/CVE-2026-59009) |  |  | In createCommonTriggers of MmsSmsDatabaseHelper.java, there is a possible permission bypass due to a logic error in the… |
| 2026-12-01 21:17:19 | [CVE-2026-59018](https://nvd.nist.gov/vuln/detail/CVE-2026-59018) |  |  | In loadSavedComponents of MediaResumeListener.kt, there is a possible denial of service due to an incorrect bounds chec… |
| 2026-12-01 21:17:19 | [CVE-2026-59019](https://nvd.nist.gov/vuln/detail/CVE-2026-59019) |  |  | In multiple locations, there is a possible permission bypass due to a confused deputy. This could lead to local informa… |
| 2026-12-01 21:17:19 | [CVE-2026-59024](https://nvd.nist.gov/vuln/detail/CVE-2026-59024) |  |  | In impeg2d_dec_i_mb_params of impeg2d_i_pic.c, there is a possible out-of-bounds write due to a logic error in the code… |
| 2026-12-01 21:17:19 | [CVE-2026-59025](https://nvd.nist.gov/vuln/detail/CVE-2026-59025) |  |  | In multiple functions of ConnectionServiceWrapper.java, there is a possible permission bypass due to a confused deputy.… |
| 2026-12-01 21:17:19 | [CVE-2026-59026](https://nvd.nist.gov/vuln/detail/CVE-2026-59026) |  |  | In multiple locations, there is a possible permission bypass due to a logic error in the code. This could lead to local… |
| 2026-12-01 21:17:20 | [CVE-2026-59027](https://nvd.nist.gov/vuln/detail/CVE-2026-59027) |  |  | In NativeCrypto_SSL_get0_ech_name_override of native_crypto.cc, there is a possible out-of-bounds read due to a missing… |
| 2026-12-01 21:17:20 | [CVE-2026-59029](https://nvd.nist.gov/vuln/detail/CVE-2026-59029) |  |  | In setTaskDescription of ActivityRecord.java, there is a possible permission bypass due to a confused deputy. This coul… |
| 2026-12-01 21:17:20 | [CVE-2026-59030](https://nvd.nist.gov/vuln/detail/CVE-2026-59030) | High | 7.4 | In multiple functions of HostEmulationManager.java, there is a possible permission bypass due to a race condition. This… |
| 2026-12-01 21:17:20 | [CVE-2026-59033](https://nvd.nist.gov/vuln/detail/CVE-2026-59033) |  |  | In multiple locations, there is a possible use-after-free due to a race condition. This could lead to remote escalation… |
| 2026-12-01 21:17:20 | [CVE-2026-59035](https://nvd.nist.gov/vuln/detail/CVE-2026-59035) |  |  | In PROCESS_CALLLOG_INFO of AndroidManifest.xml, there is a possible permission bypass due to a missing permission check… |
| 2026-12-01 21:17:20 | [CVE-2026-59036](https://nvd.nist.gov/vuln/detail/CVE-2026-59036) | High | 8.4 | In postNotification of ServiceRecord.java, there is a possible permission bypass due to a confused deputy. This could l… |
| 2026-12-01 21:17:20 | [CVE-2026-59037](https://nvd.nist.gov/vuln/detail/CVE-2026-59037) |  |  | In onCallRedirectionComplete of CallsManager.java, there is a possible permission bypass due to a logic error in the co… |
| 2026-12-01 21:17:21 | [CVE-2026-59038](https://nvd.nist.gov/vuln/detail/CVE-2026-59038) |  |  | In setCompoundButtonChecked of RemoteViews.java, there is a possible permission bypass due to a logic error in the code… |
| 2026-12-01 21:17:21 | [CVE-2026-59039](https://nvd.nist.gov/vuln/detail/CVE-2026-59039) |  |  | In IP Multimedia Subsystem, there is a possible memory corruption due to a race condition. This could lead to remote co… |
| 2026-12-01 21:17:21 | [CVE-2026-59040](https://nvd.nist.gov/vuln/detail/CVE-2026-59040) |  |  | In multiple functions of RemoteViews.java, there is a possible permission bypass due to a logic error in the code. This… |
| 2026-12-01 21:17:21 | [CVE-2026-59041](https://nvd.nist.gov/vuln/detail/CVE-2026-59041) | High | 8.4 | In setRequestedApplicationGrammaticalGender of GrammaticalInflectionService.java, there is a possible permission bypass… |
| 2026-12-01 21:17:21 | [CVE-2026-59060](https://nvd.nist.gov/vuln/detail/CVE-2026-59060) |  |  | In init of Session.kt, there is a possible permission bypass due to a logic error in the code. This could lead to physi… |
| 2026-12-01 21:17:21 | [CVE-2026-72646](https://nvd.nist.gov/vuln/detail/CVE-2026-72646) | Medium | 6.5 | An allocation-of-resources vulnerability in Kibana alerting rule snooze schedules allows an authenticated user with pri… |
| 2026-12-01 21:17:22 | [CVE-2026-85259](https://nvd.nist.gov/vuln/detail/CVE-2026-85259) | Critical | 10.0 | A Code Injection vulnerability in automated triage workflows in Google Gemini CLI and run-gemini-cli GitHub Action vers… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
