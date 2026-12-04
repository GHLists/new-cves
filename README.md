# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 02:18 UTC

New CVEs published between 2026-12-04 01:28 UTC and 2026-12-04 02:18 UTC.

[Full CSV](data/new-cves-2026-12-04T02-18-31-616107Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 02:16:57 | [CVE-2026-132810](https://nvd.nist.gov/vuln/detail/CVE-2026-132810) | Medium | 5.4 | In OpenStack Nova before 34.0.1, unauthorized access to a volume can occur after a hard reboot or start of a volume bac… |
| 2026-12-04 02:16:58 | [CVE-2026-141488](https://nvd.nist.gov/vuln/detail/CVE-2026-141488) | Critical | 9.2 | The AIDB MCP endpoint (edb-endpoints) in AIDB 7.7.0 through 7.8.0 authenticates HTTP Basic credentials by opening a Pos… |
| 2026-12-04 02:16:58 | [CVE-2026-144567](https://nvd.nist.gov/vuln/detail/CVE-2026-144567) | Medium | 6.3 | web3.py 7.15.0 through 7.16.0 and 8.0.0b2 through 8.0.0 contains a server-side request forgery vulnerability in ccip_ur… |
| 2026-12-04 02:16:58 | [CVE-2026-144568](https://nvd.nist.gov/vuln/detail/CVE-2026-144568) | Medium | 6.9 | NervJS taro-css-to-react-native through 4.3.3 contains a prototype pollution vulnerability that allows attackers to mod… |
| 2026-12-04 02:16:58 | [CVE-2026-144569](https://nvd.nist.gov/vuln/detail/CVE-2026-144569) | Medium | 6.9 | NervJS taro-css-to-react-native through 4.3.3 contains a regular expression denial of service vulnerability in transfor… |
| 2026-12-04 02:16:58 | [CVE-2026-144570](https://nvd.nist.gov/vuln/detail/CVE-2026-144570) | Medium | 5.3 | Infracost before 0.10.52 contains a path traversal vulnerability in app mode that allows pull request authors to load f… |
| 2026-12-04 02:16:59 | [CVE-2026-144571](https://nvd.nist.gov/vuln/detail/CVE-2026-144571) | Medium | 5.3 | Payload 3.86.0 before 3.94.2 and 4.0.0-beta.1 before 4.0.0-beta.12 contains an access control bypass in the MongoDB ada… |
| 2026-12-04 02:16:59 | [CVE-2026-144572](https://nvd.nist.gov/vuln/detail/CVE-2026-144572) | High | 8.7 | @libp2p/kad-dht through 16.4.11 contains a record validation bypass in verifyRecord that allows unauthenticated remote… |
| 2026-12-04 02:16:59 | [CVE-2026-144573](https://nvd.nist.gov/vuln/detail/CVE-2026-144573) | Medium | 6.3 | Jazzband tablib through 3.11.0 contains a TeX injection vulnerability that allows attackers to inject TeX commands by s… |
| 2026-12-04 02:16:59 | [CVE-2026-144574](https://nvd.nist.gov/vuln/detail/CVE-2026-144574) | High | 8.7 | geopy through 2.5.0 contains a regular expression denial of service vulnerability in Point.from_string() that allows re… |
| 2026-12-04 02:16:59 | [CVE-2026-144575](https://nvd.nist.gov/vuln/detail/CVE-2026-144575) | Medium | 6.9 | rembg through 2.0.88 contains a server-side request forgery filter bypass that allows unauthenticated attackers to reac… |
| 2026-12-04 02:17:00 | [CVE-2026-144576](https://nvd.nist.gov/vuln/detail/CVE-2026-144576) | High | 8.5 | PDM through 2.29.8 contains a code execution vulnerability that allows malicious repositories to run scripts by shippin… |
| 2026-12-04 02:17:00 | [CVE-2026-144577](https://nvd.nist.gov/vuln/detail/CVE-2026-144577) | Medium | 5.3 | Fabric.js through 7.4.0 contains a cross-site scripting vulnerability that allows attackers to inject markup into expor… |
| 2026-12-04 02:17:00 | [CVE-2026-144578](https://nvd.nist.gov/vuln/detail/CVE-2026-144578) | Medium | 5.7 | Dynaconf 3.2.13 through 3.3.5 contains an object-graph traversal vulnerability in _format_formatter() that allows attac… |
| 2026-12-04 02:17:00 | [CVE-2026-144579](https://nvd.nist.gov/vuln/detail/CVE-2026-144579) | Critical | 9.2 | curl_cffi 0.15.0 through 0.17.0 contains a server-side request forgery protection bypass in allow_redirects='safe' mode… |
| 2026-12-04 02:17:01 | [CVE-2026-144580](https://nvd.nist.gov/vuln/detail/CVE-2026-144580) | Medium | 6.9 | protobufjs through 8.8.1 contains a denial of service vulnerability that allows attackers to break generated code by su… |
| 2026-12-04 02:17:01 | [CVE-2026-144581](https://nvd.nist.gov/vuln/detail/CVE-2026-144581) | Low | 2.3 | validator.js 13.15.22 through 13.15.35 contains a protocols allowlist bypass in isURL() that misparses javascript: URLs… |
| 2026-12-04 02:17:01 | [CVE-2026-144582](https://nvd.nist.gov/vuln/detail/CVE-2026-144582) | Medium | 5.3 | validator.js through 13.15.35 contains a host validation bypass vulnerability in isURL() that allows attackers to evade… |
| 2026-12-04 02:17:01 | [CVE-2026-144583](https://nvd.nist.gov/vuln/detail/CVE-2026-144583) | Medium | 5.3 | GROWI before 7.5.3 contains an authorization bypass vulnerability that allows authenticated users to modify restricted… |
| 2026-12-04 02:17:01 | [CVE-2026-144584](https://nvd.nist.gov/vuln/detail/CVE-2026-144584) | High | 7.1 | Veops CMDB through 2.6.2 contains a missing authorization vulnerability in CIPasswordView that allows authenticated low… |
| 2026-12-04 02:17:02 | [CVE-2026-144585](https://nvd.nist.gov/vuln/detail/CVE-2026-144585) | High | 7.1 | Veops CMDB through 2.6.2 contains a missing authorization vulnerability that allows authenticated users to create or ov… |
| 2026-12-04 02:17:02 | [CVE-2026-144586](https://nvd.nist.gov/vuln/detail/CVE-2026-144586) | High | 7.2 | LangBot through 4.11.9 contains a symlink following vulnerability in MCP stdio workspace staging that allows sandboxed… |
| 2026-12-04 02:17:02 | [CVE-2026-144587](https://nvd.nist.gov/vuln/detail/CVE-2026-144587) | Medium | 6.8 | Graphify 0.9.70 through 0.9.126 contains a file disclosure vulnerability that allows attackers to read local host files… |
| 2026-12-04 02:17:02 | [CVE-2026-144588](https://nvd.nist.gov/vuln/detail/CVE-2026-144588) | High | 8.6 | turbo-graph 2.8.9 before 3.0.0 contains a cross-site request forgery vulnerability that allows malicious web pages to r… |
| 2026-12-04 02:17:02 | [CVE-2026-144589](https://nvd.nist.gov/vuln/detail/CVE-2026-144589) | Medium | 5.3 | turbo-graph before 3.0.0 contains an argument injection vulnerability that allows remote attackers to inject turbo opti… |
| 2026-12-04 02:17:03 | [CVE-2026-144590](https://nvd.nist.gov/vuln/detail/CVE-2026-144590) | High | 8.7 | adm-zip through 0.6.1 contains a denial of service vulnerability that allows remote attackers to crash Node.js processe… |
| 2026-12-04 02:17:03 | [CVE-2026-144591](https://nvd.nist.gov/vuln/detail/CVE-2026-144591) | High | 8.9 | PhpSpreadsheet through 5.12.0 contains a server-side request forgery vulnerability that allows attackers to reach inter… |
| 2026-12-04 02:17:03 | [CVE-2026-144592](https://nvd.nist.gov/vuln/detail/CVE-2026-144592) | Medium | 6.3 | PrivateBin through 2.1.1 contains a race condition vulnerability in Paste::get() that allows a burn-after-reading paste… |
| 2026-12-04 02:17:03 | [CVE-2026-144593](https://nvd.nist.gov/vuln/detail/CVE-2026-144593) | High | 7.1 | Stoatchat through 0.16.5 contains a resource leak in CoalescionService::insert_and_execute() that allows authenticated… |
| 2026-12-04 02:17:03 | [CVE-2026-144594](https://nvd.nist.gov/vuln/detail/CVE-2026-144594) | Medium | 5.3 | Mealie 3.22.0 through 3.32.0 contains a server-side request forgery vulnerability that allows authenticated users to by… |
| 2026-12-04 02:17:04 | [CVE-2026-144595](https://nvd.nist.gov/vuln/detail/CVE-2026-144595) | Medium | 5.3 | Tandoor Recipes before 2.7.3 contains an authorization bypass vulnerability that allows authenticated space owners to m… |
| 2026-12-04 02:17:04 | [CVE-2026-144596](https://nvd.nist.gov/vuln/detail/CVE-2026-144596) | Medium | 6.9 | Logto through 1.46.0 contains an SQL injection vulnerability in findUserByIdentity and hasUserWithIdentity that allows… |
| 2026-12-04 02:17:04 | [CVE-2026-144597](https://nvd.nist.gov/vuln/detail/CVE-2026-144597) | Medium | 5.3 | OpenCTI before 7.261103.0, 7.260811.0-lts.2, and 7.260309.0-lts.9 contains an open redirect vulnerability that allows r… |
| 2026-12-04 02:17:04 | [CVE-2026-144598](https://nvd.nist.gov/vuln/detail/CVE-2026-144598) | Critical | 9.2 | Homebox 0.22.0-rc.2 through 0.27.1 contains an authentication bypass vulnerability in UserService.LoginOIDC that allows… |
| 2026-12-04 02:17:04 | [CVE-2026-144599](https://nvd.nist.gov/vuln/detail/CVE-2026-144599) | High | 7.4 | Squidex through 7.24.0 contains an improper authorization vulnerability that allows authenticated users to capture cont… |
| 2026-12-04 02:17:05 | [CVE-2026-144600](https://nvd.nist.gov/vuln/detail/CVE-2026-144600) | High | 7.1 | Tekton Pipelines through 1.19.0 contains a denial of service vulnerability that allows users who can create TaskRuns or… |
| 2026-12-04 02:17:05 | [CVE-2026-144601](https://nvd.nist.gov/vuln/detail/CVE-2026-144601) | High | 7.1 | pg_hint_plan through 1.9.0 contains an uncontrolled recursion vulnerability in parse_parentheses_Leading_in that allows… |
| 2026-12-04 02:17:05 | [CVE-2026-144602](https://nvd.nist.gov/vuln/detail/CVE-2026-144602) | High | 7.1 | pgRouting through 4.0.3 contains a NULL pointer dereference vulnerability in pgr_turnRestrictedPath that allows databas… |
| 2026-12-04 02:17:05 | [CVE-2026-144603](https://nvd.nist.gov/vuln/detail/CVE-2026-144603) | High | 7.2 | PostGIS before 3.7.0 contains an integer overflow vulnerability in rt_raster_generate_new_band that allows authenticate… |
| 2026-12-04 02:17:05 | [CVE-2026-144604](https://nvd.nist.gov/vuln/detail/CVE-2026-144604) | High | 7.1 | PostGIS through 3.7.0 contains an out-of-bounds read vulnerability in RASTER_reclass that allows low-privileged databas… |
| 2026-12-04 02:17:06 | [CVE-2026-144605](https://nvd.nist.gov/vuln/detail/CVE-2026-144605) | Medium | 5.3 | PostGIS through 3.7.0 contains an out-of-bounds read vulnerability in rtpg_chartrim that allows low-privileged database… |
| 2026-12-04 02:17:06 | [CVE-2026-144606](https://nvd.nist.gov/vuln/detail/CVE-2026-144606) | Medium | 6.8 | Arq Backup for Windows before 7.50.0.0 contains an insecure permissions vulnerability that allows local non-administrat… |
| 2026-12-04 02:17:06 | [CVE-2026-144607](https://nvd.nist.gov/vuln/detail/CVE-2026-144607) | High | 8.7 | Tencent WeKnora 0.3.2 through 0.9.1 contains an incorrect authorization vulnerability that allows any self-registered t… |
| 2026-12-04 02:17:06 | [CVE-2026-144608](https://nvd.nist.gov/vuln/detail/CVE-2026-144608) | Medium | 5.3 | fuint through commit 567e2c8 contains an insecure direct object reference vulnerability that allows authenticated staff… |
| 2026-12-04 02:17:07 | [CVE-2026-144609](https://nvd.nist.gov/vuln/detail/CVE-2026-144609) | Medium | 6.9 | fuint through commit 567e2c8 contains an insecure direct object reference vulnerability that allows merchant-scoped adm… |
| 2026-12-04 02:17:07 | [CVE-2026-144610](https://nvd.nist.gov/vuln/detail/CVE-2026-144610) | Medium | 5.1 | Fuint through commit 567e2c8 contains an insecure direct object reference vulnerability that allows authenticated merch… |
| 2026-12-04 02:17:07 | [CVE-2026-144611](https://nvd.nist.gov/vuln/detail/CVE-2026-144611) | High | 8.6 | modified eCommerce Shopsoftware through 3.3.0 contains an SQL injection vulnerability that allows authenticated adminis… |
| 2026-12-04 02:17:07 | [CVE-2026-144612](https://nvd.nist.gov/vuln/detail/CVE-2026-144612) | Medium | 5.1 | modified eCommerce Shopsoftware through 3.3.0 contains a path traversal vulnerability in the download action of admin/l… |
| 2026-12-04 02:17:07 | [CVE-2026-144613](https://nvd.nist.gov/vuln/detail/CVE-2026-144613) | Medium | 6.9 | Hydrogen Calendar Embeds plugin for WordPress before 3.0.5 contains an unauthenticated server-side request forgery vuln… |
| 2026-12-04 02:17:08 | [CVE-2026-144614](https://nvd.nist.gov/vuln/detail/CVE-2026-144614) | Medium | 5.3 | Seafile Server before 13.0.30 and 14.0.0 before 14.0.11 contains an unverified block overwrite vulnerability in the syn… |
| 2026-12-04 02:17:08 | [CVE-2026-144615](https://nvd.nist.gov/vuln/detail/CVE-2026-144615) | Medium | 6.3 | System.Linq.Dynamic.Core before 1.8.0 contains a method accessibility check bypass in ExpressionParser.TryParseEnumerab… |
| 2026-12-04 02:17:09 | [CVE-2026-144616](https://nvd.nist.gov/vuln/detail/CVE-2026-144616) | Medium | 6.0 | Axios before 0.36.0 and 1.x before 1.22.0 contains an allowAbsoluteUrls bypass in combineURLs() that allows attackers t… |
| 2026-12-04 02:17:09 | [CVE-2026-144617](https://nvd.nist.gov/vuln/detail/CVE-2026-144617) | High | 8.2 | Traccar 6.13.0 before 6.18.0 contains a denial of service vulnerability that allows remote attackers knowing a register… |
| 2026-12-04 02:17:09 | [CVE-2026-144618](https://nvd.nist.gov/vuln/detail/CVE-2026-144618) | Medium | 5.3 | Traccar 5.5 before 6.18.0 contains a login field collision vulnerability in LoginService.login that allows authenticate… |
| 2026-12-04 02:17:09 | [CVE-2026-144619](https://nvd.nist.gov/vuln/detail/CVE-2026-144619) | Low | 2.3 | Traccar 5.9 before 6.18.0 contains an XML injection vulnerability in HttpSmsClient.prepareValue that allows authenticat… |
| 2026-12-04 02:17:09 | [CVE-2026-144620](https://nvd.nist.gov/vuln/detail/CVE-2026-144620) | Medium | 6.0 | Chatwoot before 4.20.2 contains an information disclosure vulnerability that allows account administrators to read syst… |
| 2026-12-04 02:17:10 | [CVE-2026-144621](https://nvd.nist.gov/vuln/detail/CVE-2026-144621) | Medium | 5.3 | BISHENG through 3.0.2 and 3.1.0-beta1 contains a server-side request forgery vulnerability that allows authenticated us… |
| 2026-12-04 02:17:10 | [CVE-2026-144622](https://nvd.nist.gov/vuln/detail/CVE-2026-144622) | High | 8.7 | tusd before 2.10.3 contains an improper access control vulnerability in the gcsstore backend that allows unauthenticate… |
| 2026-12-04 02:17:10 | [CVE-2026-144623](https://nvd.nist.gov/vuln/detail/CVE-2026-144623) | High | 8.2 | Micronaut core HTTP client 4.10.24 through 4.10.37 and 5.0.1 through 5.3.0 contains a credential leak vulnerability tha… |
| 2026-12-04 02:17:10 | [CVE-2026-144624](https://nvd.nist.gov/vuln/detail/CVE-2026-144624) | Medium | 6.9 | Remarkable through 2.0.1 contains a quadratic-time denial of service vulnerability in the autolink inline rule that all… |
| 2026-12-04 02:17:10 | [CVE-2026-144660](https://nvd.nist.gov/vuln/detail/CVE-2026-144660) | Medium | 6.0 | Nextcloud Android app 3.33.0 through 33.0.1 resets the password of a password-protected share to a fixed string when th… |
| 2026-12-04 02:17:11 | [CVE-2026-144661](https://nvd.nist.gov/vuln/detail/CVE-2026-144661) | Low | 2.1 | Bitwarden browser extension before 2026.2.0 contains an origin validation error in isValidRpId() in libs/common/src/pla… |
| 2026-12-04 02:17:11 | [CVE-2026-144662](https://nvd.nist.gov/vuln/detail/CVE-2026-144662) | Medium | 5.9 | MariaDB Server before 10.6.26, 10.7 through 10.11.x before 10.11.17, 11.0 through 11.4.x before 11.4.11, 11.5 through 1… |
| 2026-12-04 02:17:11 | [CVE-2026-144663](https://nvd.nist.gov/vuln/detail/CVE-2026-144663) | High | 7.7 | MariaDB Server before 10.6.25, 10.7 through 10.11.x before 10.11.16, 11.0 through 11.4.x before 11.4.10, 11.5 through 1… |
| 2026-12-04 02:17:11 | [CVE-2026-144664](https://nvd.nist.gov/vuln/detail/CVE-2026-144664) | Medium | 6.0 | MariaDB Server before 10.6.25, 10.7 through 10.11.x before 10.11.16, 11.0 through 11.4.x before 11.4.10, 11.5 through 1… |
| 2026-12-04 02:17:11 | [CVE-2026-144665](https://nvd.nist.gov/vuln/detail/CVE-2026-144665) | High | 8.6 | Supabase Studio before commit 0433eeb5f5cc (supabase/studio Docker image before 2026.06.01-sha-a4334a2) contains an SQL… |
| 2026-12-04 02:17:12 | [CVE-2026-144666](https://nvd.nist.gov/vuln/detail/CVE-2026-144666) | Medium | 6.0 | AsyncSSH before 2.24.2 contains an arbitrary file write vulnerability in the SCP client that allows malicious servers t… |
| 2026-12-04 02:17:12 | [CVE-2026-144667](https://nvd.nist.gov/vuln/detail/CVE-2026-144667) | Low | 2.3 | Immich before 3.4.0 contains an information disclosure vulnerability that allows shared-link key holders to confirm own… |
| 2026-12-04 02:17:12 | [CVE-2026-144668](https://nvd.nist.gov/vuln/detail/CVE-2026-144668) | Medium | 6.3 | Pixelfed through 0.15.2 contains an improper authentication vulnerability in DeleteWorker::verifySignature that allows… |
| 2026-12-04 02:17:12 | [CVE-2026-144669](https://nvd.nist.gov/vuln/detail/CVE-2026-144669) | High | 7.1 | Combodo iTop through 3.3.0-1 contains an SQL injection vulnerability that allows authenticated back-office users to inj… |
| 2026-12-04 02:17:12 | [CVE-2026-144670](https://nvd.nist.gov/vuln/detail/CVE-2026-144670) | Medium | 5.3 | OrchardCore through 3.0.1 contains a missing authorization vulnerability in the POST api/content endpoint that allows a… |
| 2026-12-04 02:17:13 | [CVE-2026-144671](https://nvd.nist.gov/vuln/detail/CVE-2026-144671) | Medium | 5.3 | OrchardCore 3.0.0 through 3.0.1 contains an incorrect authorization vulnerability in AttachedMediaFieldHandler.ClonedAs… |
| 2026-12-04 02:17:13 | [CVE-2026-144672](https://nvd.nist.gov/vuln/detail/CVE-2026-144672) | Medium | 6.1 | Kolibri through 0.19.5 contains a path traversal vulnerability that allows malicious channel sources to write or delete… |
| 2026-12-04 02:17:13 | [CVE-2026-144673](https://nvd.nist.gov/vuln/detail/CVE-2026-144673) | High | 8.6 | UVdesk core-framework through 1.1.7 contains a privilege escalation vulnerability that allows agents with the agent-man… |
| 2026-12-04 02:17:13 | [CVE-2026-144674](https://nvd.nist.gov/vuln/detail/CVE-2026-144674) | High | 7.2 | UVdesk core-framework through 1.1.7 contains a missing authorization vulnerability in EmailSettingsXHR::updateSettingsX… |
| 2026-12-04 02:17:13 | [CVE-2026-144675](https://nvd.nist.gov/vuln/detail/CVE-2026-144675) | High | 7.1 | UVdesk core-framework through 1.1.7 contains a missing authorization vulnerability in TicketXHR::generateCustomerPublic… |
| 2026-12-04 02:17:14 | [CVE-2026-144676](https://nvd.nist.gov/vuln/detail/CVE-2026-144676) | Medium | 5.3 | Deluge 2.1.0 through 2.2.0 contains a stored cross-site scripting vulnerability that allows remote tracker operators to… |
| 2026-12-04 02:17:14 | [CVE-2026-144677](https://nvd.nist.gov/vuln/detail/CVE-2026-144677) | High | 8.3 | Flagsmith 2.215.0 through 2.297.1 contains a credential exposure vulnerability that allows organisation members to leak… |
| 2026-12-04 02:17:14 | [CVE-2026-144678](https://nvd.nist.gov/vuln/detail/CVE-2026-144678) | Medium | 5.3 | Flagsmith through 2.297.1 contains an authorization bypass vulnerability that allows authenticated users to link extern… |
| 2026-12-04 02:17:14 | [CVE-2026-144679](https://nvd.nist.gov/vuln/detail/CVE-2026-144679) | High | 8.3 | Thanos through 0.42.5 contains a path traversal vulnerability in Receive that allows unauthenticated remote-write clien… |
| 2026-12-04 02:17:14 | [CVE-2026-144680](https://nvd.nist.gov/vuln/detail/CVE-2026-144680) | Medium | 5.3 | Thanos through 0.42.5 contains an authorization bypass vulnerability in Query that allows authenticated tenants to read… |
| 2026-12-04 02:17:14 | [CVE-2026-144681](https://nvd.nist.gov/vuln/detail/CVE-2026-144681) | Medium | 5.3 | Pydio Cells through 5.1.1 contains an insufficient session expiration vulnerability in the WebDAV BasicAuthenticator th… |
| 2026-12-04 02:17:15 | [CVE-2026-144682](https://nvd.nist.gov/vuln/detail/CVE-2026-144682) | Medium | 5.3 | Pydio Cells through 5.1.1 contains an authorization flaw in the POST /a/user-meta/search endpoint that never checks whe… |
| 2026-12-04 02:17:15 | [CVE-2026-144683](https://nvd.nist.gov/vuln/detail/CVE-2026-144683) | High | 7.1 | plv8 through 3.2.5 contains an unbounded stack allocation vulnerability in GetJsonbValue that allows low-privileged dat… |
| 2026-12-04 02:17:15 | [CVE-2026-144684](https://nvd.nist.gov/vuln/detail/CVE-2026-144684) | High | 8.2 | postcss-selector-parser before 6.1.6 and 7.x before 7.1.8 contains a denial of service vulnerability that allows remote… |
| 2026-12-04 02:17:15 | [CVE-2026-144685](https://nvd.nist.gov/vuln/detail/CVE-2026-144685) | Medium | 5.1 | GitBucket through 4.48.0 contains a stored cross-site scripting vulnerability that allows authenticated users to execut… |
| 2026-12-04 02:17:15 | [CVE-2026-80215](https://nvd.nist.gov/vuln/detail/CVE-2026-80215) | High | 7.4 | Mahara before 25.04.8 and 26.04.2 has a weak password recovery mechanism for a forgotten password. |
| 2026-12-04 02:17:16 | [CVE-2026-88713](https://nvd.nist.gov/vuln/detail/CVE-2026-88713) | Low | 2.8 | vexa.ai Vexa before 0.12.27 does not refuse a deployment-internal host, i.e., one that only the server in question can… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
