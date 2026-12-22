# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 13:19 UTC

New CVEs published between 2026-12-22 12:18 UTC and 2026-12-22 13:19 UTC.

[Full CSV](data/new-cves-2026-12-22T13-19-25-722954Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 12:19:16 | [CVE-2025-71487](https://nvd.nist.gov/vuln/detail/CVE-2025-71487) | High | 8.7 | Qicosmos iguana before 1.2.0 contains an out-of-bounds read vulnerability in can_follow_number() and is_numeric() cause… |
| 2026-12-22 12:19:17 | [CVE-2025-71504](https://nvd.nist.gov/vuln/detail/CVE-2025-71504) | High | 8.7 | Qicosmos iguana before 1.2.0 contains a buffer under-read vulnerability in yaml_skip_till() in iguana/yaml_util.hpp tha… |
| 2026-12-22 12:19:17 | [CVE-2025-71505](https://nvd.nist.gov/vuln/detail/CVE-2025-71505) | High | 8.7 | iguana before 1.2.0 contains an out-of-bounds read vulnerability in parse_escape_str() and yaml_parse_value() in iguana… |
| 2026-12-22 12:19:18 | [CVE-2026-107233](https://nvd.nist.gov/vuln/detail/CVE-2026-107233) |  |  | Improper Input Validation vulnerability in Apache Mynewt mcumgr device management subsystem. The CBOR attribute decoder… |
| 2026-12-22 12:19:18 | [CVE-2026-107234](https://nvd.nist.gov/vuln/detail/CVE-2026-107234) |  |  | Improper Input Validation vulnerability in Apache Mynewt OIC (CoAP) implementation. The CoAP option parser did not vali… |
| 2026-12-22 12:19:18 | [CVE-2026-107235](https://nvd.nist.gov/vuln/detail/CVE-2026-107235) |  |  | Stack-based Buffer Overflow vulnerability in Apache Mynewt configuration subsystem. The configuration name parser did n… |
| 2026-12-22 12:19:18 | [CVE-2026-107749](https://nvd.nist.gov/vuln/detail/CVE-2026-107749) |  |  | Reachable Assertion vulnerability in Apache NimBLE controller when synchronizing to periodic advertising. The controlle… |
| 2026-12-22 12:19:18 | [CVE-2026-107760](https://nvd.nist.gov/vuln/detail/CVE-2026-107760) |  |  | Out-of-bounds Read vulnerability in Apache NimBLE controller when processing received extended advertising PDUs. The co… |
| 2026-12-22 12:19:18 | [CVE-2026-11599](https://nvd.nist.gov/vuln/detail/CVE-2026-11599) | Critical | 9.9 | A flaw was found in the Red Hat OpenShift AI (RHOAI) odh-model-controller. This controller processes a URL annotation f… |
| 2026-12-22 12:19:19 | [CVE-2026-125413](https://nvd.nist.gov/vuln/detail/CVE-2026-125413) |  |  | Out-of-bounds Read vulnerability in Apache Mynewt lwIP socket adaptation layer (lwip_mn). The TCP and UDP receive handl… |
| 2026-12-22 12:19:19 | [CVE-2026-125416](https://nvd.nist.gov/vuln/detail/CVE-2026-125416) |  |  | Improper Input Validation vulnerability in Apache NimBLE host L2CAP credit based channels. The host did not validate ch… |
| 2026-12-22 12:19:19 | [CVE-2026-125417](https://nvd.nist.gov/vuln/detail/CVE-2026-125417) |  |  | Improper Authentication vulnerability in Apache NimBLE host security manager. When initiating LE legacy pairing with pa… |
| 2026-12-22 12:19:19 | [CVE-2026-125420](https://nvd.nist.gov/vuln/detail/CVE-2026-125420) |  |  | Out-of-bounds Read vulnerability in Apache NimBLE host advertising data parser. An advertising data field with zero len… |
| 2026-12-22 12:19:19 | [CVE-2026-125421](https://nvd.nist.gov/vuln/detail/CVE-2026-125421) |  |  | Missing Release of Memory after Effective Lifetime vulnerability in Apache NimBLE host ATT server. The host leaked a bu… |
| 2026-12-22 12:19:19 | [CVE-2026-125422](https://nvd.nist.gov/vuln/detail/CVE-2026-125422) |  |  | Use After Free vulnerability in Apache NimBLE host Enhanced ATT (EATT). The host freed the EATT bearer context while ev… |
| 2026-12-22 12:19:19 | [CVE-2026-125425](https://nvd.nist.gov/vuln/detail/CVE-2026-125425) |  |  | Improper Input Validation vulnerability in Apache NimBLE Bluetooth Mesh provisioning. The Total Length field of a recei… |
| 2026-12-22 12:19:20 | [CVE-2026-125426](https://nvd.nist.gov/vuln/detail/CVE-2026-125426) |  |  | Improper Input Validation vulnerability in Apache Mynewt TinyUSB mass storage drivers (msc_flash and msc_fat_view). The… |
| 2026-12-22 12:19:20 | [CVE-2026-125427](https://nvd.nist.gov/vuln/detail/CVE-2026-125427) |  |  | Stack-based Buffer Overflow vulnerability in Apache Mynewt JSON decoder (encoding/json). The decoder checked the length… |
| 2026-12-22 12:19:20 | [CVE-2026-125428](https://nvd.nist.gov/vuln/detail/CVE-2026-125428) |  |  | Improper Input Validation vulnerability in Apache NimBLE LE Audio broadcast sink and Broadcast Audio Scan Service (BASS… |
| 2026-12-22 12:19:20 | [CVE-2026-151692](https://nvd.nist.gov/vuln/detail/CVE-2026-151692) |  |  | Improper Input Validation vulnerability in Apache NimBLE controller in the central role. The controller answered an LL_… |
| 2026-12-22 12:19:20 | [CVE-2026-154708](https://nvd.nist.gov/vuln/detail/CVE-2026-154708) | Medium | 6.9 | Joomla Extension - kubik-rubik.de - Authorization bypass allows unauthenticated modification of arbitrary guestbook ent… |
| 2026-12-22 12:19:20 | [CVE-2026-154709](https://nvd.nist.gov/vuln/detail/CVE-2026-154709) | Medium | 6.9 | Joomla Extension - kubik-rubik.de - Missing authorization in entry form discloses unpublished entries and hidden email… |
| 2026-12-22 12:19:20 | [CVE-2026-154710](https://nvd.nist.gov/vuln/detail/CVE-2026-154710) | Medium | 5.1 | Joomla Extension - kubik-rubik.de - CSRF in frontend moderation tasks in EBR - Easybook Reloaded extension 6.1.0.0-6.1.… |
| 2026-12-22 12:19:20 | [CVE-2026-154711](https://nvd.nist.gov/vuln/detail/CVE-2026-154711) | Medium | 6.9 | Joomla Extension - kubik-rubik.de - Denial of service via malformed email BBCode in EBR - Easybook Reloaded extension 6… |
| 2026-12-22 12:19:20 | [CVE-2026-154712](https://nvd.nist.gov/vuln/detail/CVE-2026-154712) | High | 8.3 | Joomla Extension - kubik-rubik.de - Path traversal in image deletion allows unauthenticated file deletion in EBR - Easy… |
| 2026-12-22 12:19:21 | [CVE-2026-156352](https://nvd.nist.gov/vuln/detail/CVE-2026-156352) | Medium | 5.5 | A security vulnerability has been detected in sgl-project SGLang up to 1.0.0. Affected by this vulnerability is the fun… |
| 2026-12-22 12:19:21 | [CVE-2026-156840](https://nvd.nist.gov/vuln/detail/CVE-2026-156840) | Low | 2.9 | A vulnerability was identified in CardForest key-path up to 0.3.2. Affected is the function compiledGetValueFromFn of t… |
| 2026-12-22 12:19:22 | [CVE-2026-156841](https://nvd.nist.gov/vuln/detail/CVE-2026-156841) | Medium | 5.5 | A security flaw has been discovered in Setiawan007 Sistem Informasi Keuangan up to 7af88dc6eabcef587d7a5bc9bd68e1a349f2… |
| 2026-12-22 12:19:22 | [CVE-2026-156842](https://nvd.nist.gov/vuln/detail/CVE-2026-156842) | Medium | 5.5 | A weakness has been identified in XIV4M FastDrop 0.1.0. Affected by this issue is the function resolve_safe_path of the… |
| 2026-12-22 12:19:22 | [CVE-2026-156843](https://nvd.nist.gov/vuln/detail/CVE-2026-156843) | Low | 2.1 | A security vulnerability has been detected in pig-mesh Pig up to 4.2.0. This affects the function handleApiKeyToken of… |
| 2026-12-22 12:19:22 | [CVE-2026-157183](https://nvd.nist.gov/vuln/detail/CVE-2026-157183) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in POSIMYTH Innovations Nex… |
| 2026-12-22 12:19:23 | [CVE-2026-157184](https://nvd.nist.gov/vuln/detail/CVE-2026-157184) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovati… |
| 2026-12-22 12:19:23 | [CVE-2026-157208](https://nvd.nist.gov/vuln/detail/CVE-2026-157208) | High | 7.8 | A flaw was found in ImageMagick. This issue is an incomplete fix for CVE-2026-116149. A prior remediation for a stack-b… |
| 2026-12-22 12:19:23 | [CVE-2026-157249](https://nvd.nist.gov/vuln/detail/CVE-2026-157249) | Medium | 6.8 | OpenPrinting libppd through 2.1.1 contains a divide-by-zero vulnerability in ppdCacheAssignPresets() that allows attack… |
| 2026-12-22 12:19:23 | [CVE-2026-157250](https://nvd.nist.gov/vuln/detail/CVE-2026-157250) | Medium | 6.8 | OpenPrinting libppd through 2.1.1 contains a stack-based buffer under-read vulnerability in ppdCacheCreateWithPPD() tha… |
| 2026-12-22 12:19:23 | [CVE-2026-157251](https://nvd.nist.gov/vuln/detail/CVE-2026-157251) | Critical | 9.3 | Hamlib before 4.7.0 contains a stack-based buffer overflow in rigctl_parse() that allows remote unauthenticated attacke… |
| 2026-12-22 12:19:24 | [CVE-2026-157252](https://nvd.nist.gov/vuln/detail/CVE-2026-157252) | Critical | 9.3 | Hamlib before 4.7.0 contains a stack-based buffer overflow vulnerability in rotctl_parse() that allows remote unauthent… |
| 2026-12-22 12:19:24 | [CVE-2026-157253](https://nvd.nist.gov/vuln/detail/CVE-2026-157253) | Critical | 9.3 | Hamlib before 4.7.0 contains a stack-based buffer overflow vulnerability in ampctl_parse() that allows remote unauthent… |
| 2026-12-22 12:19:24 | [CVE-2026-157254](https://nvd.nist.gov/vuln/detail/CVE-2026-157254) | Medium | 5.3 | Horusdemodlib before 0.6.0 contains an out-of-bounds read vulnerability in fsk_demod_core() in src/fsk.c that allows ne… |
| 2026-12-22 12:19:25 | [CVE-2026-157255](https://nvd.nist.gov/vuln/detail/CVE-2026-157255) | High | 8.7 | Iguana before 1.2.0 contains an infinite loop vulnerability in yaml_skip_till() that allows remote attackers to hang pa… |
| 2026-12-22 13:19:05 | [CVE-2026-121605](https://nvd.nist.gov/vuln/detail/CVE-2026-121605) | Low | 0.5 | Improper input validation in HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allows an unauthenticated at… |
| 2026-12-22 13:19:07 | [CVE-2026-125632](https://nvd.nist.gov/vuln/detail/CVE-2026-125632) | High | 7.5 | A **heap-based buffer over-read** vulnerability has been found in the _svcctl_QueryServiceStatusEx function in srv_svcc… |
| 2026-12-22 13:19:07 | [CVE-2026-132203](https://nvd.nist.gov/vuln/detail/CVE-2026-132203) | High | 7.8 | A flaw was found in QEMU's xHCI controller. A transfer completion write made by the controller itself — an MSI-X messag… |
| 2026-12-22 13:19:07 | [CVE-2026-137819](https://nvd.nist.gov/vuln/detail/CVE-2026-137819) | High | 7.5 | Missing authentication for critical function vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San.… |
| 2026-12-22 13:19:08 | [CVE-2026-137824](https://nvd.nist.gov/vuln/detail/CVE-2026-137824) | Medium | 5.3 | Server-Side request forgery (SSRF) vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş.… |
| 2026-12-22 13:19:08 | [CVE-2026-141361](https://nvd.nist.gov/vuln/detail/CVE-2026-141361) | Low | 3.1 | Improper scrubbing of sensitive data for design document function arguments in Apache CouchDB 3.5.3 and below on all pl… |
| 2026-12-22 13:19:08 | [CVE-2026-144214](https://nvd.nist.gov/vuln/detail/CVE-2026-144214) | High | 7.8 | A flaw was found in QEMU's e1000 network device. In PHY loopback mode a transmitted frame is received synchronously, an… |
| 2026-12-22 13:19:08 | [CVE-2026-144751](https://nvd.nist.gov/vuln/detail/CVE-2026-144751) | Medium | 4.8 | Sylius is vulnerable to Stored Cross-Site Scripting in the admin panel's taxon tree. A taxon name containing malicious… |
| 2026-12-22 13:19:09 | [CVE-2026-147182](https://nvd.nist.gov/vuln/detail/CVE-2026-147182) | Low | 1.9 | Unconditional use of config input in replicator in Apache CouchDB 3.5.3 and below on all platforms allows an authentica… |
| 2026-12-22 13:19:09 | [CVE-2026-147194](https://nvd.nist.gov/vuln/detail/CVE-2026-147194) | Low | 0.6 | Improper authorization check in the _replicator database in Apache CouchDB 3.5.3 and below on all platforms allows an a… |
| 2026-12-22 13:19:09 | [CVE-2026-147195](https://nvd.nist.gov/vuln/detail/CVE-2026-147195) | High | 8.2 | Improper input validation in HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allows an unauthenticated at… |
| 2026-12-22 13:19:10 | [CVE-2026-147196](https://nvd.nist.gov/vuln/detail/CVE-2026-147196) | Low | 1.8 | Improper input validation in HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allows an authenticated atta… |
| 2026-12-22 13:19:10 | [CVE-2026-147197](https://nvd.nist.gov/vuln/detail/CVE-2026-147197) | Low | 2.7 | Improper authorization in HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allows an unauthenticated attac… |
| 2026-12-22 13:19:10 | [CVE-2026-147198](https://nvd.nist.gov/vuln/detail/CVE-2026-147198) | Medium | 6.1 | Improper input validation in HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allows a server admin to iss… |
| 2026-12-22 13:19:10 | [CVE-2026-147205](https://nvd.nist.gov/vuln/detail/CVE-2026-147205) | Medium | 6.6 | Improper application of resource allocation limiting HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allo… |
| 2026-12-22 13:19:11 | [CVE-2026-148665](https://nvd.nist.gov/vuln/detail/CVE-2026-148665) | High | 7.8 | A flaw was found in QEMU's virtio-pci implementation. Virtio writes guest-chosen data to guest-chosen addresses as part… |
| 2026-12-22 13:19:11 | [CVE-2026-151211](https://nvd.nist.gov/vuln/detail/CVE-2026-151211) | High | 7.7 | Sylius MCP Server Plugin is vulnerable to Server-Side Request Forgery (SSRF) in its MCP endpoint. The plugin builds the… |
| 2026-12-22 13:19:11 | [CVE-2026-151212](https://nvd.nist.gov/vuln/detail/CVE-2026-151212) | Medium | 5.1 | Sylius Admin MCP Server Plugin is vulnerable to Stored Cross-Site Scripting in its administration panel. The plugin all… |
| 2026-12-22 13:19:11 | [CVE-2026-151213](https://nvd.nist.gov/vuln/detail/CVE-2026-151213) | High | 7.4 | Sylius Admin MCP Server Plugin is vulnerable to Open Redirect in its OAuth authorization flow. The public OAuth Dynamic… |
| 2026-12-22 13:19:11 | [CVE-2026-151214](https://nvd.nist.gov/vuln/detail/CVE-2026-151214) | Medium | 6.9 | Sylius Mollie Plugin is vulnerable to Authorization Bypass in its complete-payment shop route. It takes order's databas… |
| 2026-12-22 13:19:11 | [CVE-2026-151215](https://nvd.nist.gov/vuln/detail/CVE-2026-151215) | High | 7.7 | SyliusGridBundle is vulnerable to SQL injection in its Doctrine DBAL grid driver. The driver builds IN and NOT IN condi… |
| 2026-12-22 13:19:12 | [CVE-2026-154958](https://nvd.nist.gov/vuln/detail/CVE-2026-154958) | High | 7.0 | Missing signature verification of the crashpad_handler.exe helper executable in the TeamViewer Full Client and Host for… |
| 2026-12-22 13:19:12 | [CVE-2026-154959](https://nvd.nist.gov/vuln/detail/CVE-2026-154959) | High | 7.8 | Improper privilege management in the TeamViewer Remote, Tensor, and ONE Full Client and Host for Linux prior to version… |
| 2026-12-22 13:19:19 | [CVE-2026-156257](https://nvd.nist.gov/vuln/detail/CVE-2026-156257) | Medium | 5.5 | A vulnerability has been found in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c… |
| 2026-12-22 13:19:19 | [CVE-2026-156260](https://nvd.nist.gov/vuln/detail/CVE-2026-156260) | Medium | 5.5 | A vulnerability was identified in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c… |
| 2026-12-22 13:19:20 | [CVE-2026-156276](https://nvd.nist.gov/vuln/detail/CVE-2026-156276) | Low | 1.9 | A vulnerability was detected in modified eCommerce Shopsoftware up to 3.3.1. Affected by this issue is some unknown fun… |
| 2026-12-22 13:19:20 | [CVE-2026-156279](https://nvd.nist.gov/vuln/detail/CVE-2026-156279) | Low | 2.0 | A vulnerability was identified in Paymenter up to 1.6.1. The affected element is an unknown function of the file themes… |
| 2026-12-22 13:19:20 | [CVE-2026-156336](https://nvd.nist.gov/vuln/detail/CVE-2026-156336) | Medium | 5.5 | A vulnerability was detected in SourceCodester Basic Hotel Online Reservation System 1.0. The affected element is an un… |
| 2026-12-22 13:19:21 | [CVE-2026-156339](https://nvd.nist.gov/vuln/detail/CVE-2026-156339) | High | 8.5 | A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This impacts the function setIPv6LanCfg.set_DhcpSP… |
| 2026-12-22 13:19:21 | [CVE-2026-156342](https://nvd.nist.gov/vuln/detail/CVE-2026-156342) | Medium | 5.5 | A security flaw has been discovered in RT-Thread up to 5.3.0. Affected by this issue is the function _long_handle_secon… |
| 2026-12-22 13:19:21 | [CVE-2026-156345](https://nvd.nist.gov/vuln/detail/CVE-2026-156345) | Low | 1.9 | A vulnerability was detected in RT-Thread up to 5.3.0. This issue affects the function ptyfs_unregister_pts of the file… |
| 2026-12-22 13:19:21 | [CVE-2026-156348](https://nvd.nist.gov/vuln/detail/CVE-2026-156348) | Medium | 5.5 | A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The impacted element is the function setWiFiAclAdd… |
| 2026-12-22 13:19:22 | [CVE-2026-156351](https://nvd.nist.gov/vuln/detail/CVE-2026-156351) | Medium | 5.5 | A security flaw has been discovered in TOTOLINK X6000R 9.4.0cu.1360_B20241207. This affects the function setVpnAccountC… |
| 2026-12-22 13:19:22 | [CVE-2026-156354](https://nvd.nist.gov/vuln/detail/CVE-2026-156354) | Critical | 9.3 | A flaw has been found in D-Link DCS-933L 1.14.11. This affects the function landap_change_idpassword of the component l… |
| 2026-12-22 13:19:22 | [CVE-2026-156892](https://nvd.nist.gov/vuln/detail/CVE-2026-156892) | Medium | 5.5 | A vulnerability was detected in wontonee Bagisto-Stripe-Payment-Gateway up to 3.0.2. This affects the function Success… |
| 2026-12-22 13:19:23 | [CVE-2026-156893](https://nvd.nist.gov/vuln/detail/CVE-2026-156893) | Medium | 5.5 | A flaw has been found in Devbigkelly Bagisto-Stripe-Payment-Gateway 0.01/0.02. This impacts the function Success of the… |
| 2026-12-22 13:19:23 | [CVE-2026-156894](https://nvd.nist.gov/vuln/detail/CVE-2026-156894) | Low | 2.1 | A vulnerability has been found in macrozheng mall up to dcaa93b3150352e5044708d7211b5bed0af4509f. Affected is the funct… |
| 2026-12-22 13:19:23 | [CVE-2026-156896](https://nvd.nist.gov/vuln/detail/CVE-2026-156896) | Low | 2.1 | A vulnerability was found in usmannasir CyberPanel up to 3.0.22. Affected by this vulnerability is the function remoteT… |
| 2026-12-22 13:19:23 | [CVE-2026-157191](https://nvd.nist.gov/vuln/detail/CVE-2026-157191) | Medium | 4.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in StaxWP BuddyPress Builde… |
| 2026-12-22 13:19:24 | [CVE-2026-157256](https://nvd.nist.gov/vuln/detail/CVE-2026-157256) | High | 7.8 | A flaw was found in QEMU's virtio-gpu device. While the device processes a command, a privileged guest can point the co… |
| 2026-12-22 13:19:24 | [CVE-2026-3122](https://nvd.nist.gov/vuln/detail/CVE-2026-3122) | High | 8.1 | A flaw was found in odh-model-controller. This vulnerability allows a remote attacker to inject unexpected data into Ku… |
| 2026-12-22 13:19:24 | [CVE-2026-3123](https://nvd.nist.gov/vuln/detail/CVE-2026-3123) | High | 7.7 | A flaw was found in TrustyAI LMEvalJob. This vulnerability allows a user with standard edit permissions in any namespac… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
