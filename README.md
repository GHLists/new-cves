# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 18:20 UTC

New CVEs published between 2026-12-14 17:20 UTC and 2026-12-14 18:20 UTC.

[Full CSV](data/new-cves-2026-12-14T18-20-31-333152Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 18:19:39 | [CVE-2026-115487](https://nvd.nist.gov/vuln/detail/CVE-2026-115487) | Critical | 9.5 | Missing authentication for critical function in Google MCP Toolbox (genai-toolbox) versions 0.26.0 through 1.14.0 allow… |
| 2026-12-14 18:19:40 | [CVE-2026-118849](https://nvd.nist.gov/vuln/detail/CVE-2026-118849) | High | 8.4 | Dell Inventory Collector Client, versions prior to 15.0.3, contains a Stack-based Buffer Overflow vulnerability. An una… |
| 2026-12-14 18:19:40 | [CVE-2026-118850](https://nvd.nist.gov/vuln/detail/CVE-2026-118850) | Medium | 4.4 | Dell Inventory Collector Client, versions prior to 15.0.3, contains a Use of Externally Controlled Format String vulner… |
| 2026-12-14 18:19:40 | [CVE-2026-118851](https://nvd.nist.gov/vuln/detail/CVE-2026-118851) | Medium | 6.7 | Dell Inventory Collector Client, versions prior to 15.0.3, contains a Stack-based Buffer Overflow vulnerability. An una… |
| 2026-12-14 18:19:40 | [CVE-2026-118852](https://nvd.nist.gov/vuln/detail/CVE-2026-118852) | Medium | 4.4 | Dell Inventory Collector Client, versions prior to 15.0.3, contains a Stack-based Buffer Overflow vulnerability. A high… |
| 2026-12-14 18:19:40 | [CVE-2026-118853](https://nvd.nist.gov/vuln/detail/CVE-2026-118853) | Medium | 4.4 | Dell Inventory Collector Client, versions prior to 15.0.3, contains an Improper Null Termination vulnerability. A low p… |
| 2026-12-14 18:19:40 | [CVE-2026-118854](https://nvd.nist.gov/vuln/detail/CVE-2026-118854) | Medium | 6.7 | Dell Inventory Collector Client, versions prior to 15.0.3, contains an Out-of-bounds Write vulnerability. A high privil… |
| 2026-12-14 18:19:42 | [CVE-2026-123726](https://nvd.nist.gov/vuln/detail/CVE-2026-123726) | Medium | 5.3 | Missing origin validation in WebSockets in the /websocket/ endpoint in Posit Shiny for Python allows a remote unauthent… |
| 2026-12-14 18:19:42 | [CVE-2026-123727](https://nvd.nist.gov/vuln/detail/CVE-2026-123727) | Medium | 5.3 | Origin validation error in the SockJS WebSocket and HTTP fallback transports in Posit Shiny Server allows a remote unau… |
| 2026-12-14 18:19:43 | [CVE-2026-126021](https://nvd.nist.gov/vuln/detail/CVE-2026-126021) |  |  | SGLang's RIFE interpolator currently runs torch.load with weights_only=False, enabling a malicious checkpoint serialize… |
| 2026-12-14 18:19:44 | [CVE-2026-126698](https://nvd.nist.gov/vuln/detail/CVE-2026-126698) |  |  | GearUps HyperV Router firmware contains a command injection vulnerability within the site-survey handler function, whic… |
| 2026-12-14 18:19:44 | [CVE-2026-130604](https://nvd.nist.gov/vuln/detail/CVE-2026-130604) | Medium | 6.5 | In Progress ShareFile Storage Zones Controller v5.12.7 and below, improper validation of a client-supplied value used t… |
| 2026-12-14 18:19:45 | [CVE-2026-130605](https://nvd.nist.gov/vuln/detail/CVE-2026-130605) | High | 7.3 | In Progress ShareFile Storage Zones Controller v5.12.7 and below, the internal queue service relies on the network orig… |
| 2026-12-14 18:19:45 | [CVE-2026-130606](https://nvd.nist.gov/vuln/detail/CVE-2026-130606) | High | 7.7 | In Progress ShareFile Storage Zones Controller v5.12.7 and below, the file copy service does not sufficiently validate… |
| 2026-12-14 18:19:45 | [CVE-2026-130607](https://nvd.nist.gov/vuln/detail/CVE-2026-130607) | High | 7.2 | In Progress ShareFile Storage Zones Controller v5.12.7 and below, insufficient validation of storage location paths and… |
| 2026-12-14 18:19:46 | [CVE-2026-133833](https://nvd.nist.gov/vuln/detail/CVE-2026-133833) | Critical | 9.1 | In Progress ShareFile Storage Zones Controller v6.0.0 through v6.0.3, insufficient verification of the authenticity of… |
| 2026-12-14 18:19:46 | [CVE-2026-133834](https://nvd.nist.gov/vuln/detail/CVE-2026-133834) | Medium | 5.0 | In Progress ShareFile Storage Zones Controller v6.0.0 through v6.0.3, the WOPI service does not sufficiently validate d… |
| 2026-12-14 18:19:46 | [CVE-2026-133859](https://nvd.nist.gov/vuln/detail/CVE-2026-133859) |  |  | In `ext/oj/intern.c`, `oj_class_intern()` acquires `class_hash.mutex` and then calls `resolve_classpath()`, which calls… |
| 2026-12-14 18:19:48 | [CVE-2026-137155](https://nvd.nist.gov/vuln/detail/CVE-2026-137155) | Low | 2.1 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the `faces.j… |
| 2026-12-14 18:19:48 | [CVE-2026-137659](https://nvd.nist.gov/vuln/detail/CVE-2026-137659) |  |  | The fix for CVE-2026-40961 in Apache Airflow was incomplete. is_safe_url, which checks the post-login redirect target,… |
| 2026-12-14 18:19:48 | [CVE-2026-140076](https://nvd.nist.gov/vuln/detail/CVE-2026-140076) |  |  | EVGA Precision X1 version 1.3.7.0 kernel driver (driver-x64.sys) exposes IOCTL 0x80006414 that allows local users to re… |
| 2026-12-14 18:19:49 | [CVE-2026-140077](https://nvd.nist.gov/vuln/detail/CVE-2026-140077) |  |  | EVGA Precision X1 version 1.3.7.0 kernel driver (driver-x64.sys) exposes IOCTL 0x80006410 that allows local users to ex… |
| 2026-12-14 18:19:49 | [CVE-2026-140078](https://nvd.nist.gov/vuln/detail/CVE-2026-140078) |  |  | EVGA Precision X1 version 1.3.7.0 kernel driver (driver-x64.sys) exposes IOCTLs 0x80006404 and 0x80006408 that allow lo… |
| 2026-12-14 18:19:49 | [CVE-2026-140079](https://nvd.nist.gov/vuln/detail/CVE-2026-140079) |  |  | EVGA Precision X1 version 1.3.7.0 kernel driver (driver-x64.sys) exposes IOCTL 0x8000640C that allows local users to ex… |
| 2026-12-14 18:19:49 | [CVE-2026-140080](https://nvd.nist.gov/vuln/detail/CVE-2026-140080) |  |  | EVGA Precision X1 version 1.3.7.0 kernel driver (driver-x64.sys) exposes IOCTL 0x80006418 that allows local users to wr… |
| 2026-12-14 18:19:49 | [CVE-2026-140081](https://nvd.nist.gov/vuln/detail/CVE-2026-140081) |  |  | EVGA Precision X1 version 1.3.7.0 kernel driver (driver-x64.sys) exposes IOCTLs 0x8000641C and 0x80006420 that allow lo… |
| 2026-12-14 18:19:49 | [CVE-2026-141129](https://nvd.nist.gov/vuln/detail/CVE-2026-141129) | Low | 2.1 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the text of… |
| 2026-12-14 18:19:52 | [CVE-2026-145352](https://nvd.nist.gov/vuln/detail/CVE-2026-145352) | Medium | 6.1 | A symbolic link following vulnerability was found in the post-installation scriptlet of the Red Hat Grafana package. Th… |
| 2026-12-14 18:19:54 | [CVE-2026-146455](https://nvd.nist.gov/vuln/detail/CVE-2026-146455) | Low | 2.1 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, several valu… |
| 2026-12-14 18:19:54 | [CVE-2026-146459](https://nvd.nist.gov/vuln/detail/CVE-2026-146459) | Low | 2.1 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, text written… |
| 2026-12-14 18:19:54 | [CVE-2026-147453](https://nvd.nist.gov/vuln/detail/CVE-2026-147453) | Critical | 9.2 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the Facelets… |
| 2026-12-14 18:19:55 | [CVE-2026-148625](https://nvd.nist.gov/vuln/detail/CVE-2026-148625) | High | 7.5 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the secret k… |
| 2026-12-14 18:20:00 | [CVE-2026-149520](https://nvd.nist.gov/vuln/detail/CVE-2026-149520) | Medium | 6.7 | Cleartext storage of sensitive information in memory in the credential handling component of Sharegate Migrate 26.7.1 a… |
| 2026-12-14 18:20:02 | [CVE-2026-150220](https://nvd.nist.gov/vuln/detail/CVE-2026-150220) | High | 7.7 | Pathway versions 0.17.0 through 0.34.0 contain an insecure deserialization vulnerability in its input connectors that u… |
| 2026-12-14 18:20:02 | [CVE-2026-150221](https://nvd.nist.gov/vuln/detail/CVE-2026-150221) | High | 7.5 | Shinobi before commit 4cca04c contains a path traversal vulnerability in the child node file relay that allows an attac… |
| 2026-12-14 18:20:02 | [CVE-2026-150222](https://nvd.nist.gov/vuln/detail/CVE-2026-150222) | Medium | 5.3 | Kavita through 0.9.1.4 contains a missing authorization vulnerability in the reader bookmark endpoints that allows auth… |
| 2026-12-14 18:20:02 | [CVE-2026-150223](https://nvd.nist.gov/vuln/detail/CVE-2026-150223) | High | 8.5 | Invoice Ninja 5.12.52 through 5.14.1 contains a password reset poisoning vulnerability that allows unauthenticated atta… |
| 2026-12-14 18:20:03 | [CVE-2026-150272](https://nvd.nist.gov/vuln/detail/CVE-2026-150272) | High | 7.3 | Missing authentication for a critical function in the AWS-ApplyChefRecipes document in AWS Systems Manager with Chef Cl… |
| 2026-12-14 18:20:06 | [CVE-2026-151128](https://nvd.nist.gov/vuln/detail/CVE-2026-151128) |  |  | Module::Load versions before 0.40 for Perl allow code injection through the package, module and import names passed to… |
| 2026-12-14 18:20:06 | [CVE-2026-151129](https://nvd.nist.gov/vuln/detail/CVE-2026-151129) |  |  | Module::Load versions from 0.22 before 0.40 for Perl allow files outside of @INC to be loaded via module names with rep… |
| 2026-12-14 18:20:07 | [CVE-2026-151162](https://nvd.nist.gov/vuln/detail/CVE-2026-151162) | Medium | 5.5 | A vulnerability was identified in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. Affected by thi… |
| 2026-12-14 18:20:07 | [CVE-2026-151163](https://nvd.nist.gov/vuln/detail/CVE-2026-151163) | Medium | 5.5 | A security flaw has been discovered in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a04929… |
| 2026-12-14 18:20:07 | [CVE-2026-151164](https://nvd.nist.gov/vuln/detail/CVE-2026-151164) | Medium | 5.5 | A weakness has been identified in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. Th… |
| 2026-12-14 18:20:08 | [CVE-2026-151165](https://nvd.nist.gov/vuln/detail/CVE-2026-151165) | Medium | 5.5 | A security vulnerability has been detected in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de9… |
| 2026-12-14 18:20:08 | [CVE-2026-151166](https://nvd.nist.gov/vuln/detail/CVE-2026-151166) | Medium | 5.5 | A vulnerability was detected in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. This… |
| 2026-12-14 18:20:08 | [CVE-2026-151167](https://nvd.nist.gov/vuln/detail/CVE-2026-151167) | Low | 2.1 | A flaw has been found in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. Impacted is… |
| 2026-12-14 18:20:08 | [CVE-2026-151168](https://nvd.nist.gov/vuln/detail/CVE-2026-151168) | Medium | 5.5 | A vulnerability has been found in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. Th… |
| 2026-12-14 18:20:09 | [CVE-2026-151169](https://nvd.nist.gov/vuln/detail/CVE-2026-151169) | Low | 2.1 | A vulnerability was found in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. The imp… |
| 2026-12-14 18:20:09 | [CVE-2026-151170](https://nvd.nist.gov/vuln/detail/CVE-2026-151170) | Low | 2.1 | A vulnerability was determined in vanna-ai vanna up to 2.0.2. This affects the function ToolRegistry/RunSqlTool of the… |
| 2026-12-14 18:20:09 | [CVE-2026-151171](https://nvd.nist.gov/vuln/detail/CVE-2026-151171) | Low | 2.1 | A vulnerability was identified in vanna-ai vanna up to 2.0.2. This impacts the function search_similar_usage of the fil… |
| 2026-12-14 18:20:09 | [CVE-2026-151172](https://nvd.nist.gov/vuln/detail/CVE-2026-151172) | Medium | 5.5 | A security flaw has been discovered in oretnom23 php-travel-agency-system up to 4e28b8f84d72420373dd15c3ae32900beb7e063… |
| 2026-12-14 18:20:10 | [CVE-2026-151238](https://nvd.nist.gov/vuln/detail/CVE-2026-151238) | Low | 2.1 | A weakness has been identified in vanna-ai vanna up to 2.0.2. Affected by this issue is the function delete_by_id of th… |
| 2026-12-14 18:20:13 | [CVE-2026-151626](https://nvd.nist.gov/vuln/detail/CVE-2026-151626) | High | 8.7 | XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be ins… |
| 2026-12-14 18:20:14 | [CVE-2026-151681](https://nvd.nist.gov/vuln/detail/CVE-2026-151681) | Critical | 9.9 | Source review identified potential unauthorized operator installation in Automation Portal Operator. A tenant-created p… |
| 2026-12-14 18:20:14 | [CVE-2026-151682](https://nvd.nist.gov/vuln/detail/CVE-2026-151682) | Critical | 9.1 | Source review identified potential custom-host authorization bypass in Automation Orchestrator Operator. A tenant-contr… |
| 2026-12-14 18:20:14 | [CVE-2026-151688](https://nvd.nist.gov/vuln/detail/CVE-2026-151688) | High | 7.6 | Type confusion between a scalar string and an array in S2OPC index range write service allows an authorized client to c… |
| 2026-12-14 18:20:14 | [CVE-2026-151693](https://nvd.nist.gov/vuln/detail/CVE-2026-151693) |  |  | A potential privilege-escalation flaw was identified in the Kiali Operator when namespaced Kiali custom resources are w… |
| 2026-12-14 18:20:15 | [CVE-2026-48003](https://nvd.nist.gov/vuln/detail/CVE-2026-48003) | Medium | 5.3 | An out-of-bounds read was found in QEMU's VNC server. The vnc_update_freq function uses incorrect loop bounds when iter… |
| 2026-12-14 18:20:16 | [CVE-2026-48004](https://nvd.nist.gov/vuln/detail/CVE-2026-48004) | Medium | 6.4 | A use-after-free was found in QEMU's virtio-9p (VirtFS) implementation. The v9fs_co_readdir_many function dispatches di… |
| 2026-12-14 18:20:16 | [CVE-2026-48915](https://nvd.nist.gov/vuln/detail/CVE-2026-48915) | Medium | 6.1 | A heap buffer overflow was found in QEMU's UEFI variable JSON import. The parse_hexstr function does not reject odd-len… |
| 2026-12-14 18:20:16 | [CVE-2026-50624](https://nvd.nist.gov/vuln/detail/CVE-2026-50624) | Medium | 5.3 | A use-after-free was found in QEMU's virtio-rng frontend. When a virtio-rng device is hot-unplugged while a backend req… |
| 2026-12-14 18:20:16 | [CVE-2026-50625](https://nvd.nist.gov/vuln/detail/CVE-2026-50625) | Medium | 5.3 | A use-after-free was found in QEMU's virtio-crypto frontend. When a virtio-crypto device with a throttled backend is ho… |
| 2026-12-14 18:20:17 | [CVE-2026-50626](https://nvd.nist.gov/vuln/detail/CVE-2026-50626) | Medium | 6.4 | A heap buffer overflow was found in QEMU's common virtio layer. The virtio_queue_set_num function accepts guest-supplie… |
| 2026-12-14 18:20:17 | [CVE-2026-76643](https://nvd.nist.gov/vuln/detail/CVE-2026-76643) | Medium | 6.0 | Leantime prior to 3.10.2 contains an authorization bypass vulnerability in the file download endpoint that allows authe… |
| 2026-12-14 18:20:17 | [CVE-2026-77213](https://nvd.nist.gov/vuln/detail/CVE-2026-77213) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-14 18:20:17 | [CVE-2026-82173](https://nvd.nist.gov/vuln/detail/CVE-2026-82173) | Medium | 6.1 | Dell Inventory Collector Client, versions prior to 15.0.3, contains an XML Injection (aka Blind XPath Injection) vulner… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
