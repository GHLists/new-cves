# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-16 18:20 UTC

New CVEs published between 2026-12-16 17:21 UTC and 2026-12-16 18:20 UTC.

[Full CSV](data/new-cves-2026-12-16T18-20-58-443795Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-16 18:18:39 | [CVE-2024-58412](https://nvd.nist.gov/vuln/detail/CVE-2024-58412) | Medium | 5.3 | Strapi 5.0.0 through 5.67.0 contains an incorrect authorization vulnerability in the Content Manager collection-types c… |
| 2026-12-16 18:18:41 | [CVE-2026-106168](https://nvd.nist.gov/vuln/detail/CVE-2026-106168) | High | 8.6 | A Confused Deputy vulnerability in the synchronization process of Google Cloud API Hub prior to 2026-09-23 allowed an a… |
| 2026-12-16 18:18:46 | [CVE-2026-123070](https://nvd.nist.gov/vuln/detail/CVE-2026-123070) | Medium | 5.3 | A flaw was found in QEMU's KVM Xen event channel emulation. xen_physdev_eoi_pirq() and xen_physdev_query_pirq() access… |
| 2026-12-16 18:18:51 | [CVE-2026-141962](https://nvd.nist.gov/vuln/detail/CVE-2026-141962) | Medium | 6.9 | Joomla Extension - nextendweb.com - Authenticated SQL injection in Joomla articles generator in Smart Slider 3 extensio… |
| 2026-12-16 18:18:51 | [CVE-2026-141969](https://nvd.nist.gov/vuln/detail/CVE-2026-141969) | High | 7.2 | Joomla Extension - phoca.cz - Authorisation bypass through user-controlled key (IDOR) in category view image actions in… |
| 2026-12-16 18:18:51 | [CVE-2026-141970](https://nvd.nist.gov/vuln/detail/CVE-2026-141970) | Medium | 5.1 | Joomla Extension - phoca.cz - CSRF in category view and User Control Panel actions in Phoca Gallery extension 4.0.0-6.1… |
| 2026-12-16 18:18:51 | [CVE-2026-144189](https://nvd.nist.gov/vuln/detail/CVE-2026-144189) | Medium | 6.3 | Joomla Extension - phoca.cz - Missing authorization in save order tasks of the User Control Panel in Phoca Gallery exte… |
| 2026-12-16 18:18:51 | [CVE-2026-144190](https://nvd.nist.gov/vuln/detail/CVE-2026-144190) | High | 7.1 | Joomla Extension - norrnext.com - Path Traversal in Quantum Manager extension 1.0.0-3.3.0 - The path filter of the file… |
| 2026-12-16 18:18:51 | [CVE-2026-146567](https://nvd.nist.gov/vuln/detail/CVE-2026-146567) | High | 7.8 | A flaw was found in SSSD. This flaw allows privilege escalation to root on host systems configured with the Microsoft E… |
| 2026-12-16 18:18:52 | [CVE-2026-149818](https://nvd.nist.gov/vuln/detail/CVE-2026-149818) | Critical | 9.2 | A use after free and an uncaught exception in the AsyncIO server (grpc.aio) of gRPC Python (grpcio) allow a remote atta… |
| 2026-12-16 18:18:52 | [CVE-2026-152348](https://nvd.nist.gov/vuln/detail/CVE-2026-152348) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Plugins360 Labs All-in-O… |
| 2026-12-16 18:18:52 | [CVE-2026-152349](https://nvd.nist.gov/vuln/detail/CVE-2026-152349) | Medium | 4.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in AyeCode Ltd GeoDirectory… |
| 2026-12-16 18:19:15 | [CVE-2026-154020](https://nvd.nist.gov/vuln/detail/CVE-2026-154020) | Medium | 5.5 | A flaw was found in the file-psd plugin in GIMP. When loading a crafted PSD, the quick-mask channel path can read and f… |
| 2026-12-16 18:19:16 | [CVE-2026-154138](https://nvd.nist.gov/vuln/detail/CVE-2026-154138) | Medium | 5.5 | A vulnerability was determined in WicklowWolf BookBounty up to 0.3.6. The affected element is the function build_file_p… |
| 2026-12-16 18:19:16 | [CVE-2026-154139](https://nvd.nist.gov/vuln/detail/CVE-2026-154139) | High | 8.6 | A vulnerability was identified in Tenda AC6 15.03.05.16. The impacted element is the function R7WebsSecurityHandler of… |
| 2026-12-16 18:19:16 | [CVE-2026-154140](https://nvd.nist.gov/vuln/detail/CVE-2026-154140) | High | 8.9 | A security flaw has been discovered in Tenda AC18 15.03.05.05. This affects the function formGetPortStatus of the file… |
| 2026-12-16 18:19:16 | [CVE-2026-154191](https://nvd.nist.gov/vuln/detail/CVE-2026-154191) | Medium | 5.9 | A flaw was found in cryptsetup. An attacker with write access to the raw Linux Unified Key Setup (LUKS2) header of a cl… |
| 2026-12-16 18:19:17 | [CVE-2026-154192](https://nvd.nist.gov/vuln/detail/CVE-2026-154192) | Medium | 5.6 | A flaw was found in cryptsetup. An attacker with direct write access to a closed Linux Unified Key Setup (LUKS2) disk h… |
| 2026-12-16 18:19:17 | [CVE-2026-154193](https://nvd.nist.gov/vuln/detail/CVE-2026-154193) | Medium | 4.8 | A flaw was found in cryptsetup. An attacker with write access to an unmounted encrypted volume header can insert a forg… |
| 2026-12-16 18:19:17 | [CVE-2026-154194](https://nvd.nist.gov/vuln/detail/CVE-2026-154194) | Medium | 4.4 | A flaw was found in cryptsetup. An unprivileged local user can exploit this issue by creating a shared kernel keyring w… |
| 2026-12-16 18:19:17 | [CVE-2026-154196](https://nvd.nist.gov/vuln/detail/CVE-2026-154196) | Medium | 5.1 | A flaw was found in cryptsetup. An unauthorized individual with read access to the underlying raw storage device can re… |
| 2026-12-16 18:19:17 | [CVE-2026-154198](https://nvd.nist.gov/vuln/detail/CVE-2026-154198) | Medium | 4.0 | A flaw was found in cryptsetup. An attacker with write access to a raw Linux Unified Key Setup (LUKS) header can tamper… |
| 2026-12-16 18:19:18 | [CVE-2026-154227](https://nvd.nist.gov/vuln/detail/CVE-2026-154227) | High | 8.5 | Source review identified potential unauthorized control of shared Kafka eventing infrastructure through KnativeKafka re… |
| 2026-12-16 18:19:18 | [CVE-2026-154236](https://nvd.nist.gov/vuln/detail/CVE-2026-154236) | Medium | 6.5 | A flaw was found in WebKitGTK. Opening local 'file:' documents or cross-origin 'blob:' popups can cause credentialed cr… |
| 2026-12-16 18:19:18 | [CVE-2026-154340](https://nvd.nist.gov/vuln/detail/CVE-2026-154340) | Low | 3.1 | In Allstar before 4.6, the Action policy could apply its rules in the wrong order, so a deny rule could be skipped. The… |
| 2026-12-16 18:19:18 | [CVE-2026-154345](https://nvd.nist.gov/vuln/detail/CVE-2026-154345) | Medium | 5.5 | In cosign 3.x before 3.1.6 and cosign 2.x before 2.6.6, attestations stored in the legacy format (an .att tag named aft… |
| 2026-12-16 18:19:18 | [CVE-2026-154347](https://nvd.nist.gov/vuln/detail/CVE-2026-154347) | High | 8.7 | fast-csv and @fast-csv/parse before 5.0.9 contain an inefficient algorithmic complexity vulnerability in CsvParserStrea… |
| 2026-12-16 18:19:19 | [CVE-2026-154348](https://nvd.nist.gov/vuln/detail/CVE-2026-154348) | Medium | 5.3 | blueprintUE Self-Hosted Edition 1.0.0 before 4.3.13 contains a stored CSS injection vulnerability in Pin.prototype.conv… |
| 2026-12-16 18:19:19 | [CVE-2026-154349](https://nvd.nist.gov/vuln/detail/CVE-2026-154349) | High | 7.0 | BookStack before 26.12.1 contains an incorrect authorization vulnerability in PermissionsUpdater::updateBookPermissions… |
| 2026-12-16 18:19:19 | [CVE-2026-154350](https://nvd.nist.gov/vuln/detail/CVE-2026-154350) | Medium | 6.9 | WWBN AVideo through 29.15.1 contains an improper restriction of excessive authentication attempts vulnerability in Cust… |
| 2026-12-16 18:19:19 | [CVE-2026-154351](https://nvd.nist.gov/vuln/detail/CVE-2026-154351) | High | 8.5 | nhwcodec through 0.3.7+5 contains a heap-based buffer overflow in decode_image() in decoder/nhw_decoder.c that allows a… |
| 2026-12-16 18:19:19 | [CVE-2026-154352](https://nvd.nist.gov/vuln/detail/CVE-2026-154352) | Medium | 4.8 | nhwcodec through 0.3.7+5 contains an out-of-bounds read vulnerability in parse_file() in decoder/nhw_decoder.c that fai… |
| 2026-12-16 18:19:20 | [CVE-2026-154353](https://nvd.nist.gov/vuln/detail/CVE-2026-154353) | High | 8.5 | xpopple through 3.04+git20260802 contains a heap-based buffer overflow in XPDFCore::updateTileData() that allows attack… |
| 2026-12-16 18:19:20 | [CVE-2026-154354](https://nvd.nist.gov/vuln/detail/CVE-2026-154354) | High | 8.5 | nomarch through 1.4 contains an out-of-bounds write vulnerability in readlzw.c that allows attackers to corrupt memory… |
| 2026-12-16 18:19:20 | [CVE-2026-154355](https://nvd.nist.gov/vuln/detail/CVE-2026-154355) | Medium | 6.9 | vLLM 0.34.0 through 0.35.0 contains an inefficient regular expression vulnerability in sanitize_message() that allows u… |
| 2026-12-16 18:19:20 | [CVE-2026-154356](https://nvd.nist.gov/vuln/detail/CVE-2026-154356) | Medium | 5.3 | Staatic - Static Site Generator 1.9.0 before 1.16.0 contains a missing authorization vulnerability in EnsureMigrated::m… |
| 2026-12-16 18:19:21 | [CVE-2026-154357](https://nvd.nist.gov/vuln/detail/CVE-2026-154357) | Medium | 6.9 | JeecgBoot before 3.9.6 contains a username enumeration vulnerability in the /sys/login and /sys/mLogin handlers that re… |
| 2026-12-16 18:19:21 | [CVE-2026-154358](https://nvd.nist.gov/vuln/detail/CVE-2026-154358) | Medium | 5.3 | Forgejo before 15.0.10 and 16.0.0 before 16.0.6 contains an information disclosure vulnerability in Release.LoadAttribu… |
| 2026-12-16 18:19:22 | [CVE-2026-154359](https://nvd.nist.gov/vuln/detail/CVE-2026-154359) | Medium | 5.3 | Bitcart before 0.11.2.0 contains a missing authentication vulnerability in two-factor management routes in api/views/us… |
| 2026-12-16 18:19:22 | [CVE-2026-154360](https://nvd.nist.gov/vuln/detail/CVE-2026-154360) | Medium | 5.3 | Bitcart before 0.11.2.0 contains a blind server-side request forgery vulnerability in the GET /stores/{model_id}/ping e… |
| 2026-12-16 18:19:24 | [CVE-2026-154361](https://nvd.nist.gov/vuln/detail/CVE-2026-154361) | High | 7.1 | rotki through 1.44.3 contains a path traversal vulnerability in rotkehlchen/api/v1/resources.py that allows API users t… |
| 2026-12-16 18:19:26 | [CVE-2026-154362](https://nvd.nist.gov/vuln/detail/CVE-2026-154362) | Medium | 5.3 | Strapi 4.0.0 through 4.26.2 and 5.0.0 before 5.66.0 contains a missing authorization vulnerability in the Content Manag… |
| 2026-12-16 18:19:26 | [CVE-2026-154363](https://nvd.nist.gov/vuln/detail/CVE-2026-154363) | Low | 2.3 | Medusa 2.0.5 before 2.24.2 contains an incorrect authorization vulnerability in POST /store/orders/:id/transfer/request… |
| 2026-12-16 18:19:26 | [CVE-2026-154364](https://nvd.nist.gov/vuln/detail/CVE-2026-154364) | Medium | 5.3 | Hauxir imgpush before commit c561fdaf68de71b24785eaaaa887e8eac7f81e44 contains a stored cross-site scripting vulnerabil… |
| 2026-12-16 18:19:27 | [CVE-2026-154365](https://nvd.nist.gov/vuln/detail/CVE-2026-154365) | High | 8.7 | Many Notes before 0.19.0 contains an improper authentication vulnerability in OAuthController::store() that links OAuth… |
| 2026-12-16 18:19:27 | [CVE-2026-154366](https://nvd.nist.gov/vuln/detail/CVE-2026-154366) | Low | 2.3 | Panelica pnlcs before 1.36.0 contains a race condition vulnerability in InvoiceGenerationService::applyPromotion() that… |
| 2026-12-16 18:19:27 | [CVE-2026-154367](https://nvd.nist.gov/vuln/detail/CVE-2026-154367) | Medium | 5.3 | Flus before 3.0.4 contains a server-side request forgery vulnerability in Fetcher::get() and SpiderBits Http::request()… |
| 2026-12-16 18:19:27 | [CVE-2026-154368](https://nvd.nist.gov/vuln/detail/CVE-2026-154368) | High | 8.6 | FeatBit before 6.1.3 contains an authorization bypass vulnerability in DefaultPermissionChecker.IsGrantedAsync() that r… |
| 2026-12-16 18:19:27 | [CVE-2026-154369](https://nvd.nist.gov/vuln/detail/CVE-2026-154369) | Medium | 6.9 | LibreCrawl before 2.70 contains an authorization bypass vulnerability in crawl history endpoints in main.py that skips… |
| 2026-12-16 18:19:28 | [CVE-2026-154370](https://nvd.nist.gov/vuln/detail/CVE-2026-154370) | Medium | 5.3 | Patchman before 4.0.25 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers to in… |
| 2026-12-16 18:19:28 | [CVE-2026-154371](https://nvd.nist.gov/vuln/detail/CVE-2026-154371) | Low | 2.3 | WACRM before 0.8.0 contains an authorization bypass vulnerability in the deals_insert and deals_update row-level securi… |
| 2026-12-16 18:19:28 | [CVE-2026-154372](https://nvd.nist.gov/vuln/detail/CVE-2026-154372) | Medium | 5.1 | Signal18 replication-manager before 4.0.1 contains a server-side request forgery vulnerability in the Slack and Matterm… |
| 2026-12-16 18:19:28 | [CVE-2026-154373](https://nvd.nist.gov/vuln/detail/CVE-2026-154373) | High | 8.7 | Worklenz before 3.3.0 contains an sql injection vulnerability in PtTaskStatusesController.updateName that allows authen… |
| 2026-12-16 18:19:28 | [CVE-2026-154374](https://nvd.nist.gov/vuln/detail/CVE-2026-154374) | Medium | 5.3 | Worklenz 3.0.0 before 3.3.0 contains a missing authorization vulnerability that allows client portal customers to manag… |
| 2026-12-16 18:19:29 | [CVE-2026-154375](https://nvd.nist.gov/vuln/detail/CVE-2026-154375) | Medium | 5.1 | Worklenz 3.0.0 before 3.3.0 contains a stored cross-site scripting vulnerability in ServiceDetailsPage.tsx, which rende… |
| 2026-12-16 18:19:29 | [CVE-2026-154376](https://nvd.nist.gov/vuln/detail/CVE-2026-154376) | Medium | 5.1 | Worklenz 3.0.0 before 3.4.3 contains an unrestricted file upload vulnerability in client-portal-attachment-controller.t… |
| 2026-12-16 18:19:29 | [CVE-2026-154377](https://nvd.nist.gov/vuln/detail/CVE-2026-154377) | High | 7.1 | AxonHub before 1.0.0-rc.6 contains a missing authorization vulnerability that allows authenticated users to read other… |
| 2026-12-16 18:19:29 | [CVE-2026-154378](https://nvd.nist.gov/vuln/detail/CVE-2026-154378) | Medium | 4.8 | OpenCLI through 2.1.0 contains a missing WebSocket origin validation vulnerability in the local daemon's /ext endpoint,… |
| 2026-12-16 18:19:29 | [CVE-2026-154379](https://nvd.nist.gov/vuln/detail/CVE-2026-154379) | High | 7.1 | October CMS before 4.3.8 contains an arbitrary file read vulnerability that allows authenticated backend users with mai… |
| 2026-12-16 18:19:30 | [CVE-2026-154380](https://nvd.nist.gov/vuln/detail/CVE-2026-154380) | Medium | 5.3 | Bitpoll through 0.11.0 contains a server-side request forgery vulnerability that allows authenticated users to reach in… |
| 2026-12-16 18:19:30 | [CVE-2026-154381](https://nvd.nist.gov/vuln/detail/CVE-2026-154381) | Medium | 5.3 | FamilyWell before 1.3.1 contains an incorrect authorization vulnerability in ShoppingController and TasksController tha… |
| 2026-12-16 18:19:30 | [CVE-2026-154382](https://nvd.nist.gov/vuln/detail/CVE-2026-154382) | High | 8.7 | Monibuca through 5.1.6 contains a path traversal vulnerability in the LogRotate plugin log download API that allows una… |
| 2026-12-16 18:19:30 | [CVE-2026-154383](https://nvd.nist.gov/vuln/detail/CVE-2026-154383) | Medium | 5.3 | VanBlog before 1.0.0 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers to inje… |
| 2026-12-16 18:19:30 | [CVE-2026-154384](https://nvd.nist.gov/vuln/detail/CVE-2026-154384) | Medium | 5.3 | xianyu-auto-reply before commit 7fd94be contains an authorization bypass vulnerability in card routes in cards.py that… |
| 2026-12-16 18:19:31 | [CVE-2026-154385](https://nvd.nist.gov/vuln/detail/CVE-2026-154385) | High | 8.7 | Buildbot through 4.4.0rc1 contains an improper removal of sensitive information vulnerability that allows users with bu… |
| 2026-12-16 18:19:31 | [CVE-2026-154386](https://nvd.nist.gov/vuln/detail/CVE-2026-154386) | Medium | 5.3 | Veniqa through 2.0 contains an authorization bypass vulnerability in the deleteAddress function of userService.js that… |
| 2026-12-16 18:19:31 | [CVE-2026-154387](https://nvd.nist.gov/vuln/detail/CVE-2026-154387) | Low | 2.3 | FileGator 7.15.0 through 7.16.9 contains a duplicate identifier vulnerability in UploadController.php that allows authe… |
| 2026-12-16 18:19:31 | [CVE-2026-154388](https://nvd.nist.gov/vuln/detail/CVE-2026-154388) | High | 7.1 | ntopng through 7.0 contains a missing authorization vulnerability in the REST v2 delete/am_host/alerts.lua and acknowle… |
| 2026-12-16 18:19:31 | [CVE-2026-154389](https://nvd.nist.gov/vuln/detail/CVE-2026-154389) | High | 8.6 | nopCommerce 4.70.0 through 5.00.2 contains an incorrect authorization vulnerability in ImportManager.ImportCustomersFro… |
| 2026-12-16 18:19:35 | [CVE-2026-85466](https://nvd.nist.gov/vuln/detail/CVE-2026-85466) | High | 7.7 | A flaw was found in quay-bridge-operator. A low-privileged tenant can exploit this by manipulating a Build object's ann… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
