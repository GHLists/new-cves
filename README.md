# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 20:21 UTC

New CVEs published between 2026-12-04 19:18 UTC and 2026-12-04 20:21 UTC.

[Full CSV](data/new-cves-2026-12-04T20-21-29-511603Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 20:19:09 | [CVE-2026-10040](https://nvd.nist.gov/vuln/detail/CVE-2026-10040) | Medium | 6.8 | A user with local eos-admin privileges on affected Arista EOS (Extensible Operating System) platforms where secure boot… |
| 2026-12-04 20:19:11 | [CVE-2026-115520](https://nvd.nist.gov/vuln/detail/CVE-2026-115520) | High | 7.9 | A flaw was found in crun. This vulnerability allows an attacker to achieve privilege escalation by supplying a maliciou… |
| 2026-12-04 20:19:11 | [CVE-2026-115521](https://nvd.nist.gov/vuln/detail/CVE-2026-115521) | Medium | 5.5 | A flaw was found in crun. When configuring container storage, crun's fallback remount mechanism can resolve paths insid… |
| 2026-12-04 20:19:11 | [CVE-2026-115523](https://nvd.nist.gov/vuln/detail/CVE-2026-115523) | Critical | 9.4 | Improper authorization in the legacy push-publishing endpoint and environment management actions, combined with missing… |
| 2026-12-04 20:19:11 | [CVE-2026-115524](https://nvd.nist.gov/vuln/detail/CVE-2026-115524) | High | 8.6 | Path traversal in the push-publish bundle receiver (BundlePublisherResource, /api/bundlePublisher/publish) in dotCMS ve… |
| 2026-12-04 20:19:12 | [CVE-2026-115525](https://nvd.nist.gov/vuln/detail/CVE-2026-115525) | High | 7.1 | Improper authorization in the legacy bulk workflow action handler (WfTaskAjax.executeActions, used by the Workflow Task… |
| 2026-12-04 20:19:12 | [CVE-2026-115526](https://nvd.nist.gov/vuln/detail/CVE-2026-115526) | High | 7.2 | Missing authorization in the legacy DWR PermissionAjax methods resetAssetPermissions and saveAssetPermissions in dotCMS… |
| 2026-12-04 20:19:12 | [CVE-2026-115527](https://nvd.nist.gov/vuln/detail/CVE-2026-115527) | High | 7.1 | Improper neutralization of SQL input in the Accessibility Checker (the POST /api/v1/achecker/_validate REST endpoint an… |
| 2026-12-04 20:19:12 | [CVE-2026-115976](https://nvd.nist.gov/vuln/detail/CVE-2026-115976) | High | 7.1 | Improper neutralization of SQL in the container "Sort contentlets by" setting in dotCMS versions prior to 26.10.22-01,… |
| 2026-12-04 20:19:12 | [CVE-2026-115977](https://nvd.nist.gov/vuln/detail/CVE-2026-115977) | Critical | 9.2 | Improper verification of SAML responses in the bundled dotSAML plugin in dotCMS versions prior to 26.10.22-01, and 25.0… |
| 2026-12-04 20:19:12 | [CVE-2026-115978](https://nvd.nist.gov/vuln/detail/CVE-2026-115978) | High | 7.4 | Insertion of sensitive information into a log file in the push publishing receiver (for example POST /api/bundlePublish… |
| 2026-12-04 20:19:12 | [CVE-2026-115979](https://nvd.nist.gov/vuln/detail/CVE-2026-115979) | High | 7.4 | Insertion of sensitive information into a log file in the push publishing receiver in dotCMS versions prior to 26.10.22… |
| 2026-12-04 20:19:13 | [CVE-2026-115984](https://nvd.nist.gov/vuln/detail/CVE-2026-115984) | High | 7.1 | Missing or incorrect authorization checks in several legacy Struts actions in dotCMS allow an authenticated back-end us… |
| 2026-12-04 20:19:13 | [CVE-2026-115985](https://nvd.nist.gov/vuln/detail/CVE-2026-115985) | High | 7.1 | Missing authorization in several legacy DWR methods in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to… |
| 2026-12-04 20:19:13 | [CVE-2026-115986](https://nvd.nist.gov/vuln/detail/CVE-2026-115986) | High | 7.2 | Missing authorization in the folder move operation (FolderAPI.move) in dotCMS versions before 26.10.22-01, and 25.07.10… |
| 2026-12-04 20:19:13 | [CVE-2026-115987](https://nvd.nist.gov/vuln/detail/CVE-2026-115987) | Medium | 5.1 | Improper neutralization of input in the rules include endpoint (/api/portlet/rules/include) in dotCMS versions before 2… |
| 2026-12-04 20:19:13 | [CVE-2026-115988](https://nvd.nist.gov/vuln/detail/CVE-2026-115988) | Medium | 5.3 | Missing authorization in the push history deletion endpoints of BundleResource (/api/bundle/deletepushhistory and /api/… |
| 2026-12-04 20:19:13 | [CVE-2026-115989](https://nvd.nist.gov/vuln/detail/CVE-2026-115989) | Medium | 4.8 | Improper neutralization of input in the legacy workflow administration screens in dotCMS versions before 26.10.22-01, a… |
| 2026-12-04 20:19:13 | [CVE-2026-115990](https://nvd.nist.gov/vuln/detail/CVE-2026-115990) | Low | 2.1 | Improper neutralization of input in the SAML login callback (DotSamlResource and RedirectUtil) in dotCMS versions befor… |
| 2026-12-04 20:19:13 | [CVE-2026-115991](https://nvd.nist.gov/vuln/detail/CVE-2026-115991) | Critical | 9.2 | Exposure of sensitive information in the content lock-check endpoints (PUT /api/content/canLock and GET /api/v1/content… |
| 2026-12-04 20:19:14 | [CVE-2026-115992](https://nvd.nist.gov/vuln/detail/CVE-2026-115992) | High | 8.7 | Improper authorization in user role management (the UserAjax.updateUserRoles DWR method used by the Users tool, and the… |
| 2026-12-04 20:19:14 | [CVE-2026-116971](https://nvd.nist.gov/vuln/detail/CVE-2026-116971) | High | 7.1 | Missing authorization in the Apps configuration API (AppsAPI and the /api/v1/apps REST endpoints) in dotCMS versions be… |
| 2026-12-04 20:19:14 | [CVE-2026-116973](https://nvd.nist.gov/vuln/detail/CVE-2026-116973) | High | 8.7 | Improper authorization in the push-publishing bundle upload endpoints (POST /api/bundle, POST /api/bundle/sync and the… |
| 2026-12-04 20:19:14 | [CVE-2026-116974](https://nvd.nist.gov/vuln/detail/CVE-2026-116974) | High | 8.3 | The GraphQL response cache for /api/v1/graphql in dotCMS before 26.10.23-02 (25.07.10 LTS before v23) stored responses… |
| 2026-12-04 20:19:14 | [CVE-2026-117175](https://nvd.nist.gov/vuln/detail/CVE-2026-117175) | Medium | 5.3 | Missing authorization in the tag delete operations of the Tags REST API (v1 and v2, including bulk delete and delete-by… |
| 2026-12-04 20:19:14 | [CVE-2026-11704](https://nvd.nist.gov/vuln/detail/CVE-2026-11704) | Medium | 6.4 | On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured to stream to CloudVisio… |
| 2026-12-04 20:19:14 | [CVE-2026-11705](https://nvd.nist.gov/vuln/detail/CVE-2026-11705) | Critical | 9.0 | On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured to run as TerminAttrRW,… |
| 2026-12-04 20:19:15 | [CVE-2026-120088](https://nvd.nist.gov/vuln/detail/CVE-2026-120088) | High | 7.1 | Missing authorization in the Roles & Tools DWR methods RoleAjax.saveRolePermission, saveRoleLayouts, updateLayout and d… |
| 2026-12-04 20:19:15 | [CVE-2026-120089](https://nvd.nist.gov/vuln/detail/CVE-2026-120089) | Medium | 5.3 | Excessive data exposure in the user list REST endpoint (GET /api/v1/users/filter) in dotCMS before 26.10.28-02 allows a… |
| 2026-12-04 20:19:15 | [CVE-2026-120092](https://nvd.nist.gov/vuln/detail/CVE-2026-120092) | Medium | 5.3 | Missing authorization in the file-based scripting endpoints /api/vtl/{folder} and /api/js/{folder} in dotCMS through 26… |
| 2026-12-04 20:19:15 | [CVE-2026-120093](https://nvd.nist.gov/vuln/detail/CVE-2026-120093) | High | 8.6 | Improper privilege management in the Velocity viewtools $cmsuser, $contents, $categories and $config in dotCMS before 2… |
| 2026-12-04 20:19:15 | [CVE-2026-120094](https://nvd.nist.gov/vuln/detail/CVE-2026-120094) | High | 8.6 | Improper authorization in the dotAI embeddings endpoint (POST /api/v1/ai/embeddings) in dotCMS before 26.10.23-02 allow… |
| 2026-12-04 20:19:15 | [CVE-2026-120095](https://nvd.nist.gov/vuln/detail/CVE-2026-120095) | Medium | 5.1 | Improper neutralization of the template title in the template selector label returned by the Templates REST API (/api/v… |
| 2026-12-04 20:19:15 | [CVE-2026-120096](https://nvd.nist.gov/vuln/detail/CVE-2026-120096) | Medium | 5.3 | Missing authorization in the push publishing endpoints REST API (/api/v1/environments/endpoints) and in the push publis… |
| 2026-12-04 20:19:15 | [CVE-2026-120097](https://nvd.nist.gov/vuln/detail/CVE-2026-120097) | High | 8.3 | Insufficient restrictions on Velocity view tools during content field rendering in dotCMS versions through 26.10.29-01… |
| 2026-12-04 20:19:16 | [CVE-2026-120098](https://nvd.nist.gov/vuln/detail/CVE-2026-120098) | High | 8.6 | Improper authorization in the Login As feature (/api/v1/users/loginas) in dotCMS versions before 26.10.28-03 allows an… |
| 2026-12-04 20:19:16 | [CVE-2026-120099](https://nvd.nist.gov/vuln/detail/CVE-2026-120099) | High | 8.7 | Improper authorization in the Rules engine in dotCMS versions before 26.10.29-01 allows an authenticated backend user w… |
| 2026-12-04 20:19:16 | [CVE-2026-120100](https://nvd.nist.gov/vuln/detail/CVE-2026-120100) | High | 7.2 | Improper authorization in the Site Search AJAX action in dotCMS versions before 26.10.29-01 allows an authenticated bac… |
| 2026-12-04 20:19:16 | [CVE-2026-120101](https://nvd.nist.gov/vuln/detail/CVE-2026-120101) | High | 7.2 | Missing authorization in the legacy portlet action layer in dotCMS versions before 26.10.29-01 allows an authenticated… |
| 2026-12-04 20:19:16 | [CVE-2026-120102](https://nvd.nist.gov/vuln/detail/CVE-2026-120102) | High | 7.1 | Improper path restriction in the module loader of the server-side JavaScript engine (/api/js) in dotCMS 24.03.01 throug… |
| 2026-12-04 20:19:16 | [CVE-2026-120103](https://nvd.nist.gov/vuln/detail/CVE-2026-120103) | High | 8.7 | Improper authorization in the Logout As REST endpoint (/api/v1/users/logoutas), combined with insufficient restrictions… |
| 2026-12-04 20:19:16 | [CVE-2026-120104](https://nvd.nist.gov/vuln/detail/CVE-2026-120104) | High | 8.7 | Improper authorization in the deprecated content relationships REST endpoint (/api/v1/contentrelationships) in dotCMS t… |
| 2026-12-04 20:19:16 | [CVE-2026-120105](https://nvd.nist.gov/vuln/detail/CVE-2026-120105) | High | 8.7 | Improper neutralization of special characters in the content search query builder (ESContentletAPIImpl permission filte… |
| 2026-12-04 20:19:17 | [CVE-2026-12546](https://nvd.nist.gov/vuln/detail/CVE-2026-12546) | Low | 2.3 | On affected platforms running Arista EOS (Extensible Operating System) configured with next-hop redirection features—su… |
| 2026-12-04 20:19:18 | [CVE-2026-141424](https://nvd.nist.gov/vuln/detail/CVE-2026-141424) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. This candidate is a reservation duplicate of an unpubli… |
| 2026-12-04 20:19:20 | [CVE-2026-144813](https://nvd.nist.gov/vuln/detail/CVE-2026-144813) | High | 7.7 | A flaw has been found in Shenzhen Xiaopai Technology LC2310-CSD53 1.00.18. This affects an unknown part of the componen… |
| 2026-12-04 20:19:21 | [CVE-2026-144814](https://nvd.nist.gov/vuln/detail/CVE-2026-144814) | Medium | 5.5 | A vulnerability has been found in Shenzhen Xiaopai Technology LC2310-CSD53 1.00.18. This vulnerability affects unknown… |
| 2026-12-04 20:19:21 | [CVE-2026-144815](https://nvd.nist.gov/vuln/detail/CVE-2026-144815) | High | 7.7 | A flaw has been found in EZVIZ CS-C2C and CS-C6c 5.3. This impacts an unknown function of the component RTSP Service. E… |
| 2026-12-04 20:19:21 | [CVE-2026-144816](https://nvd.nist.gov/vuln/detail/CVE-2026-144816) | Low | 2.1 | A vulnerability has been found in EZVIZ CS-C2C and CS-C6c 5.3. Affected is an unknown function of the component RTSP Se… |
| 2026-12-04 20:19:22 | [CVE-2026-144817](https://nvd.nist.gov/vuln/detail/CVE-2026-144817) | High | 7.7 | A vulnerability was found in EZVIZ CS-C2C and CS-C6c 5.3. Affected by this vulnerability is an unknown functionality of… |
| 2026-12-04 20:19:22 | [CVE-2026-144820](https://nvd.nist.gov/vuln/detail/CVE-2026-144820) | Low | 2.1 | A vulnerability was determined in gz-yami mall4j up to 4.0. Affected by this issue is the function Pay of the file PayS… |
| 2026-12-04 20:19:22 | [CVE-2026-144821](https://nvd.nist.gov/vuln/detail/CVE-2026-144821) | Low | 2.1 | A vulnerability was identified in gz-yami mall4j up to 4.0. This affects an unknown part of the file yami-shop-bean/src… |
| 2026-12-04 20:19:23 | [CVE-2026-144822](https://nvd.nist.gov/vuln/detail/CVE-2026-144822) | Low | 2.1 | A security flaw has been discovered in gz-yami mall4j up to 4.0. This vulnerability affects unknown code of the file /t… |
| 2026-12-04 20:19:30 | [CVE-2026-145257](https://nvd.nist.gov/vuln/detail/CVE-2026-145257) | Medium | 5.1 | Mealie before 3.31.0 contains an HTML injection vulnerability that allows authenticated users with GROUP_INVITE permiss… |
| 2026-12-04 20:19:31 | [CVE-2026-145258](https://nvd.nist.gov/vuln/detail/CVE-2026-145258) | High | 8.2 | ag-ui-adk 0.8.0 before 0.14.0 contains a missing authentication vulnerability because add_adk_fastapi_endpoint() does n… |
| 2026-12-04 20:19:31 | [CVE-2026-145259](https://nvd.nist.gov/vuln/detail/CVE-2026-145259) | High | 8.6 | RayLabsHQ gitea-mirror before 3.57.0 contains a missing authorization vulnerability in /api/auth/sso/register that allo… |
| 2026-12-04 20:19:38 | [CVE-2026-145313](https://nvd.nist.gov/vuln/detail/CVE-2026-145313) | Medium | 4.3 | In agentgateway 1.7.0, including its 1.7.0 pre-releases, the config.backend.allowDynamicLoopback setting was not enforc… |
| 2026-12-04 20:19:40 | [CVE-2026-145314](https://nvd.nist.gov/vuln/detail/CVE-2026-145314) | High | 7.2 | A heap out-of-bounds write exists in the MPEG-1/2 video decoder (libavcodec/mpeg12dec.c) in FFmpeg before 6.1.7, 7.1.6,… |
| 2026-12-04 20:19:41 | [CVE-2026-52895](https://nvd.nist.gov/vuln/detail/CVE-2026-52895) | Medium | 4.8 | On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr), user credentials can be seen and… |
| 2026-12-04 20:19:41 | [CVE-2026-52896](https://nvd.nist.gov/vuln/detail/CVE-2026-52896) | High | 8.2 | On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured with gRPC tunnel, Termi… |
| 2026-12-04 20:19:41 | [CVE-2026-52897](https://nvd.nist.gov/vuln/detail/CVE-2026-52897) | Medium | 6.3 | On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured to stream to CloudVisio… |
| 2026-12-04 20:19:41 | [CVE-2026-52898](https://nvd.nist.gov/vuln/detail/CVE-2026-52898) | Low | 2.3 | On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured to stream to CloudVisio… |
| 2026-12-04 20:19:42 | [CVE-2026-64882](https://nvd.nist.gov/vuln/detail/CVE-2026-64882) | Medium | 5.3 | Incomplete server-side request forgery (SSRF) protection in the IPUtils address check used for outbound HTTP requests m… |
| 2026-12-04 20:19:42 | [CVE-2026-64883](https://nvd.nist.gov/vuln/detail/CVE-2026-64883) | Critical | 9.4 | Path traversal in the WebDAV interface (DotWebdavHelper and the WebDAV temporary-file COPY and MOVE handling) in dotCMS… |
| 2026-12-04 20:19:42 | [CVE-2026-64884](https://nvd.nist.gov/vuln/detail/CVE-2026-64884) | Critical | 9.4 | An incomplete restricted-class check in the Velocity template sandbox (SecureIntrospectorImpl) in dotCMS versions befor… |
| 2026-12-04 20:19:42 | [CVE-2026-64885](https://nvd.nist.gov/vuln/detail/CVE-2026-64885) | High | 7.6 | Missing authorization in the log tail REST endpoint (TailLogResource, GET /api/v1/logs/{fileName}/_tail) in dotCMS vers… |
| 2026-12-04 20:19:42 | [CVE-2026-64886](https://nvd.nist.gov/vuln/detail/CVE-2026-64886) | High | 8.3 | The UtilMethods.getURL() method, which is exposed to Velocity templates as $UtilMethods, did not restrict the URL schem… |
| 2026-12-04 20:19:43 | [CVE-2026-77469](https://nvd.nist.gov/vuln/detail/CVE-2026-77469) | Medium | 6.9 | FediHome is a self-hosted, single-user publishing platform that connects to the Fediverse via ActivityPub. Prior to ver… |
| 2026-12-04 20:19:43 | [CVE-2026-77471](https://nvd.nist.gov/vuln/detail/CVE-2026-77471) | High | 8.8 | shell-chain is a PQVM-native, post-quantum blockchain. Prior to version 0.27.1, the finality vote aggregation did not c… |
| 2026-12-04 20:19:43 | [CVE-2026-92728](https://nvd.nist.gov/vuln/detail/CVE-2026-92728) | High | 8.1 | A heap out-of-bounds write flaw was found in GRUB2's DNS response parser. In recv_hook() (grub-core/net/dns.c), the add… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
