# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 21:21 UTC

New CVEs published between 2026-12-23 20:23 UTC and 2026-12-23 21:21 UTC.

[Full CSV](data/new-cves-2026-12-23T21-21-34-576949Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 21:18:35 | [CVE-2026-102836](https://nvd.nist.gov/vuln/detail/CVE-2026-102836) | Medium | 5.9 | Pheditor is a single-file editor and file manager written in PHP. In versions 2.0.8 and earlier, Pheditor's file manage… |
| 2026-12-23 21:18:36 | [CVE-2026-102838](https://nvd.nist.gov/vuln/detail/CVE-2026-102838) | High | 7.1 | mediasoup is a WebRTC video conferencing system. In the npm package mediasoup before 3.23.0, the Rust crate mediasoup b… |
| 2026-12-23 21:18:36 | [CVE-2026-102839](https://nvd.nist.gov/vuln/detail/CVE-2026-102839) | High | 8.3 | vutuv is a social network featuring profiles of individuals and organizations. In versions before 7.141.2, when link sc… |
| 2026-12-23 21:18:36 | [CVE-2026-107344](https://nvd.nist.gov/vuln/detail/CVE-2026-107344) | High | 7.5 | IBM Power Systems Firmware FW1120.00 through FW1120.02, and FW1110.00 through FW1110.32 is affected by a vulnerability… |
| 2026-12-23 21:18:36 | [CVE-2026-107367](https://nvd.nist.gov/vuln/detail/CVE-2026-107367) |  |  | An authenticated attacker can cause excessive memory allocation via Openwire compressed message body encodings that whe… |
| 2026-12-23 21:18:36 | [CVE-2026-107673](https://nvd.nist.gov/vuln/detail/CVE-2026-107673) | Medium | 6.8 | IBM Power Systems Firmware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, FW1060.00 through FW1060.82, and F… |
| 2026-12-23 21:18:37 | [CVE-2026-110722](https://nvd.nist.gov/vuln/detail/CVE-2026-110722) |  |  | When an unauthenticated attacker sends an MQTT CONNECT packet with a known subscriber's client ID and fails authenticat… |
| 2026-12-23 21:18:37 | [CVE-2026-111599](https://nvd.nist.gov/vuln/detail/CVE-2026-111599) |  |  | A low-privilege, authenticated client can escalate their privileges by using the Core protocol to capture cluster admin… |
| 2026-12-23 21:18:37 | [CVE-2026-115500](https://nvd.nist.gov/vuln/detail/CVE-2026-115500) |  |  | Improper restriction of XML external entity reference in XPATH selectors allows SSRF and local file disclosure. This is… |
| 2026-12-23 21:18:37 | [CVE-2026-118033](https://nvd.nist.gov/vuln/detail/CVE-2026-118033) |  |  | An unauthenticated MQTT client can cause the broker to buffer up to 256 MB of heap per connection before authentication… |
| 2026-12-23 21:18:37 | [CVE-2026-118361](https://nvd.nist.gov/vuln/detail/CVE-2026-118361) | High | 8.0 | IBM Power Systems Firemware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, and FW1060.00 through FW1060.82 i… |
| 2026-12-23 21:18:37 | [CVE-2026-119698](https://nvd.nist.gov/vuln/detail/CVE-2026-119698) |  |  | The broker does not redact password field values when returning the results of the following management operations: get… |
| 2026-12-23 21:18:37 | [CVE-2026-119815](https://nvd.nist.gov/vuln/detail/CVE-2026-119815) |  |  | An authenticated user with no management permissions can create and invoke a javax.management.loading.MLet MBean via a… |
| 2026-12-23 21:18:38 | [CVE-2026-120748](https://nvd.nist.gov/vuln/detail/CVE-2026-120748) |  |  | The broker decodes TypedProperties and Core SessionContinuationMessage packet fields using attacker-controlled length a… |
| 2026-12-23 21:18:38 | [CVE-2026-120750](https://nvd.nist.gov/vuln/detail/CVE-2026-120750) |  |  | An authenticated client with no permissions on a target address can cause catastrophic backtracking in the address/secu… |
| 2026-12-23 21:18:38 | [CVE-2026-120751](https://nvd.nist.gov/vuln/detail/CVE-2026-120751) |  |  | A race between an authorization check and a concurrent security-settings change can leave a revoked permission cached a… |
| 2026-12-23 21:18:38 | [CVE-2026-120760](https://nvd.nist.gov/vuln/detail/CVE-2026-120760) | High | 8.5 | An integer overflow in the virtual dataset (VDS) layout decoder of HDF5 1.10.0 through 2.3.0 lets an attacker cause a h… |
| 2026-12-23 21:18:38 | [CVE-2026-125305](https://nvd.nist.gov/vuln/detail/CVE-2026-125305) |  |  | An authenticated client with permission to send a message via any supported protocol to an address consumed by an MQTT… |
| 2026-12-23 21:18:38 | [CVE-2026-126038](https://nvd.nist.gov/vuln/detail/CVE-2026-126038) |  |  | An unauthenticated client that sends only the beginning of an HTTP request can hold the connection open indefinitely, b… |
| 2026-12-23 21:18:39 | [CVE-2026-127068](https://nvd.nist.gov/vuln/detail/CVE-2026-127068) | High | 8.5 | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to bypass security restric… |
| 2026-12-23 21:18:39 | [CVE-2026-128883](https://nvd.nist.gov/vuln/detail/CVE-2026-128883) | High | 8.1 | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to obtain sensitive inform… |
| 2026-12-23 21:18:39 | [CVE-2026-130564](https://nvd.nist.gov/vuln/detail/CVE-2026-130564) | High | 7.4 | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote attacker to take over an existing user account du… |
| 2026-12-23 21:18:40 | [CVE-2026-146708](https://nvd.nist.gov/vuln/detail/CVE-2026-146708) | Medium | 6.9 | Function Call with Incorrectly Specified Arguments in DPExhaustiveReportHistogram (formerly DPClosedDomainHistogram) in… |
| 2026-12-23 21:18:40 | [CVE-2026-146782](https://nvd.nist.gov/vuln/detail/CVE-2026-146782) |  |  | Improper neutralization of CRLF sequences ('CRLF injection') vulnerability in Apache Beam Java SDK ElasticsearchIO (org… |
| 2026-12-23 21:18:40 | [CVE-2026-155831](https://nvd.nist.gov/vuln/detail/CVE-2026-155831) | High | 8.3 | WebP Convert prior to 2.10.3 contains an improper certificate validation vulnerability in the Wpc and Ewww converters,… |
| 2026-12-23 21:18:40 | [CVE-2026-155832](https://nvd.nist.gov/vuln/detail/CVE-2026-155832) | Critical | 9.3 | NocoBase @nocobase/plugin-block-template from 1.7.0 prior to 2.2.59 contains a privilege escalation vulnerability in th… |
| 2026-12-23 21:18:41 | [CVE-2026-155833](https://nvd.nist.gov/vuln/detail/CVE-2026-155833) | High | 8.6 | NocoBase @nocobase/plugin-collection-fdw 2.0.3 through 2.2.64 contains a code execution vulnerability in the databaseSe… |
| 2026-12-23 21:18:41 | [CVE-2026-156869](https://nvd.nist.gov/vuln/detail/CVE-2026-156869) | High | 8.4 | Chainguard melange through version 0.59.0 allows an attacker to execute arbitrary commands on the host when a user or a… |
| 2026-12-23 21:18:41 | [CVE-2026-156983](https://nvd.nist.gov/vuln/detail/CVE-2026-156983) |  |  | Lemonldap::NG::Common versions from 2.0.0 before 2.16.11, from 2.17.0 before 2.21.7, from 2.22.0 before 2.24.0 for Perl… |
| 2026-12-23 21:18:41 | [CVE-2026-158188](https://nvd.nist.gov/vuln/detail/CVE-2026-158188) | High | 7.6 | Improper Authentication and issuer confusion vulnerability in the Generic Toolbox Auth provider (internal/auth/generic,… |
| 2026-12-23 21:18:42 | [CVE-2026-158226](https://nvd.nist.gov/vuln/detail/CVE-2026-158226) | High | 8.6 | Authentication Bypass by Spoofing and Reliance on Untrusted Inputs in Envoy ext_authz and ext_proc policy enforcement p… |
| 2026-12-23 21:18:42 | [CVE-2026-158227](https://nvd.nist.gov/vuln/detail/CVE-2026-158227) | High | 7.6 | Interpretation Conflict in InspectJSONRPCMCPBody (api/mcp.go) in Google Agent Mesh (github.com/google/agentmesh) versio… |
| 2026-12-23 21:18:42 | [CVE-2026-158228](https://nvd.nist.gov/vuln/detail/CVE-2026-158228) | High | 7.1 | Missing Authentication for Critical Function and Insufficiently Protected Credentials in the agentmesh-node sidecar in… |
| 2026-12-23 21:18:42 | [CVE-2026-158229](https://nvd.nist.gov/vuln/detail/CVE-2026-158229) | High | 8.6 | Incorrect Authorization in the control plane POST /sts/token handler (HandleSTSToken and resolveEgressAudience in inter… |
| 2026-12-23 21:18:42 | [CVE-2026-158230](https://nvd.nist.gov/vuln/detail/CVE-2026-158230) | High | 7.6 | Not Failing Securely ('Failing Open') in the control plane POST /sts/token handler (HandleSTSToken and resolveEgressAud… |
| 2026-12-23 21:18:42 | [CVE-2026-158231](https://nvd.nist.gov/vuln/detail/CVE-2026-158231) | High | 7.5 | In libjxl versions 0.7.0 through 0.12.0 (fixed in 0.13.0), per-frame and per-decode output buffers, callbacks, and JPEG… |
| 2026-12-23 21:18:42 | [CVE-2026-158636](https://nvd.nist.gov/vuln/detail/CVE-2026-158636) | Medium | 5.5 | A security vulnerability has been detected in whcmark laravel-angular-cms up to f19d4c3732c4557c84400ef4b5ec6ed17435926… |
| 2026-12-23 21:18:43 | [CVE-2026-158637](https://nvd.nist.gov/vuln/detail/CVE-2026-158637) | Low | 2.0 | A vulnerability was detected in Xorux LPAR2RRD up to 8.07. This issue affects some unknown processing of the file /lpar… |
| 2026-12-23 21:18:43 | [CVE-2026-158638](https://nvd.nist.gov/vuln/detail/CVE-2026-158638) | Low | 2.1 | A flaw has been found in agno-agi agno up to 3.3.5. Impacted is the function Toolkit.register of the file libs/agno/agn… |
| 2026-12-23 21:18:43 | [CVE-2026-159030](https://nvd.nist.gov/vuln/detail/CVE-2026-159030) | Medium | 6.9 | An integer overflow in H5P__dcrt_layout_dec() in src/H5Pdcpl.c in HDF5 1.10.0 through 2.3.0 lets an attacker cause a he… |
| 2026-12-23 21:18:43 | [CVE-2026-159040](https://nvd.nist.gov/vuln/detail/CVE-2026-159040) | Medium | 6.8 | A divide-by-zero and integer underflow in the H5B2__hdr_init() function in src/H5B2hdr.c in HDF5 through 2.3.0 allows a… |
| 2026-12-23 21:18:44 | [CVE-2026-159041](https://nvd.nist.gov/vuln/detail/CVE-2026-159041) | High | 8.5 | An out-of-bounds read and write in the version 2 B-tree node cache callbacks H5B2__cache_leaf_verify_chksum(), H5B2__ca… |
| 2026-12-23 21:18:44 | [CVE-2026-159042](https://nvd.nist.gov/vuln/detail/CVE-2026-159042) | High | 8.5 | A heap buffer overflow in H5G__dense_build_table() in src/H5Gdense.c and H5A__dense_build_table() in src/H5Aint.c in HD… |
| 2026-12-23 21:18:44 | [CVE-2026-159043](https://nvd.nist.gov/vuln/detail/CVE-2026-159043) | Medium | 6.7 | H5HG__cache_heap_deserialize (src/H5HGcache.c) in the HDF5 library through 2.3.0 has a loop whose exit condition can be… |
| 2026-12-23 21:18:44 | [CVE-2026-159044](https://nvd.nist.gov/vuln/detail/CVE-2026-159044) | Medium | 6.8 | The HDF5 library through 2.3.0 has several metadata-cache deserialization callbacks that decode file-supplied counts, s… |
| 2026-12-23 21:18:44 | [CVE-2026-159080](https://nvd.nist.gov/vuln/detail/CVE-2026-159080) | Medium | 4.8 | In Mongoose before 9.13.5, own __proto__ keys in query and aggregate options inject inherited options. This can bypass… |
| 2026-12-23 21:18:44 | [CVE-2026-46422](https://nvd.nist.gov/vuln/detail/CVE-2026-46422) | High | 7.3 | Formcreator is a GLPI plugin that facilitates creation of custom forms and tickets. In versions 2.9.0 up to but not inc… |
| 2026-12-23 21:18:45 | [CVE-2026-61796](https://nvd.nist.gov/vuln/detail/CVE-2026-61796) | High | 7.3 | In versions 1.5.0 through 1.5.2, the GLPI Oauthimap plugin renders a stored OAuth authorization email field without HTM… |
| 2026-12-23 21:18:45 | [CVE-2026-80100](https://nvd.nist.gov/vuln/detail/CVE-2026-80100) | Medium | 6.4 | IBM Power Systems Firmware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, FW1060.00 through FW1060.82, and F… |
| 2026-12-23 21:18:46 | [CVE-2026-80111](https://nvd.nist.gov/vuln/detail/CVE-2026-80111) | Medium | 4.2 | IBM Power Systems Firmware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, FW1060.00 through FW1060.82, and F… |
| 2026-12-23 21:18:46 | [CVE-2026-93392](https://nvd.nist.gov/vuln/detail/CVE-2026-93392) |  |  | An unauthenticated attacker can cause excessive memory allocation via excessive Openwire frame size encodings prior to… |
| 2026-12-23 21:18:46 | [CVE-2026-96397](https://nvd.nist.gov/vuln/detail/CVE-2026-96397) |  |  | Artemis embeds an unescaped, attacker-controlled MQTT client ID into an internal filter selector allowing a low-privile… |
| 2026-12-23 21:18:46 | [CVE-2026-96811](https://nvd.nist.gov/vuln/detail/CVE-2026-96811) |  |  | An authenticated MQTT client lacking CONSUME permission can delete another client's existing subscription queue, and al… |
| 2026-12-23 21:18:46 | [CVE-2026-97153](https://nvd.nist.gov/vuln/detail/CVE-2026-97153) |  |  | The STOMP frame decoder is subject to denial-of-service attacks from an unauthenticated remote attacker. Attacks can ta… |
| 2026-12-23 21:18:46 | [CVE-2026-97684](https://nvd.nist.gov/vuln/detail/CVE-2026-97684) |  |  | When a broker has automatic address creation enabled (the default) it is supposed to require the createAddress permissi… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
