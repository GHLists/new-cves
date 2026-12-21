# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-21 10:18 UTC

New CVEs published between 2026-12-21 09:22 UTC and 2026-12-21 10:18 UTC.

[Full CSV](data/new-cves-2026-12-21T10-18-46-757931Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-21 09:34:24 | [CVE-2026-142001](https://nvd.nist.gov/vuln/detail/CVE-2026-142001) | High | 7.1 | The legacy TEI import format (dkpro-core-tei, "TEI P5 XML (legacy)") parsed uploaded XML without disabling DTDs and ext… |
| 2026-12-21 09:37:40 | [CVE-2026-144471](https://nvd.nist.gov/vuln/detail/CVE-2026-144471) | High | 8.8 | dcm4che through 5.35.2 contains a path traversal vulnerability in the StoreSCP tool (org.dcm4che3.tool.storescp.StoreSC… |
| 2026-12-21 09:42:34 | [CVE-2026-149145](https://nvd.nist.gov/vuln/detail/CVE-2026-149145) | High | 8.7 | Velociraptor allows a child org's administrator to impersonate any user in their own org. This allows the child org adm… |
| 2026-12-21 09:47:12 | [CVE-2026-151683](https://nvd.nist.gov/vuln/detail/CVE-2026-151683) | High | 8.7 | In Eclipse Ditto versions 3.2.0 to 3.8.16 and 3.9.0 to 3.9.11, the things service can authorize commands on a Thing aga… |
| 2026-12-21 09:47:12 | [CVE-2026-151685](https://nvd.nist.gov/vuln/detail/CVE-2026-151685) | High | 8.4 | In Eclipse Ditto versions 3.1.0 to 3.8.16 and 3.9.0 to 3.9.11, the Ditto Explorer UI inserts untrusted data unescaped i… |
| 2026-12-21 09:47:17 | [CVE-2026-151779](https://nvd.nist.gov/vuln/detail/CVE-2026-151779) |  |  | Cache::FileCache versions before 2.00 for Perl allow local users to run shell commands as the cache's user via file nam… |
| 2026-12-21 09:47:33 | [CVE-2026-152212](https://nvd.nist.gov/vuln/detail/CVE-2026-152212) | High | 7.1 | In Eclipse Ditto versions 0.9.0 to 3.8.16 and 3.9.0 to 3.9.11, the things-search service does not apply the requester's… |
| 2026-12-21 09:47:57 | [CVE-2026-152757](https://nvd.nist.gov/vuln/detail/CVE-2026-152757) | Low | 2.3 | In Eclipse Ditto versions 0.8.0 to 3.8.16 and 3.9.0 to 3.9.11, the things and policies services compute the entity tag… |
| 2026-12-21 09:47:57 | [CVE-2026-152786](https://nvd.nist.gov/vuln/detail/CVE-2026-152786) | High | 7.1 | In Eclipse Ditto versions 0.3.0-M2 to 3.8.16 and 3.9.0 to 3.9.11, retrieved parts of a Thing and, in versions 3.9.0 to… |
| 2026-12-21 09:49:19 | [CVE-2026-154918](https://nvd.nist.gov/vuln/detail/CVE-2026-154918) | High | 8.8 | In the Eclipse iceoryx-gateway-dds repository (main), DDS->iceoryx data readers access the 4-element [EndianessString[]… |
| 2026-12-21 09:49:25 | [CVE-2026-155137](https://nvd.nist.gov/vuln/detail/CVE-2026-155137) | Low | 2.3 | In Eclipse Ditto versions 3.9.0 to 3.9.11, changes of a policy do not take effect for policies importing it through a "… |
| 2026-12-21 09:49:43 | [CVE-2026-155500](https://nvd.nist.gov/vuln/detail/CVE-2026-155500) | High | 8.2 | In Eclipse Ditto versions 2.2.0 to 3.8.16 and 3.9.0 to 3.9.11, the CommonJS require() function available to JavaScript… |
| 2026-12-21 09:49:43 | [CVE-2026-155502](https://nvd.nist.gov/vuln/detail/CVE-2026-155502) | High | 7.1 | In Eclipse Ditto versions 3.2.0 to 3.8.16 and 3.9.0 to 3.9.11, an authenticated subject with READ permission on any par… |
| 2026-12-21 09:50:18 | [CVE-2026-156124](https://nvd.nist.gov/vuln/detail/CVE-2026-156124) | Medium | 6.0 | Laminar before 0.3.5 contains an authorization bypass vulnerability that allows authenticated users to share private tr… |
| 2026-12-21 09:50:21 | [CVE-2026-156142](https://nvd.nist.gov/vuln/detail/CVE-2026-156142) | High | 8.7 | Laminar before 0.3.5 contains an incorrect authorization vulnerability that allows unauthenticated attackers to run cli… |
| 2026-12-21 09:50:25 | [CVE-2026-156182](https://nvd.nist.gov/vuln/detail/CVE-2026-156182) | Medium | 6.8 | GNOME libxml2 through 2.15.4 contains a NULL pointer dereference vulnerability in xmlRegExecPushStringInternal() in xml… |
| 2026-12-21 09:50:25 | [CVE-2026-156183](https://nvd.nist.gov/vuln/detail/CVE-2026-156183) | High | 8.7 | pypdf through 7.4.2 contains an allocation without limits vulnerability that allows attackers to exhaust memory by cach… |
| 2026-12-21 09:50:26 | [CVE-2026-156184](https://nvd.nist.gov/vuln/detail/CVE-2026-156184) | High | 8.7 | Unstract before 0.207.0 uses a default INTERNAL_SERVICE_API_KEY that allows unauthenticated attackers to bypass authent… |
| 2026-12-21 09:50:26 | [CVE-2026-156185](https://nvd.nist.gov/vuln/detail/CVE-2026-156185) | Medium | 6.9 | VoidAuth before 1.19.4 contains an observable response discrepancy vulnerability in the POST /api/public/send_password_… |
| 2026-12-21 09:50:26 | [CVE-2026-156186](https://nvd.nist.gov/vuln/detail/CVE-2026-156186) | High | 7.1 | Kirby before 4.9.6 and 5.6.0 contains a missing authorization vulnerability in the files, pages and users Panel field v… |
| 2026-12-21 09:50:26 | [CVE-2026-156187](https://nvd.nist.gov/vuln/detail/CVE-2026-156187) | High | 8.2 | Yaronf httpsign before 0.7.1 contains an integrity check validation bypass in WrapHandler and Client that skips Content… |
| 2026-12-21 09:50:26 | [CVE-2026-156188](https://nvd.nist.gov/vuln/detail/CVE-2026-156188) | Medium | 6.3 | Dispatcharr 0.29.0 before 0.34.0 contains a server-side request forgery vulnerability in _fetch_remote_image because va… |
| 2026-12-21 09:50:27 | [CVE-2026-156189](https://nvd.nist.gov/vuln/detail/CVE-2026-156189) | High | 8.7 | ComfyUI-Manager 2.48.1 before 3.43.2 and 4.0 before 4.4.2 contains a missing authentication vulnerability in share_3rdp… |
| 2026-12-21 09:50:27 | [CVE-2026-156193](https://nvd.nist.gov/vuln/detail/CVE-2026-156193) | High | 8.7 | A weakness has been identified in Symetrix Edge Audio DSP 1.79. Impacted is the function IsUserAuthenticated of the com… |
| 2026-12-21 09:50:28 | [CVE-2026-156196](https://nvd.nist.gov/vuln/detail/CVE-2026-156196) | Critical | 9.3 | A security vulnerability has been detected in TOTOLINK A720R 4.1.5cu.532_B20210610. The affected element is the functio… |
| 2026-12-21 09:50:28 | [CVE-2026-156197](https://nvd.nist.gov/vuln/detail/CVE-2026-156197) | High | 8.6 | A vulnerability was detected in TOTOLINK N600R 4.3.0cu.7866_B20220506. The impacted element is the function setDiagnosi… |
| 2026-12-21 09:50:28 | [CVE-2026-156198](https://nvd.nist.gov/vuln/detail/CVE-2026-156198) | Medium | 5.5 | A flaw has been found in sslcommerz SSLCommerz-Opencart up to 3.0.2. This affects the function callback of the file cat… |
| 2026-12-21 09:50:29 | [CVE-2026-156199](https://nvd.nist.gov/vuln/detail/CVE-2026-156199) | Low | 1.9 | A vulnerability has been found in SourceCodester PawMatch Pet Adoption Management System 1.0. This impacts an unknown f… |
| 2026-12-21 09:50:29 | [CVE-2026-156200](https://nvd.nist.gov/vuln/detail/CVE-2026-156200) | Low | 2.1 | A vulnerability was found in modified eCommerce Shopsoftware up to 3.3.0. Affected is the function xtc_draw_hidden_fiel… |
| 2026-12-21 09:50:29 | [CVE-2026-156201](https://nvd.nist.gov/vuln/detail/CVE-2026-156201) | Low | 2.0 | A vulnerability was determined in modified eCommerce Shopsoftware up to 3.3.0. Affected by this vulnerability is the fu… |
| 2026-12-21 09:50:30 | [CVE-2026-156202](https://nvd.nist.gov/vuln/detail/CVE-2026-156202) | Low | 2.1 | A vulnerability was identified in AJenbo AGcms up to 1.1.5. Affected by this issue is the function process of the file… |
| 2026-12-21 09:50:30 | [CVE-2026-156203](https://nvd.nist.gov/vuln/detail/CVE-2026-156203) | High | 7.7 | A flaw has been found in jorisvink kore up to 4.3.0. The affected element is the function worker_unlock of the file src… |
| 2026-12-21 09:50:30 | [CVE-2026-156204](https://nvd.nist.gov/vuln/detail/CVE-2026-156204) | Medium | 5.5 | A vulnerability has been found in jorisvink kore up to 4.3.0. The impacted element is an unknown function of the file s… |
| 2026-12-21 09:50:31 | [CVE-2026-156211](https://nvd.nist.gov/vuln/detail/CVE-2026-156211) | Critical | 9.3 | A vulnerability has been found in TOTOLINK X5000R 9.1.0cu.2350_B20230313/9.1.0cu.2415_B20250515. Affected by this vulne… |
| 2026-12-21 09:50:31 | [CVE-2026-156212](https://nvd.nist.gov/vuln/detail/CVE-2026-156212) | Critical | 9.3 | A vulnerability was found in TOTOLINK A7100RU up to 7.4cu.2313_B20191024. Affected by this issue is the function setDia… |
| 2026-12-21 09:50:31 | [CVE-2026-156213](https://nvd.nist.gov/vuln/detail/CVE-2026-156213) | Low | 2.1 | A vulnerability was determined in auntvt Timo 2.0.3. This affects the function picture of the file admin/src/main/java/… |
| 2026-12-21 09:50:32 | [CVE-2026-156214](https://nvd.nist.gov/vuln/detail/CVE-2026-156214) | Low | 2.1 | A vulnerability was identified in hejunhui DDXJ-CMS up to bdf054e7aeaae9d37395a9f9b2fa0275c267c5be. This vulnerability… |
| 2026-12-21 09:50:32 | [CVE-2026-156215](https://nvd.nist.gov/vuln/detail/CVE-2026-156215) | High | 8.6 | A security flaw has been discovered in D-Link DIR-1260 up to 4.5.2. This issue affects the function action_ping/action_… |
| 2026-12-21 09:50:32 | [CVE-2026-156216](https://nvd.nist.gov/vuln/detail/CVE-2026-156216) | High | 8.6 | A weakness has been identified in D-Link DAP-2310 1.00_o772. Impacted is the function ExeShell of the file /sbin/atp of… |
| 2026-12-21 09:50:32 | [CVE-2026-156217](https://nvd.nist.gov/vuln/detail/CVE-2026-156217) | Medium | 5.7 | A security vulnerability has been detected in D-Link DAP-2310 1.00. The affected element is the function redirect_htm o… |
| 2026-12-21 09:50:33 | [CVE-2026-156218](https://nvd.nist.gov/vuln/detail/CVE-2026-156218) | High | 8.6 | A vulnerability was detected in Linksys WRT320N 1.0.05.002. The impacted element is the function get_merge_ipaddr of th… |
| 2026-12-21 09:50:33 | [CVE-2026-156219](https://nvd.nist.gov/vuln/detail/CVE-2026-156219) | High | 8.5 | A flaw has been found in Linksys WRT320N 1.0.05.002. This affects the function validate_forward_single of the file appl… |
| 2026-12-21 09:50:33 | [CVE-2026-156220](https://nvd.nist.gov/vuln/detail/CVE-2026-156220) | Medium | 5.7 | A vulnerability has been found in Linksys WRT320N 1.0.05.002. This impacts the function find_proto of the component htt… |
| 2026-12-21 09:50:33 | [CVE-2026-156221](https://nvd.nist.gov/vuln/detail/CVE-2026-156221) | Medium | 5.5 | A vulnerability was found in code-projects Shoes Store In PHP 1.0. Affected is the function getInfoById of the file sto… |
| 2026-12-21 09:50:34 | [CVE-2026-156222](https://nvd.nist.gov/vuln/detail/CVE-2026-156222) | Medium | 5.5 | A security flaw has been discovered in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b96… |
| 2026-12-21 09:50:34 | [CVE-2026-156223](https://nvd.nist.gov/vuln/detail/CVE-2026-156223) | Medium | 5.5 | A weakness has been identified in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c… |
| 2026-12-21 09:50:34 | [CVE-2026-156224](https://nvd.nist.gov/vuln/detail/CVE-2026-156224) | Medium | 5.5 | A security vulnerability has been detected in qinggan PHPOK up to 6.6. This issue affects the function exec_f of the fi… |
| 2026-12-21 09:50:35 | [CVE-2026-156225](https://nvd.nist.gov/vuln/detail/CVE-2026-156225) | High | 8.5 | A vulnerability was detected in Edimax BR-6208AC up to 1.03. Impacted is the function formPPPoESetup of the file /www/f… |
| 2026-12-21 09:50:35 | [CVE-2026-156226](https://nvd.nist.gov/vuln/detail/CVE-2026-156226) | Critical | 9.3 | A flaw has been found in Netis NC63 3.0.0.3327. The affected element is the function FUN_00402f84 of the file netis.cgi… |
| 2026-12-21 09:50:35 | [CVE-2026-156227](https://nvd.nist.gov/vuln/detail/CVE-2026-156227) | Medium | 5.5 | A vulnerability has been found in Netis NC63 3.0.0.3327. The impacted element is the function shm_destroy of the compon… |
| 2026-12-21 09:50:35 | [CVE-2026-156228](https://nvd.nist.gov/vuln/detail/CVE-2026-156228) | Low | 2.1 | A vulnerability was found in GPAC up to 26.07.0. This affects the function avi_parse_input_file of the file src/media_t… |
| 2026-12-21 09:50:36 | [CVE-2026-156229](https://nvd.nist.gov/vuln/detail/CVE-2026-156229) | Low | 2.1 | A vulnerability was determined in GPAC up to 26.07.0. This impacts the function gf_m2ts_process_ait of the file src/med… |
| 2026-12-21 09:50:36 | [CVE-2026-156230](https://nvd.nist.gov/vuln/detail/CVE-2026-156230) | Low | 2.1 | A vulnerability was identified in itsourcecode Ticket Reservation System 1.0. Affected is an unknown function of the fi… |
| 2026-12-21 09:50:36 | [CVE-2026-156231](https://nvd.nist.gov/vuln/detail/CVE-2026-156231) | Medium | 5.5 | A security flaw has been discovered in TOTOLINK A3700R 9.1.2u.6322_20220609. Affected by this vulnerability is the func… |
| 2026-12-21 09:50:37 | [CVE-2026-156232](https://nvd.nist.gov/vuln/detail/CVE-2026-156232) | High | 8.9 | A weakness has been identified in TOTOLINK A3700R 6322. Affected by this issue is the function UploadCustomModule of th… |
| 2026-12-21 09:50:37 | [CVE-2026-156233](https://nvd.nist.gov/vuln/detail/CVE-2026-156233) | Low | 2.1 | A security vulnerability has been detected in lakernote EasyAdmin up to bafac5afa544f0f6357f7f576bb28ece1b0412d8. This… |
| 2026-12-21 09:50:37 | [CVE-2026-156234](https://nvd.nist.gov/vuln/detail/CVE-2026-156234) | Low | 2.0 | A vulnerability was detected in ikhsan3adi absensi-sekolah-qr-code up to 2.0.3. This vulnerability affects the function… |
| 2026-12-21 09:50:38 | [CVE-2026-156235](https://nvd.nist.gov/vuln/detail/CVE-2026-156235) | Medium | 5.5 | A flaw has been found in Seiko Epson L6490 up to 20261121. This issue affects some unknown processing of the component… |
| 2026-12-21 09:50:38 | [CVE-2026-156237](https://nvd.nist.gov/vuln/detail/CVE-2026-156237) | Low | 1.3 | A vulnerability has been found in Hangzhou Shandong Information Service Shandong School App up to 8.8.1 on Android. Imp… |
| 2026-12-21 09:50:38 | [CVE-2026-156238](https://nvd.nist.gov/vuln/detail/CVE-2026-156238) | High | 8.6 | A vulnerability was found in Linksys Velop LN1100 1.0.9.216616. The affected element is the function Ol_SetSmartConnect… |
| 2026-12-21 09:50:38 | [CVE-2026-156239](https://nvd.nist.gov/vuln/detail/CVE-2026-156239) | High | 8.5 | A vulnerability was determined in Linksys Velop LN1100 1.0.9.216616. The impacted element is the function BTRequestGetS… |
| 2026-12-21 09:50:39 | [CVE-2026-156240](https://nvd.nist.gov/vuln/detail/CVE-2026-156240) | High | 8.5 | A vulnerability was identified in Linksys Velop LN1100 1.0.9.216616. This affects the function BTRequestStartSmartConne… |
| 2026-12-21 09:50:39 | [CVE-2026-156241](https://nvd.nist.gov/vuln/detail/CVE-2026-156241) | High | 8.5 | A security flaw has been discovered in Linksys Velop LN1100 1.0.9.216616. This impacts the function BTRequestGetSmartCo… |
| 2026-12-21 09:50:40 | [CVE-2026-156242](https://nvd.nist.gov/vuln/detail/CVE-2026-156242) | Medium | 5.5 | A weakness has been identified in GPAC up to 26.07.0. Affected is the function gf_m2ts_decode_ait of the file media_too… |
| 2026-12-21 09:50:45 | [CVE-2026-156243](https://nvd.nist.gov/vuln/detail/CVE-2026-156243) | Medium | 5.1 | A security vulnerability has been detected in argoproj argo-events up to 1.9.11. Affected by this vulnerability is an u… |
| 2026-12-21 09:50:48 | [CVE-2026-156244](https://nvd.nist.gov/vuln/detail/CVE-2026-156244) | High | 8.7 | A vulnerability was detected in TRENDnet TEW-921DAP 2.18B03. Affected by this issue is some unknown functionality of th… |
| 2026-12-21 09:50:48 | [CVE-2026-156245](https://nvd.nist.gov/vuln/detail/CVE-2026-156245) | Critical | 9.3 | A flaw has been found in TRENDnet TEW-921DAP 2.13B02/2.18B03. This affects an unknown part of the file /www/cgi/ssi of… |
| 2026-12-21 09:50:48 | [CVE-2026-156246](https://nvd.nist.gov/vuln/detail/CVE-2026-156246) | Medium | 5.5 | A vulnerability has been found in TRENDnet TEW-921DAP 2.13B02/2.18B03. This vulnerability affects unknown code of the f… |
| 2026-12-21 09:50:49 | [CVE-2026-156291](https://nvd.nist.gov/vuln/detail/CVE-2026-156291) | High | 7.1 | Webclaw 0.4.0 before 0.7.4 contains a permissive cross-origin policy vulnerability in webclaw-server that allows any or… |
| 2026-12-21 09:50:49 | [CVE-2026-156292](https://nvd.nist.gov/vuln/detail/CVE-2026-156292) | Medium | 5.3 | Pinry before 2.1.14 contains an authorization bypass vulnerability that allows authenticated attackers to reference oth… |
| 2026-12-21 09:50:49 | [CVE-2026-156293](https://nvd.nist.gov/vuln/detail/CVE-2026-156293) | Medium | 6.3 | LLDAP before 0.6.4 contains an improper authentication vulnerability in LdapHandler::do_bind that retains prior authori… |
| 2026-12-21 09:50:50 | [CVE-2026-156294](https://nvd.nist.gov/vuln/detail/CVE-2026-156294) | Medium | 5.3 | WebThings Gateway before 2.1.0 contains an incorrect authorization vulnerability in scopeAllowsRequest in src/jwt-middl… |
| 2026-12-21 09:50:50 | [CVE-2026-156295](https://nvd.nist.gov/vuln/detail/CVE-2026-156295) | Medium | 6.9 | ProxMenux Monitor 1.2.1.1 before 1.2.9 contains a missing authorization vulnerability in the GET /api/proxmenux/snippet… |
| 2026-12-21 09:50:50 | [CVE-2026-156296](https://nvd.nist.gov/vuln/detail/CVE-2026-156296) | Medium | 6.9 | Tunarr before 2026.11.2 contains a server-side request forgery vulnerability that allows unauthenticated attackers to m… |
| 2026-12-21 09:50:50 | [CVE-2026-156297](https://nvd.nist.gov/vuln/detail/CVE-2026-156297) | Medium | 6.9 | Docs (La Suite numerique) before 6.2.0 contains an improper access control vulnerability in the media_auth action of Do… |
| 2026-12-21 09:50:50 | [CVE-2026-156298](https://nvd.nist.gov/vuln/detail/CVE-2026-156298) | High | 8.8 | Maxun 0.0.28 before 0.1.1 contains a missing authentication vulnerability in browser/server.ts that exposes an unauthen… |
| 2026-12-21 09:50:51 | [CVE-2026-156299](https://nvd.nist.gov/vuln/detail/CVE-2026-156299) | Low | 2.3 | Wakapi 2.17.6 before 2.19.0 contains an insufficient session expiration vulnerability in UserService.GetUserByKey that… |
| 2026-12-21 09:50:51 | [CVE-2026-156300](https://nvd.nist.gov/vuln/detail/CVE-2026-156300) | Medium | 5.3 | SaveAny-Bot before 1.0.0-beta.9 contains a link following vulnerability in Local.resolve in storage/local/local.go that… |
| 2026-12-21 09:50:51 | [CVE-2026-156301](https://nvd.nist.gov/vuln/detail/CVE-2026-156301) | Critical | 9.3 | HeadlessX before 2.2.0 contains a default credentials vulnerability where its Docker Compose stack exposes PostgreSQL a… |
| 2026-12-21 09:50:51 | [CVE-2026-156302](https://nvd.nist.gov/vuln/detail/CVE-2026-156302) | Critical | 9.3 | Securo 0.15.0 before 0.19.0 contains a stored cross-site scripting vulnerability because _validate_file in attachment_s… |
| 2026-12-21 09:50:51 | [CVE-2026-156303](https://nvd.nist.gov/vuln/detail/CVE-2026-156303) | Medium | 5.3 | Chibisafe 6.3.0 before 7.0.0 contains an authorization bypass vulnerability in the POST /api/files/album/add endpoint t… |
| 2026-12-21 09:50:52 | [CVE-2026-156304](https://nvd.nist.gov/vuln/detail/CVE-2026-156304) | Medium | 5.3 | Portracker 1.3.8 before 1.3.16 contains an incorrect authorization vulnerability in backend/index.js that lets peer API… |
| 2026-12-21 09:50:52 | [CVE-2026-156305](https://nvd.nist.gov/vuln/detail/CVE-2026-156305) | Medium | 5.3 | Streama before 1.11.3 contains a missing authorization vulnerability that allows any authenticated user to read the ful… |
| 2026-12-21 09:50:52 | [CVE-2026-156306](https://nvd.nist.gov/vuln/detail/CVE-2026-156306) | Medium | 5.3 | Instatic 0.0.15 before 0.0.22 contains an insufficient session expiration vulnerability that allows revoked users to re… |
| 2026-12-21 09:50:52 | [CVE-2026-156307](https://nvd.nist.gov/vuln/detail/CVE-2026-156307) | Medium | 5.3 | Instatic 0.0.21 before 1.0.0 contains an incorrect authorization vulnerability in handleRowTable that allows authentica… |
| 2026-12-21 09:50:53 | [CVE-2026-156308](https://nvd.nist.gov/vuln/detail/CVE-2026-156308) | High | 8.2 | go-mysql before 1.17.1 contains an uncaught exception vulnerability in RowData.ParseBinary in mysql/rowdata.go that sli… |
| 2026-12-21 09:50:53 | [CVE-2026-156309](https://nvd.nist.gov/vuln/detail/CVE-2026-156309) | High | 8.7 | OPC UA .NET Standard Stack before 1.5.378.210 contains an allocation of resources without limits vulnerability in Sessi… |
| 2026-12-21 09:50:53 | [CVE-2026-156310](https://nvd.nist.gov/vuln/detail/CVE-2026-156310) | High | 8.7 | Hyvor Blogs before 2.0.32 contains a server-side template injection vulnerability that allows authenticated users with… |
| 2026-12-21 09:50:53 | [CVE-2026-156311](https://nvd.nist.gov/vuln/detail/CVE-2026-156311) | Medium | 6.9 | ProFTPD 1.3.10rc5 before 1.3.10rc7 contains an integer underflow in the mod_sftp OpenSSH certificate parser that allows… |
| 2026-12-21 09:50:54 | [CVE-2026-156312](https://nvd.nist.gov/vuln/detail/CVE-2026-156312) | Medium | 6.9 | ProFTPD before 1.3.9g and 1.3.10rc1 before 1.3.10rc7 contains a NULL pointer dereference in mod_sftp publickey authenti… |
| 2026-12-21 09:50:54 | [CVE-2026-156313](https://nvd.nist.gov/vuln/detail/CVE-2026-156313) | Medium | 6.9 | ProFTPD 1.3.10rc5 before 1.3.10rc7 contains a NULL pointer dereference in mod_sftp publickey authentication that allows… |
| 2026-12-21 09:50:54 | [CVE-2026-156314](https://nvd.nist.gov/vuln/detail/CVE-2026-156314) | Medium | 6.9 | ProFTPD before 1.3.9g and 1.3.10rc1 before 1.3.10rc7 contains a NULL pointer dereference vulnerability in mod_sftp key… |
| 2026-12-21 09:50:54 | [CVE-2026-156315](https://nvd.nist.gov/vuln/detail/CVE-2026-156315) | Medium | 6.9 | Floci before 2.2.0 contains a blind server-side request forgery vulnerability in the SNS Subscribe action that allows u… |
| 2026-12-21 09:50:55 | [CVE-2026-156316](https://nvd.nist.gov/vuln/detail/CVE-2026-156316) | Critical | 9.3 | Floci 1.5.10 before 2.7.0 contains an improper privilege management vulnerability in CodeBuild emulation that allows un… |
| 2026-12-21 09:50:55 | [CVE-2026-156317](https://nvd.nist.gov/vuln/detail/CVE-2026-156317) | Critical | 9.3 | Floci 1.5.8 before 2.7.0 contains an external control of file path vulnerability in Lambda hot-reload that allows unaut… |
| 2026-12-21 09:50:55 | [CVE-2026-156318](https://nvd.nist.gov/vuln/detail/CVE-2026-156318) | Medium | 5.3 | Chatwoot before 4.20.3 contains a stored cross-site scripting vulnerability that allows attackers to execute JavaScript… |
| 2026-12-21 09:50:55 | [CVE-2026-156319](https://nvd.nist.gov/vuln/detail/CVE-2026-156319) | High | 8.5 | Overwolf for Windows before 0.314.1.1 contains an insufficient verification of data authenticity vulnerability in the O… |
| 2026-12-21 09:50:55 | [CVE-2026-156320](https://nvd.nist.gov/vuln/detail/CVE-2026-156320) | High | 8.7 | Portkey AI Gateway 1.8.3 through 1.15.2 contains a missing authentication vulnerability that allows unauthenticated att… |
| 2026-12-21 09:50:56 | [CVE-2026-156321](https://nvd.nist.gov/vuln/detail/CVE-2026-156321) | Medium | 5.3 | IBM mcp-context-forge before 1.1.3 contains an incorrect authorization vulnerability in the A2A agent update, state and… |
| 2026-12-21 09:50:56 | [CVE-2026-156322](https://nvd.nist.gov/vuln/detail/CVE-2026-156322) | Low | 2.3 | Repowise 0.57.0 before 0.64.0 contains a missing object-level authorization check in update_page_notes() that allows re… |
| 2026-12-21 09:50:56 | [CVE-2026-156323](https://nvd.nist.gov/vuln/detail/CVE-2026-156323) | Low | 2.1 | Fleet through 5.0.1 contains a CSV formula injection vulnerability in report export because formatFieldForCSV does not… |
| 2026-12-21 09:50:56 | [CVE-2026-156324](https://nvd.nist.gov/vuln/detail/CVE-2026-156324) | Low | 2.3 | EC-CUBE through 4.3.1-p1 contains a CSV formula injection vulnerability in the administrator customer CSV export becaus… |
| 2026-12-21 09:50:57 | [CVE-2026-156325](https://nvd.nist.gov/vuln/detail/CVE-2026-156325) | High | 8.7 | Hashview through 0.8.2 contains an OS command injection vulnerability that allows authenticated non-administrative user… |
| 2026-12-21 09:50:57 | [CVE-2026-156326](https://nvd.nist.gov/vuln/detail/CVE-2026-156326) | Medium | 5.3 | Dolibarr ERP CRM through 24.0.4 contains an authorization bypass vulnerability in REST API put() methods that allows re… |
| 2026-12-21 09:50:57 | [CVE-2026-156327](https://nvd.nist.gov/vuln/detail/CVE-2026-156327) | Medium | 6.8 | SQLite before 3.55.0 contains a NULL pointer dereference vulnerability in the sha1_query() function of the SHA1 extensi… |
| 2026-12-21 09:50:57 | [CVE-2026-156328](https://nvd.nist.gov/vuln/detail/CVE-2026-156328) | Medium | 6.8 | SQLite before 3.55.0 with the R-Tree extension contains an uncontrolled recursion vulnerability in removeNode() and del… |
| 2026-12-21 09:50:57 | [CVE-2026-156329](https://nvd.nist.gov/vuln/detail/CVE-2026-156329) | Medium | 6.8 | SQLite 3.35.0 before 3.55.0 contains an uncontrolled recursion vulnerability in execSql() in src/vacuum.c that runs ret… |
| 2026-12-21 09:50:58 | [CVE-2026-156330](https://nvd.nist.gov/vuln/detail/CVE-2026-156330) | Medium | 4.8 | SQLite before 3.55.0 with FTS5 enabled contains a memory leak in sqlite3Fts5ExprAnd() that fails to free the parser err… |
| 2026-12-21 09:50:58 | [CVE-2026-156331](https://nvd.nist.gov/vuln/detail/CVE-2026-156331) | Medium | 4.8 | SQLite 3.53.7 before 3.55.0 contains a memory leak in sqlite3WhereRightJoinLoop() that fails to free duplicated WHERE e… |
| 2026-12-21 09:50:58 | [CVE-2026-156332](https://nvd.nist.gov/vuln/detail/CVE-2026-156332) | Medium | 6.9 | SQLite 3.52.0 before 3.55.0 contains an integer overflow in qrfEscape() in ext/qrf/qrf.c that causes a heap buffer over… |
| 2026-12-21 09:50:58 | [CVE-2026-156333](https://nvd.nist.gov/vuln/detail/CVE-2026-156333) | Medium | 4.8 | SQLite before 3.55.0 with FTS3 or FTS4 enabled contains a memory leak in fts3EvalDeferredPhrase() in ext/fts3/fts3.c th… |
| 2026-12-21 09:50:58 | [CVE-2026-156334](https://nvd.nist.gov/vuln/detail/CVE-2026-156334) | Medium | 6.8 | SQLite before 3.55.0 with FTS3 or FTS4 enabled contains a divide by zero vulnerability in fts3EvalAverageDocsize() that… |
| 2026-12-21 09:50:59 | [CVE-2026-156335](https://nvd.nist.gov/vuln/detail/CVE-2026-156335) | Medium | 6.9 | SQLite before 3.55.0 built with SQLITE_ENABLE_HIDDEN_COLUMNS contains a heap buffer over-read in sqlite3Insert() caused… |
| 2026-12-21 09:50:59 | [CVE-2026-156392](https://nvd.nist.gov/vuln/detail/CVE-2026-156392) | High | 7.3 | FFmpeg 4.2 through 9.1 contains a use-after-free vulnerability in libavfilter/vf_nlmeans_opencl.c, where the CL_RELEASE… |
| 2026-12-21 09:50:59 | [CVE-2026-156393](https://nvd.nist.gov/vuln/detail/CVE-2026-156393) | Low | 2.0 | FFmpeg 4.2 through 9.1 contains a use of uninitialized memory vulnerability in filter() in libavfilter/vf_yadif_cuda.c… |
| 2026-12-21 09:50:59 | [CVE-2026-156394](https://nvd.nist.gov/vuln/detail/CVE-2026-156394) | Low | 2.0 | FFmpeg 5.1 through 9.1 contains a use of uninitialized memory vulnerability in remap_opencl_process_frame() in libavfil… |
| 2026-12-21 09:50:59 | [CVE-2026-156395](https://nvd.nist.gov/vuln/detail/CVE-2026-156395) | Medium | 5.8 | FFmpeg 8.1 through 9.1 contains an out-of-bounds read vulnerability in the debayer compute shader in libavfilter/vulkan… |
| 2026-12-21 09:51:00 | [CVE-2026-156396](https://nvd.nist.gov/vuln/detail/CVE-2026-156396) | Medium | 5.8 | FFmpeg 4.3 through 9.1 contains a use of uninitialized variable vulnerability in filter_frame() in libavfilter/vf_desha… |
| 2026-12-21 09:51:00 | [CVE-2026-156397](https://nvd.nist.gov/vuln/detail/CVE-2026-156397) | Low | 2.0 | FFmpeg 6.1 through 9.1 contains a use of uninitialized memory vulnerability in filter() in libavfilter/vf_bwdif_cuda.c… |
| 2026-12-21 09:51:00 | [CVE-2026-156398](https://nvd.nist.gov/vuln/detail/CVE-2026-156398) | High | 7.3 | FFmpeg 4.3 through 9.1 contains a free of an uninitialized pointer vulnerability in libavfilter/vf_deshake_opencl.c, wh… |
| 2026-12-21 09:51:00 | [CVE-2026-156399](https://nvd.nist.gov/vuln/detail/CVE-2026-156399) | Medium | 5.8 | FFmpeg 6.0 through 9.1 contains an out-of-bounds write vulnerability in the bilateral_cuda filter in libavfilter/vf_bil… |
| 2026-12-21 09:51:01 | [CVE-2026-156400](https://nvd.nist.gov/vuln/detail/CVE-2026-156400) | Medium | 5.8 | FFmpeg 6.0 through 9.1 contains an out-of-bounds write vulnerability in conv_cuda_convert() in libavfilter/vf_colorspac… |
| 2026-12-21 09:51:01 | [CVE-2026-156401](https://nvd.nist.gov/vuln/detail/CVE-2026-156401) | High | 7.3 | FFmpeg 5.1 through 9.1 contains a stack buffer overflow vulnerability in cudachromakey_process_internal() in libavfilte… |
| 2026-12-21 09:51:01 | [CVE-2026-156402](https://nvd.nist.gov/vuln/detail/CVE-2026-156402) | High | 7.3 | FFmpeg 5.1 through 9.1 contains a heap buffer overflow vulnerability in audio_frame() in libavfilter/src_avsynctest.c t… |
| 2026-12-21 09:51:01 | [CVE-2026-156403](https://nvd.nist.gov/vuln/detail/CVE-2026-156403) | Medium | 5.8 | FFmpeg 5.1 through 9.1 contains a heap out-of-bounds read vulnerability in filter_frame() in libavfilter/af_crossfeed.c… |
| 2026-12-21 09:51:01 | [CVE-2026-156404](https://nvd.nist.gov/vuln/detail/CVE-2026-156404) | High | 7.3 | FFmpeg 5.1 through 9.1 contains a heap buffer overflow vulnerability in config_input() in libavfilter/vf_siti.c that si… |
| 2026-12-21 09:51:02 | [CVE-2026-156406](https://nvd.nist.gov/vuln/detail/CVE-2026-156406) | Medium | 5.8 | FFmpeg 4.2 through 9.1 contains an out-of-bounds read vulnerability in filter_channel() in libavfilter/af_anlmdn.c that… |
| 2026-12-21 09:51:02 | [CVE-2026-156407](https://nvd.nist.gov/vuln/detail/CVE-2026-156407) | Medium | 6.9 | FFmpeg 5.0 through 9.1 contains a heap out-of-bounds read vulnerability in the 32-bit float blur function in libavfilte… |
| 2026-12-21 09:51:02 | [CVE-2026-156408](https://nvd.nist.gov/vuln/detail/CVE-2026-156408) | High | 7.3 | FFmpeg 4.1 through 9.1 contains a heap buffer overflow vulnerability in config_props() in libavfilter/vf_lensfun.c that… |
| 2026-12-21 09:51:02 | [CVE-2026-156409](https://nvd.nist.gov/vuln/detail/CVE-2026-156409) | Medium | 5.8 | FFmpeg 8.0 through 9.1 contains an out-of-bounds read vulnerability in the AVX2 blackdetect functions in libavfilter/x8… |
| 2026-12-21 09:51:02 | [CVE-2026-156405](https://nvd.nist.gov/vuln/detail/CVE-2026-156405) | High | 7.3 | FFmpeg through 9.1 contains a heap buffer overflow vulnerability in init_segment() in libavfilter/af_afir.c that alloca… |
| 2026-12-21 09:51:03 | [CVE-2026-156410](https://nvd.nist.gov/vuln/detail/CVE-2026-156410) | High | 7.3 | FFmpeg 5.0 through 9.1 contains a heap buffer overflow vulnerability in filter_frame() in libavfilter/af_asoftclip.c th… |
| 2026-12-21 09:51:03 | [CVE-2026-156411](https://nvd.nist.gov/vuln/detail/CVE-2026-156411) | Medium | 5.8 | FFmpeg through 9.1 contains a heap out-of-bounds read vulnerability in find_block_motion() in libavfilter/vf_deshake.c… |
| 2026-12-21 09:51:03 | [CVE-2026-156412](https://nvd.nist.gov/vuln/detail/CVE-2026-156412) | Medium | 6.9 | FFmpeg through 9.1 contains a heap out-of-bounds read vulnerability in find_motion() in libavfilter/vf_deshake.c that e… |
| 2026-12-21 09:51:03 | [CVE-2026-156413](https://nvd.nist.gov/vuln/detail/CVE-2026-156413) | Medium | 6.9 | FFmpeg 5.0 through 9.1 contains a heap out-of-bounds read vulnerability in activate() in libavfilter/f_segment.c that k… |
| 2026-12-21 09:51:03 | [CVE-2026-156414](https://nvd.nist.gov/vuln/detail/CVE-2026-156414) | High | 8.5 | FFmpeg 5.0 through 9.1 contains a heap out-of-bounds read and write vulnerability in compute_min_row() and compute_max_… |
| 2026-12-21 09:51:04 | [CVE-2026-156415](https://nvd.nist.gov/vuln/detail/CVE-2026-156415) | Medium | 6.8 | FFmpeg 4.0 through 9.1 contains an uncontrolled recursion vulnerability in load_colormap() in libavfilter/vf_paletteuse… |
| 2026-12-21 09:51:04 | [CVE-2026-156416](https://nvd.nist.gov/vuln/detail/CVE-2026-156416) | High | 7.3 | FFmpeg 5.1 through 9.1 contains a heap out-of-bounds write vulnerability in blurdetect_config_input() in libavfilter/vf… |
| 2026-12-21 09:51:04 | [CVE-2026-156417](https://nvd.nist.gov/vuln/detail/CVE-2026-156417) | High | 7.3 | FFmpeg 8.0 through 9.1 contains a heap buffer overflow vulnerability in filter_frame() in libavfilter/af_whisper.c that… |
| 2026-12-21 09:51:04 | [CVE-2026-156418](https://nvd.nist.gov/vuln/detail/CVE-2026-156418) | Low | 2.0 | FFmpeg 8.0 through 9.1 contains an improper output encoding vulnerability in run_transcription() in libavfilter/af_whis… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
