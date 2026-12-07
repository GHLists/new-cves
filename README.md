# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-07 16:18 UTC

New CVEs published between 2026-12-07 15:18 UTC and 2026-12-07 16:18 UTC.

[Full CSV](data/new-cves-2026-12-07T16-18-33-770862Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-07 15:22:03 | [CVE-2025-59173](https://nvd.nist.gov/vuln/detail/CVE-2025-59173) | High | 8.6 | Ericsson Core Network Operations Manager (CNOM) versions prior to 2.7 contain an External Control of File Name or Path… |
| 2026-12-07 15:22:03 | [CVE-2026-103170](https://nvd.nist.gov/vuln/detail/CVE-2026-103170) | Medium | 6.5 | The Login Management Export function in HCL AppScan Standard may expose sensitive information from login workflows in e… |
| 2026-12-07 15:22:09 | [CVE-2026-133538](https://nvd.nist.gov/vuln/detail/CVE-2026-133538) | Critical | 9.8 | Mogh Tech's Komodo, versions 1.13.0 through 2.3.4, ships with a published default value for the secret used to sign log… |
| 2026-12-07 15:22:09 | [CVE-2026-133539](https://nvd.nist.gov/vuln/detail/CVE-2026-133539) | Critical | 9.8 | Mogh Tech’s Komodo Periphery v1.19.5 does not require authentication on its HTTP JSON-RPC endpoint when no passkeys are… |
| 2026-12-07 15:22:09 | [CVE-2026-133540](https://nvd.nist.gov/vuln/detail/CVE-2026-133540) | High | 8.8 | Mogh Tech's Komodo v2.3.4 and earlier versions do not properly escape four user-supplied Deployment settings before pla… |
| 2026-12-07 15:22:09 | [CVE-2026-133541](https://nvd.nist.gov/vuln/detail/CVE-2026-133541) | High | 8.8 | Mogh Tech's Komodo v2.3.4 and earlier versions do not properly validate the branch name passed to git when cloning a Re… |
| 2026-12-07 15:22:10 | [CVE-2026-133542](https://nvd.nist.gov/vuln/detail/CVE-2026-133542) | Medium | 6.1 | Mogh Tech's Komodo v2.3.4 and earlier versions contain a DOM-based cross-site scripting vulnerability on the login page… |
| 2026-12-07 15:22:10 | [CVE-2026-133543](https://nvd.nist.gov/vuln/detail/CVE-2026-133543) | Medium | 6.8 | Mogh Tech's Komodo v2.3.4 and earlier versions send login tokens in cleartext (CWE-319) when Core is exposed over plain… |
| 2026-12-07 15:22:10 | [CVE-2026-133544](https://nvd.nist.gov/vuln/detail/CVE-2026-133544) | Medium | 4.8 | Mogh Tech's Komodo v2.3.4 and earlier versions have no way to revoke an individual login token or session (CWE-613). Ch… |
| 2026-12-07 15:22:10 | [CVE-2026-133546](https://nvd.nist.gov/vuln/detail/CVE-2026-133546) | Medium | 4.3 | Mogh Tech's Komodo v2.3.4 and earlier versions do not apply the enabled-user check to the account-management API (CWE-8… |
| 2026-12-07 15:22:12 | [CVE-2026-138024](https://nvd.nist.gov/vuln/detail/CVE-2026-138024) | High | 8.7 | In Eclipse Amlen versions before 1.1.1, the HTTP framer stores the `Content-Length` request header in a signed 32-bit i… |
| 2026-12-07 15:22:12 | [CVE-2026-138025](https://nvd.nist.gov/vuln/detail/CVE-2026-138025) | Medium | 6.3 | In Eclipse Amlen versions before 1.1.1, when external LDAP authentication is enabled, the LDAP escaping helpers `ism_ad… |
| 2026-12-07 15:22:28 | [CVE-2026-144133](https://nvd.nist.gov/vuln/detail/CVE-2026-144133) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in TMS IvyForms ivyforms al… |
| 2026-12-07 15:22:28 | [CVE-2026-144134](https://nvd.nist.gov/vuln/detail/CVE-2026-144134) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in POSIMYTH Innovations UiC… |
| 2026-12-07 15:22:41 | [CVE-2026-145890](https://nvd.nist.gov/vuln/detail/CVE-2026-145890) | High | 8.9 | A security flaw has been discovered in D-Link DCS-6501LH 3.03.02. Affected by this vulnerability is the function RTSPSe… |
| 2026-12-07 15:22:41 | [CVE-2026-145891](https://nvd.nist.gov/vuln/detail/CVE-2026-145891) | Medium | 5.7 | A weakness has been identified in D-Link DCS-6501LH 3.03.02. Affected by this issue is the function ValidateAuthorizati… |
| 2026-12-07 15:22:41 | [CVE-2026-145892](https://nvd.nist.gov/vuln/detail/CVE-2026-145892) | Critical | 9.3 | A security vulnerability has been detected in D-Link DCS-6501LH 3.03.02. This affects the function ValidateAuthorizatio… |
| 2026-12-07 15:22:42 | [CVE-2026-145893](https://nvd.nist.gov/vuln/detail/CVE-2026-145893) | Critical | 9.3 | A vulnerability was detected in D-Link DCS-6501LH 3.03.02. This vulnerability affects the function ExecuteOneAccept of… |
| 2026-12-07 15:22:42 | [CVE-2026-145894](https://nvd.nist.gov/vuln/detail/CVE-2026-145894) | Critical | 9.3 | A flaw has been found in D-Link DCS-6501LH 3.03.02. This issue affects the function GetContentlen of the file aoni_ipc… |
| 2026-12-07 15:22:44 | [CVE-2026-146566](https://nvd.nist.gov/vuln/detail/CVE-2026-146566) | Medium | 5.5 | A flaw was found in sssd's Pluggable Authentication Modules (PAM) responder. A local, unprivileged user can exploit thi… |
| 2026-12-07 15:22:44 | [CVE-2026-146574](https://nvd.nist.gov/vuln/detail/CVE-2026-146574) | Medium | 6.1 | LastSignal from 1.1.0 before 1.2.0 contains an incorrect authorization vulnerability that allows attackers with mailbox… |
| 2026-12-07 15:22:45 | [CVE-2026-146575](https://nvd.nist.gov/vuln/detail/CVE-2026-146575) | Medium | 5.3 | Wallos 5.10.0 before 5.13.1 contains an insecure direct object reference vulnerability in endpoints/subscription/add.ph… |
| 2026-12-07 15:22:45 | [CVE-2026-146576](https://nvd.nist.gov/vuln/detail/CVE-2026-146576) | Medium | 5.3 | Budget Board before 3.9.4 contains a server-side request forgery vulnerability that allows authenticated users to make… |
| 2026-12-07 15:22:45 | [CVE-2026-146577](https://nvd.nist.gov/vuln/detail/CVE-2026-146577) | Medium | 5.3 | Bar Assistant before 6.16.0 contains a server-side request forgery vulnerability that allows authenticated users to mak… |
| 2026-12-07 15:22:45 | [CVE-2026-146578](https://nvd.nist.gov/vuln/detail/CVE-2026-146578) | High | 7.1 | Buggregator Trap before 1.26.0 contains a cross-site WebSocket hijacking vulnerability that allows remote attackers to… |
| 2026-12-07 15:22:45 | [CVE-2026-146579](https://nvd.nist.gov/vuln/detail/CVE-2026-146579) | High | 7.6 | Feathers @feathersjs/authentication-oauth from 5.0.40 before 5.0.53 contains an open redirect vulnerability in OAuthStr… |
| 2026-12-07 15:22:46 | [CVE-2026-146587](https://nvd.nist.gov/vuln/detail/CVE-2026-146587) | Medium | 6.9 | Netdata Agent through 2.13.0 contains a use-after-free vulnerability in query result formatting that allows unauthentic… |
| 2026-12-07 15:22:46 | [CVE-2026-146588](https://nvd.nist.gov/vuln/detail/CVE-2026-146588) | High | 8.2 | node-fetch through 3.3.2 contains a credential exposure vulnerability because isDomainOrSubdomain() in src/utils/is.js… |
| 2026-12-07 15:22:46 | [CVE-2026-146589](https://nvd.nist.gov/vuln/detail/CVE-2026-146589) | Medium | 5.3 | Dolibarr ERP CRM 21.0.0 before 24.0.2 contains a missing authorization vulnerability in core/ajax/mailtemplate.php that… |
| 2026-12-07 15:22:46 | [CVE-2026-146590](https://nvd.nist.gov/vuln/detail/CVE-2026-146590) | Medium | 5.3 | edge.js before 6.5.2 contains a cross-site scripting vulnerability that allows attackers to inject HTML attributes beca… |
| 2026-12-07 15:22:46 | [CVE-2026-146591](https://nvd.nist.gov/vuln/detail/CVE-2026-146591) | Medium | 6.9 | Simple Shopping Cart 5.1.2 through 5.3.5 contains a payment bypass vulnerability that allows unauthenticated visitors t… |
| 2026-12-07 15:22:47 | [CVE-2026-146592](https://nvd.nist.gov/vuln/detail/CVE-2026-146592) | Medium | 5.3 | Horde Mime_Viewer before 3.0.2 contains a cross-site scripting vulnerability that allows remote attackers to inject scr… |
| 2026-12-07 15:22:47 | [CVE-2026-146593](https://nvd.nist.gov/vuln/detail/CVE-2026-146593) | Low | 2.3 | FreeRDP before 3.34.0 contains a heap out-of-bounds read vulnerability in smartcard_Transmit_Call that allows malicious… |
| 2026-12-07 15:22:47 | [CVE-2026-146594](https://nvd.nist.gov/vuln/detail/CVE-2026-146594) | Medium | 6.1 | FreeRDP 2.0.0 before 3.34.0 contains a heap-based buffer overflow in freerdp_dsp_decode_mp3 that allows malicious RDP s… |
| 2026-12-07 15:22:47 | [CVE-2026-146595](https://nvd.nist.gov/vuln/detail/CVE-2026-146595) | High | 7.1 | Repowise 0.57.0 through 0.63.0 contains a credential disclosure vulnerability that allows repository-scoped token holde… |
| 2026-12-07 15:22:47 | [CVE-2026-146596](https://nvd.nist.gov/vuln/detail/CVE-2026-146596) | High | 7.2 | Chaterm 0.9.0 before 0.12.6 contains a path traversal vulnerability in handleCrossTransfer that allows malicious SFTP s… |
| 2026-12-07 15:22:48 | [CVE-2026-146597](https://nvd.nist.gov/vuln/detail/CVE-2026-146597) | High | 7.1 | Warpgate before 0.31.1 contains a memory exhaustion vulnerability that allows authenticated RDP clients to exhaust gate… |
| 2026-12-07 15:22:48 | [CVE-2026-146598](https://nvd.nist.gov/vuln/detail/CVE-2026-146598) | High | 7.1 | Warpgate before 0.31.1 contains a memory exhaustion vulnerability that allows authenticated RDP clients to exhaust gate… |
| 2026-12-07 15:22:48 | [CVE-2026-146599](https://nvd.nist.gov/vuln/detail/CVE-2026-146599) | Medium | 5.3 | Warpgate before 0.31.1 contains a resource exhaustion vulnerability that allows authenticated SSH users to grow gateway… |
| 2026-12-07 15:22:48 | [CVE-2026-146600](https://nvd.nist.gov/vuln/detail/CVE-2026-146600) | Medium | 6.9 | Warpgate before 0.31.1 contains a resource exhaustion vulnerability in _auth_publickey_offer that allows unauthenticate… |
| 2026-12-07 15:22:48 | [CVE-2026-146601](https://nvd.nist.gov/vuln/detail/CVE-2026-146601) | High | 7.2 | isomorphic-git before 1.45.1 contains an arbitrary file deletion vulnerability in applyTreeChanges that allows attacker… |
| 2026-12-07 15:22:49 | [CVE-2026-146602](https://nvd.nist.gov/vuln/detail/CVE-2026-146602) | High | 8.7 | CRMEB 5.2.0 through 6.0.0 contains an unauthenticated path traversal vulnerability in the POST /api/image_base64 endpoi… |
| 2026-12-07 15:22:49 | [CVE-2026-146603](https://nvd.nist.gov/vuln/detail/CVE-2026-146603) | High | 8.8 | CRMEB 4.4.2 through 6.0.0 contains an authentication bypass in the customer service login that only verifies passwords… |
| 2026-12-07 15:22:49 | [CVE-2026-146604](https://nvd.nist.gov/vuln/detail/CVE-2026-146604) | High | 8.7 | CRMEB 4.4.2 through 6.0.0 contains an unauthenticated sql injection vulnerability in the GET /api/store_list endpoint v… |
| 2026-12-07 15:22:49 | [CVE-2026-146605](https://nvd.nist.gov/vuln/detail/CVE-2026-146605) | Medium | 6.9 | CRMEB 6.0.0 contains an information disclosure vulnerability that allows unauthenticated attackers to read admin-only p… |
| 2026-12-07 15:22:49 | [CVE-2026-146606](https://nvd.nist.gov/vuln/detail/CVE-2026-146606) | Medium | 6.9 | CRMEB 4.4.2 before 8.0 contains an information disclosure vulnerability that allows unauthenticated attackers to read e… |
| 2026-12-07 15:22:50 | [CVE-2026-146607](https://nvd.nist.gov/vuln/detail/CVE-2026-146607) | Critical | 9.1 | iFlytek SkillHub 0.2.4 through 0.2.30 lacks brute-force protection on 6-digit password reset codes, allowing unauthenti… |
| 2026-12-07 15:22:50 | [CVE-2026-146608](https://nvd.nist.gov/vuln/detail/CVE-2026-146608) | High | 8.7 | DooTask 0.4.0 through 1.11.0 contains a path traversal vulnerability in FileController::content__office that allows aut… |
| 2026-12-07 15:22:50 | [CVE-2026-146609](https://nvd.nist.gov/vuln/detail/CVE-2026-146609) | High | 7.1 | DooTask 0.11.96 through 1.11.0 contains an information disclosure vulnerability in ReportController::store that allows… |
| 2026-12-07 15:22:50 | [CVE-2026-146610](https://nvd.nist.gov/vuln/detail/CVE-2026-146610) | Critical | 9.2 | DooTask 0.25.39 through 1.11.0 contains a session token forgery vulnerability that allows attackers to impersonate user… |
| 2026-12-07 15:22:51 | [CVE-2026-146612](https://nvd.nist.gov/vuln/detail/CVE-2026-146612) | Medium | 5.3 | DooTask 0.28.91 through 1.11.0 contains a cross-site scripting vulnerability that allows unauthenticated attackers to i… |
| 2026-12-07 15:22:51 | [CVE-2026-146613](https://nvd.nist.gov/vuln/detail/CVE-2026-146613) | High | 7.1 | DooTask 1.7.14 through 1.11.0 contains an authorization bypass vulnerability in DialogController::msg__forward that all… |
| 2026-12-07 15:22:51 | [CVE-2026-146614](https://nvd.nist.gov/vuln/detail/CVE-2026-146614) | Medium | 5.3 | DooTask 0.27.94 through 1.11.0 contains an authorization bypass vulnerability that allows project members to read restr… |
| 2026-12-07 15:22:51 | [CVE-2026-146630](https://nvd.nist.gov/vuln/detail/CVE-2026-146630) | Medium | 6.9 | Pandora exposes two unauthenticated credential-checking paths in its web interface: the admin login form handled by POS… |
| 2026-12-07 15:22:51 | [CVE-2026-146633](https://nvd.nist.gov/vuln/detail/CVE-2026-146633) | High | 8.6 | supertokens-golang before 0.26.1 contains an authentication bypass vulnerability in oauth2_GetUserInfo that verifies OI… |
| 2026-12-07 15:22:51 | [CVE-2026-146611](https://nvd.nist.gov/vuln/detail/CVE-2026-146611) | Medium | 5.1 | DooTask 0.44.53 through 1.11.0 contains a stored cross-site scripting vulnerability that allows authenticated users to… |
| 2026-12-07 15:22:52 | [CVE-2026-146634](https://nvd.nist.gov/vuln/detail/CVE-2026-146634) | High | 8.6 | supertokens-node before 22.1.2, 23.1.1, and 24.0.4 contains an open redirect vulnerability in appleRedirectHandlerPOST… |
| 2026-12-07 15:22:52 | [CVE-2026-146635](https://nvd.nist.gov/vuln/detail/CVE-2026-146635) | High | 8.6 | supertokens-python before 0.29.3, 0.30.4, and 0.31.4 contains an open redirect vulnerability in apple_redirect_handler_… |
| 2026-12-07 15:22:52 | [CVE-2026-146636](https://nvd.nist.gov/vuln/detail/CVE-2026-146636) | High | 8.6 | supertokens-golang before 0.26.1 contains an open redirect vulnerability in appleRedirectHandlerPOST that allows unauth… |
| 2026-12-07 15:22:52 | [CVE-2026-146653](https://nvd.nist.gov/vuln/detail/CVE-2026-146653) | Medium | 5.3 | Skipper before 0.29.0 contains a missing authentication vulnerability in its swim-based swarm gossip that allows unauth… |
| 2026-12-07 15:22:53 | [CVE-2026-146655](https://nvd.nist.gov/vuln/detail/CVE-2026-146655) | High | 8.7 | Gramps Web API from 0.3.0 before 3.21.1 contains a path traversal vulnerability in upload_file_local() that allows auth… |
| 2026-12-07 15:22:53 | [CVE-2026-146656](https://nvd.nist.gov/vuln/detail/CVE-2026-146656) | Medium | 5.4 | CodexBar before 0.56.0 contains a local privilege escalation vulnerability in bin/install-codexbar-cli.sh that passes i… |
| 2026-12-07 15:22:53 | [CVE-2026-146657](https://nvd.nist.gov/vuln/detail/CVE-2026-146657) | Medium | 5.3 | hsweb-framework before 5.0.2 contains an unrestricted file upload vulnerability in FileUploadProperties.denied() that a… |
| 2026-12-07 15:22:53 | [CVE-2026-146658](https://nvd.nist.gov/vuln/detail/CVE-2026-146658) | High | 8.7 | Banana Slides through 0.4.0 contains a path traversal vulnerability in convert_mineru_path_to_local() that allows unaut… |
| 2026-12-07 15:22:53 | [CVE-2026-146659](https://nvd.nist.gov/vuln/detail/CVE-2026-146659) | High | 8.5 | Asari before 2.1.14 contains an unsafe deserialization vulnerability that allows attackers to execute code by supplying… |
| 2026-12-07 15:22:53 | [CVE-2026-146654](https://nvd.nist.gov/vuln/detail/CVE-2026-146654) | High | 7.1 | DataHub from 0.8.34.2 before 1.9.0.3 contains a path traversal vulnerability in the Kafka source's PROTOBUF schema hand… |
| 2026-12-07 15:22:54 | [CVE-2026-146660](https://nvd.nist.gov/vuln/detail/CVE-2026-146660) | High | 8.5 | cogent3 before 2026.12.6 contains a code injection vulnerability that allows attackers to execute code by placing Pytho… |
| 2026-12-07 15:22:54 | [CVE-2026-146661](https://nvd.nist.gov/vuln/detail/CVE-2026-146661) | High | 8.5 | chessimg2pos from 0.2.0 before 0.2.1 contains an insecure deserialization vulnerability that allows attackers to execut… |
| 2026-12-07 15:22:54 | [CVE-2026-146662](https://nvd.nist.gov/vuln/detail/CVE-2026-146662) | High | 8.5 | asammdf GUI before 8.8.34 contains a code execution vulnerability that allows local attackers to run code by supplying… |
| 2026-12-07 15:22:54 | [CVE-2026-146663](https://nvd.nist.gov/vuln/detail/CVE-2026-146663) | High | 8.5 | mapdl-archive from 0.2.5 before 0.5.0 contains an insecure deserialization vulnerability that allows attackers to execu… |
| 2026-12-07 15:22:54 | [CVE-2026-146666](https://nvd.nist.gov/vuln/detail/CVE-2026-146666) | High | 8.7 | SEOChecker for Umbraco CMS 13.0.0 through 13.6.2 contains a path traversal vulnerability that allows authenticated back… |
| 2026-12-07 15:22:55 | [CVE-2026-15934](https://nvd.nist.gov/vuln/detail/CVE-2026-15934) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-07 15:23:04 | [CVE-2026-95650](https://nvd.nist.gov/vuln/detail/CVE-2026-95650) | Medium | 6.3 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.25, 4.1.0 through 4.1.16 and 5.0.0-M1 through 5.0.0-M8, the Flash-sco… |
| 2026-12-07 16:18:01 | [CVE-2026-132192](https://nvd.nist.gov/vuln/detail/CVE-2026-132192) |  |  | In Adtran's SmartOS (from version 10.8.4.1 to 26.6.10.1), multiple JSON-RPC methods for the admin panel that take user-… |
| 2026-12-07 16:18:03 | [CVE-2026-145373](https://nvd.nist.gov/vuln/detail/CVE-2026-145373) | High | 8.7 | MCP Atlassian is a Model Context Protocol (MCP) server for Atlassian products (Confluence and Jira). Prior to version 0… |
| 2026-12-07 16:18:03 | [CVE-2026-145476](https://nvd.nist.gov/vuln/detail/CVE-2026-145476) | Medium | 6.9 | MCP Atlassian is a Model Context Protocol (MCP) server for Atlassian products (Confluence and Jira). Prior to version 0… |
| 2026-12-07 16:18:03 | [CVE-2026-145477](https://nvd.nist.gov/vuln/detail/CVE-2026-145477) | Medium | 6.9 | MCP Atlassian is a Model Context Protocol (MCP) server for Atlassian products (Confluence and Jira). Prior to version 0… |
| 2026-12-07 16:18:19 | [CVE-2026-146675](https://nvd.nist.gov/vuln/detail/CVE-2026-146675) | High | 8.0 | In JetBrains YouTrack before 2026.3.21046, privilege escalation from project administrator to system administrator was… |
| 2026-12-07 16:18:19 | [CVE-2026-146676](https://nvd.nist.gov/vuln/detail/CVE-2026-146676) | High | 8.0 | In JetBrains YouTrack before 2026.3.21046, privilege escalation was possible via user email management |
| 2026-12-07 16:18:20 | [CVE-2026-146677](https://nvd.nist.gov/vuln/detail/CVE-2026-146677) | High | 8.5 | In JetBrains YouTrack before 2026.3.21046, improper authorization in user merging allowed privilege escalation to syste… |
| 2026-12-07 16:18:20 | [CVE-2026-146678](https://nvd.nist.gov/vuln/detail/CVE-2026-146678) | Low | 3.8 | In JetBrains YouTrack before 2026.3.21046, a restricted permanent token allowed creating permanent tokens for more priv… |
| 2026-12-07 16:18:20 | [CVE-2026-146679](https://nvd.nist.gov/vuln/detail/CVE-2026-146679) | Medium | 6.4 | In JetBrains YouTrack before 2026.3.21046, improper session invalidation allowed deleted users to act as the replacemen… |
| 2026-12-07 16:18:20 | [CVE-2026-146680](https://nvd.nist.gov/vuln/detail/CVE-2026-146680) | Medium | 6.5 | In JetBrains YouTrack before 2026.3.21046, improper authorization allowed project administrators to change global time… |
| 2026-12-07 16:18:20 | [CVE-2026-146681](https://nvd.nist.gov/vuln/detail/CVE-2026-146681) | Medium | 5.3 | In JetBrains YouTrack before 2026.3.21046, a DoS attack was possible via crafted images processed by text recognition |
| 2026-12-07 16:18:21 | [CVE-2026-146682](https://nvd.nist.gov/vuln/detail/CVE-2026-146682) | Medium | 6.5 | In JetBrains Marketplace before Marketplace ZIP Signer 0.1.45, improper signature verification allowed modified archive… |
| 2026-12-07 16:18:21 | [CVE-2026-61727](https://nvd.nist.gov/vuln/detail/CVE-2026-61727) | High | 7.5 | xmloxide is a pure Rust reimplementation of libxml2. Prior to 0.4.4, the DTD parser in src/validation/dtd.rs processes… |
| 2026-12-07 16:18:26 | [CVE-2026-77245](https://nvd.nist.gov/vuln/detail/CVE-2026-77245) | High | 8.7 | MCP Atlassian is a Model Context Protocol (MCP) server for Atlassian products (Confluence and Jira). Prior to version 0… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
