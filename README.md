# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 13:22 UTC

New CVEs published between 2026-12-14 12:22 UTC and 2026-12-14 13:22 UTC.

[Full CSV](data/new-cves-2026-12-14T13-22-26-605729Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 13:17:44 | [CVE-2026-101030](https://nvd.nist.gov/vuln/detail/CVE-2026-101030) |  |  | The Apache Airflow connections API masked secrets in Connection `extra` fields by matching field names against a fixed… |
| 2026-12-14 13:17:44 | [CVE-2026-101297](https://nvd.nist.gov/vuln/detail/CVE-2026-101297) |  |  | Missing Authorization vulnerability in Apache StreamPipes. The REST endpoints for managing roles and privileges did not… |
| 2026-12-14 13:17:44 | [CVE-2026-102470](https://nvd.nist.gov/vuln/detail/CVE-2026-102470) | Medium | 5.9 | A Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) vulnerability in Teknopars Bilişim Teknolojileri… |
| 2026-12-14 13:17:44 | [CVE-2026-102482](https://nvd.nist.gov/vuln/detail/CVE-2026-102482) |  |  | When OAuth login is enabled, accounts provisioned from identity provider claims were not checked for conflicts with exi… |
| 2026-12-14 13:17:45 | [CVE-2026-103240](https://nvd.nist.gov/vuln/detail/CVE-2026-103240) |  |  | Missing Authorization vulnerability in the compact adapter API of Apache StreamPipes. An authenticated user with the pr… |
| 2026-12-14 13:17:45 | [CVE-2026-103874](https://nvd.nist.gov/vuln/detail/CVE-2026-103874) |  |  | Missing Authorization vulnerability in the pipeline element REST API of Apache StreamPipes. An authenticated user with… |
| 2026-12-14 13:17:45 | [CVE-2026-104987](https://nvd.nist.gov/vuln/detail/CVE-2026-104987) |  |  | Improper Neutralization of Special Elements in Data Query Logic vulnerability in Apache StreamPipes. This issue affects… |
| 2026-12-14 13:17:45 | [CVE-2026-105940](https://nvd.nist.gov/vuln/detail/CVE-2026-105940) |  |  | Deserialization of untrusted data vulnerability in Apache StreamPipes. With OAuth login enabled, unauthenticated attack… |
| 2026-12-14 13:17:45 | [CVE-2026-10049](https://nvd.nist.gov/vuln/detail/CVE-2026-10049) | High | 8.7 | Improper input validation vulnerability in ABB 800xA, Control Software for AC 800M (AC 800M Controller Firmware; AC 800… |
| 2026-12-14 13:17:45 | [CVE-2026-111983](https://nvd.nist.gov/vuln/detail/CVE-2026-111983) |  |  | Access Control List bypass in Default RSS Generator in Apache JSPWIKI 2.12.5 and earlier and 3.0.0 on all platforms all… |
| 2026-12-14 13:17:46 | [CVE-2026-118950](https://nvd.nist.gov/vuln/detail/CVE-2026-118950) |  |  | The JSONP support in Apache CXF's JAX-RS providers (JsonpInInterceptor, JsonpPreStreamInterceptor and JsonpJaxrsWriterI… |
| 2026-12-14 13:17:46 | [CVE-2026-123795](https://nvd.nist.gov/vuln/detail/CVE-2026-123795) |  |  | In Apache CXF, ClaimsAuthorizingInterceptor stored @Claim rules by method name only, and recorded an empty rule for eve… |
| 2026-12-14 13:17:46 | [CVE-2026-124847](https://nvd.nist.gov/vuln/detail/CVE-2026-124847) | Medium | 5.3 | Missing authorization of monitoring history entries of the class "External command" in Livestatus in Checkmk versions 2… |
| 2026-12-14 13:17:46 | [CVE-2026-126696](https://nvd.nist.gov/vuln/detail/CVE-2026-126696) |  |  | When Apache CXF reads a multipart message, such as a SOAP message with attachments or an MTOM message, it searches the… |
| 2026-12-14 13:17:46 | [CVE-2026-129457](https://nvd.nist.gov/vuln/detail/CVE-2026-129457) |  |  | Incorrect Authorization in Apache StreamPipes allows an authenticated user with pipeline-read privileges to retrieve re… |
| 2026-12-14 13:17:46 | [CVE-2026-129458](https://nvd.nist.gov/vuln/detail/CVE-2026-129458) |  |  | Incorrect Authorization in Apache StreamPipes allows an authenticated user with adapter-write privileges to modify anot… |
| 2026-12-14 13:17:46 | [CVE-2026-129459](https://nvd.nist.gov/vuln/detail/CVE-2026-129459) |  |  | Missing Authorization in Apache StreamPipes allows an authenticated user to retrieve pipeline metadata associated with… |
| 2026-12-14 13:17:47 | [CVE-2026-129460](https://nvd.nist.gov/vuln/detail/CVE-2026-129460) |  |  | Missing Authorization in Apache StreamPipes allows authenticated users without pipeline-write or adapter-write privileg… |
| 2026-12-14 13:17:47 | [CVE-2026-129508](https://nvd.nist.gov/vuln/detail/CVE-2026-129508) |  |  | In Apache Airflow, the list backfills API endpoint checked permissions against the Dag named in the request body but re… |
| 2026-12-14 13:17:47 | [CVE-2026-130013](https://nvd.nist.gov/vuln/detail/CVE-2026-130013) |  |  | In Apache CXF, the Aegis databinding created SOAP-encoded arrays at the size declared in the message’s arrayType attrib… |
| 2026-12-14 13:17:47 | [CVE-2026-130642](https://nvd.nist.gov/vuln/detail/CVE-2026-130642) |  |  | The CORBA binding read the length of a CORBA sequence from the incoming message and allocated memory for it before read… |
| 2026-12-14 13:17:47 | [CVE-2026-136121](https://nvd.nist.gov/vuln/detail/CVE-2026-136121) |  |  | Incomplete list of disallowed inputs in the SecureUberspector of Apache Velocity Engine 1.5 through 2.4.1 allows a temp… |
| 2026-12-14 13:17:48 | [CVE-2026-140277](https://nvd.nist.gov/vuln/detail/CVE-2026-140277) |  |  | In Apache Airflow, the Human-in-the-loop (HITL) detail API endpoints checked only the HITL detail permission and not Ta… |
| 2026-12-14 13:17:48 | [CVE-2026-140278](https://nvd.nist.gov/vuln/detail/CVE-2026-140278) |  |  | In Apache Airflow, logout revoked only one of several same-named `_token` cookies set at different paths (for example a… |
| 2026-12-14 13:17:48 | [CVE-2026-140279](https://nvd.nist.gov/vuln/detail/CVE-2026-140279) |  |  | In Apache Airflow, when the periodic revoked-token cleanup ran within `[api_auth] jwt_leeway` (default 10 seconds) of a… |
| 2026-12-14 13:17:48 | [CVE-2026-141273](https://nvd.nist.gov/vuln/detail/CVE-2026-141273) |  |  | When a SOAP endpoint’s WS-SecurityPolicy contains a SamlToken assertion but no Transport, Symmetric or Asymmetric bindi… |
| 2026-12-14 13:17:48 | [CVE-2026-141964](https://nvd.nist.gov/vuln/detail/CVE-2026-141964) | Low | 1.8 | Joomla Extension - joomlacontenteditor.net - Iframe and embed sandbox bypass in the Media plugin in Joomla Content Edit… |
| 2026-12-14 13:17:48 | [CVE-2026-142142](https://nvd.nist.gov/vuln/detail/CVE-2026-142142) | Critical | 9.0 | Joomla Extension - fabrikar.com - Remote code execution via user placeholders in evaluated templates in Fabrik 1.0.0-4.… |
| 2026-12-14 13:17:49 | [CVE-2026-142143](https://nvd.nist.gov/vuln/detail/CVE-2026-142143) | High | 8.3 | Joomla Extension - fabrikar.com - Unauthenticated access to migration backups and restore script in Fabrik Migrate < 5.… |
| 2026-12-14 13:17:49 | [CVE-2026-144897](https://nvd.nist.gov/vuln/detail/CVE-2026-144897) | Medium | 6.9 | Boolean-based blind SQL injection in the order management functionality of the NACEX module for PrestaShop. The module… |
| 2026-12-14 13:17:49 | [CVE-2026-144898](https://nvd.nist.gov/vuln/detail/CVE-2026-144898) | Medium | 6.9 | Time-based blind SQL injection in the shopping cart management functionality of the NACEX module for PrestaShop. The mo… |
| 2026-12-14 13:17:49 | [CVE-2026-144899](https://nvd.nist.gov/vuln/detail/CVE-2026-144899) | Critical | 9.2 | Exposure of sensitive information in the log files of the NACEX module for PrestaShop. The module stores NACEX service… |
| 2026-12-14 13:17:49 | [CVE-2026-144900](https://nvd.nist.gov/vuln/detail/CVE-2026-144900) | Medium | 5.1 | Reflected cross-site scripting (XSS) in the NACEX module for PrestaShop. The module embeds request values in the HTML p… |
| 2026-12-14 13:17:49 | [CVE-2026-144929](https://nvd.nist.gov/vuln/detail/CVE-2026-144929) |  |  | Missing Authorization in the web analytics configuration services in Apache OFBiz 24.09 before 24.09.08 on all platform… |
| 2026-12-14 13:17:49 | [CVE-2026-144932](https://nvd.nist.gov/vuln/detail/CVE-2026-144932) |  |  | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') in the order search screen of the… |
| 2026-12-14 13:17:50 | [CVE-2026-145151](https://nvd.nist.gov/vuln/detail/CVE-2026-145151) |  |  | In Apache CXF, the OAuth2 DefaultEncryptingOAuthDataProvider and DefaultEncryptingCodeDataProvider, and JoseSessionToke… |
| 2026-12-14 13:17:50 | [CVE-2026-145155](https://nvd.nist.gov/vuln/detail/CVE-2026-145155) |  |  | When a SOAP endpoint is secured with a WS-SecurityPolicy SamlToken policy without a security binding, and the request i… |
| 2026-12-14 13:17:50 | [CVE-2026-145508](https://nvd.nist.gov/vuln/detail/CVE-2026-145508) | Medium | 6.3 | Joomla Extension - fabrikar.com - Row access restriction bypass in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - Restrictions confi… |
| 2026-12-14 13:17:50 | [CVE-2026-145509](https://nvd.nist.gov/vuln/detail/CVE-2026-145509) | Medium | 6.9 | Joomla Extension - fabrikar.com - Unrestricted event dispatch in pluginAjax in Fabrik 1.0.0-4.7.9 - The pluginAjax task… |
| 2026-12-14 13:17:50 | [CVE-2026-145510](https://nvd.nist.gov/vuln/detail/CVE-2026-145510) | Medium | 6.3 | Joomla Extension - fabrikar.com - Unauthorized data disclosure via autofill form plugin in Fabrik 1.0.0-4.7.9 - The aut… |
| 2026-12-14 13:17:50 | [CVE-2026-145512](https://nvd.nist.gov/vuln/detail/CVE-2026-145512) | Medium | 5.3 | Joomla Extension - fabrikar.com - Missing row-level access checks in AJAX handlers in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 -… |
| 2026-12-14 13:17:50 | [CVE-2026-145514](https://nvd.nist.gov/vuln/detail/CVE-2026-145514) | Critical | 9.2 | Joomla Extension - fabrikar.com - Unauthenticated SQL injection in form and list processing in Fabrik 1.0.0-4.7.9, 5.0.… |
| 2026-12-14 13:17:50 | [CVE-2026-145515](https://nvd.nist.gov/vuln/detail/CVE-2026-145515) | Critical | 9.2 | Joomla Extension - fabrikar.com - Privilege escalation via Juser plugin in Fabrik 1.0.0-4.7.9 - The Juser form plugin d… |
| 2026-12-14 13:17:51 | [CVE-2026-145516](https://nvd.nist.gov/vuln/detail/CVE-2026-145516) | Medium | 6.9 | Joomla Extension - fabrikar.com - Unauthenticated database structure disclosure in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - Mi… |
| 2026-12-14 13:17:51 | [CVE-2026-145517](https://nvd.nist.gov/vuln/detail/CVE-2026-145517) | Medium | 5.1 | Joomla Extension - fabrikar.com - Open redirect after form submission in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - The redirect… |
| 2026-12-14 13:17:51 | [CVE-2026-145518](https://nvd.nist.gov/vuln/detail/CVE-2026-145518) | Medium | 5.3 | Joomla Extension - fabrikar.com - Unauthorized lock release in lockrow element in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - The… |
| 2026-12-14 13:17:51 | [CVE-2026-145519](https://nvd.nist.gov/vuln/detail/CVE-2026-145519) | High | 8.3 | Joomla Extension - fabrikar.com - Path traversal in file upload element in Fabrik 1.0.0-4.7.9 - The file upload element… |
| 2026-12-14 13:17:51 | [CVE-2026-145520](https://nvd.nist.gov/vuln/detail/CVE-2026-145520) | Medium | 6.9 | Joomla Extension - fabrikar.com - Information disclosure and resource-intensive queries in autocomplete in Fabrik 1.0.0… |
| 2026-12-14 13:17:51 | [CVE-2026-145521](https://nvd.nist.gov/vuln/detail/CVE-2026-145521) | High | 7.6 | Joomla Extension - fabrikar.com - Stored XSS in comments in Fabrik 1.0.0-4.7.9 - Comment content was not sufficiently f… |
| 2026-12-14 13:17:51 | [CVE-2026-146495](https://nvd.nist.gov/vuln/detail/CVE-2026-146495) |  |  | Apache CXF's wsdl2java tool (and the cxf-codegen-plugin Maven plugin) did not escape several values taken from the inpu… |
| 2026-12-14 13:17:51 | [CVE-2026-146860](https://nvd.nist.gov/vuln/detail/CVE-2026-146860) |  |  | When connection testing is enabled ([core] test_connection, disabled by default), a user allowed to test Connections bu… |
| 2026-12-14 13:17:51 | [CVE-2026-146861](https://nvd.nist.gov/vuln/detail/CVE-2026-146861) |  |  | When several Dags are defined in one Dag file, the "runtime varying value" Dag warning quotes the source of every flagg… |
| 2026-12-14 13:17:52 | [CVE-2026-146862](https://nvd.nist.gov/vuln/detail/CVE-2026-146862) |  |  | Since Airflow 3.0, the trigger kwargs of deferred tasks were written to the metadata database in plaintext instead of b… |
| 2026-12-14 13:17:52 | [CVE-2026-146941](https://nvd.nist.gov/vuln/detail/CVE-2026-146941) | Medium | 6.9 | In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, a Faces Flow… |
| 2026-12-14 13:17:53 | [CVE-2026-151111](https://nvd.nist.gov/vuln/detail/CVE-2026-151111) | Medium | 5.5 | A vulnerability was identified in oatpp 1.3.1. The affected element is the function Caret::Label::getSize of the file s… |
| 2026-12-14 13:17:53 | [CVE-2026-151114](https://nvd.nist.gov/vuln/detail/CVE-2026-151114) | Medium | 5.5 | A security vulnerability has been detected in BeikeShop up to 2.0.0.32. This impacts the function verifyAndChangePasswo… |
| 2026-12-14 13:17:53 | [CVE-2026-151115](https://nvd.nist.gov/vuln/detail/CVE-2026-151115) | High | 8.6 | A vulnerability was detected in TRENDnet TEW-635BRM 1.00.1C. Affected is the function vi_save of the file setup.cgi. Pe… |
| 2026-12-14 13:17:53 | [CVE-2026-150868](https://nvd.nist.gov/vuln/detail/CVE-2026-150868) | Medium | 4.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in BdThemes Pixel Gallery A… |
| 2026-12-14 13:17:54 | [CVE-2026-151116](https://nvd.nist.gov/vuln/detail/CVE-2026-151116) | Critical | 9.3 | A flaw has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this vulnerability is an unknown functionality… |
| 2026-12-14 13:17:54 | [CVE-2026-151419](https://nvd.nist.gov/vuln/detail/CVE-2026-151419) | Medium | 5.3 | WWBN AVideo before 29.14.0 contains a reflected cross-site scripting vulnerability in view/include/navbar.php that allo… |
| 2026-12-14 13:17:54 | [CVE-2026-151420](https://nvd.nist.gov/vuln/detail/CVE-2026-151420) | Medium | 5.3 | WWBN AVideo before 29.14.0 contains an information disclosure vulnerability that allows authenticated video owners to i… |
| 2026-12-14 13:17:54 | [CVE-2026-151421](https://nvd.nist.gov/vuln/detail/CVE-2026-151421) | Medium | 5.3 | WWBN AVideo before 29.14.1 contains a brute force vulnerability in Meet::validatePassword() that allows authenticated u… |
| 2026-12-14 13:17:54 | [CVE-2026-151422](https://nvd.nist.gov/vuln/detail/CVE-2026-151422) | Medium | 5.3 | WWBN AVideo before 29.14.0 contains a cross-site request forgery vulnerability because autoCSRFGuard() in objects/inclu… |
| 2026-12-14 13:17:55 | [CVE-2026-151423](https://nvd.nist.gov/vuln/detail/CVE-2026-151423) | High | 8.6 | Wiredoor before 1.8.3 contains an nginx configuration injection vulnerability that allows non-admin node token holders… |
| 2026-12-14 13:17:55 | [CVE-2026-151424](https://nvd.nist.gov/vuln/detail/CVE-2026-151424) | High | 8.3 | ProcessWire before 3.0.260 contains a stored cross-site scripting vulnerability in ProcessPageAdd::executeNavJSON() tha… |
| 2026-12-14 13:17:55 | [CVE-2026-46742](https://nvd.nist.gov/vuln/detail/CVE-2026-46742) |  |  | Improper Neutralization of Special Elements in Data Query Logic vulnerability. Authenticated users could exploit a quer… |
| 2026-12-14 13:17:55 | [CVE-2026-48002](https://nvd.nist.gov/vuln/detail/CVE-2026-48002) | Medium | 6.5 | A heap out-of-bounds write vulnerability was found in QEMU. When the VNC server's lossy adaptive refresh is enabled and… |
| 2026-12-14 13:17:55 | [CVE-2026-53443](https://nvd.nist.gov/vuln/detail/CVE-2026-53443) |  |  | Non-admin users can trigger system reset via the API. This issue affects Apache StreamPipes: from 0.69.0 through 0.98.0… |
| 2026-12-14 13:17:55 | [CVE-2026-59699](https://nvd.nist.gov/vuln/detail/CVE-2026-59699) |  |  | Apache StreamPipes hardens method-level authorization checks on several REST resources. These allowed an authenticated… |
| 2026-12-14 13:17:56 | [CVE-2026-5761](https://nvd.nist.gov/vuln/detail/CVE-2026-5761) | Medium | 5.6 | An unbounded memory allocation vulnerability was found in QEMU. When processing a VIRTIO_BLK_T_ZONE_REPORT request with… |
| 2026-12-14 13:17:56 | [CVE-2026-5763](https://nvd.nist.gov/vuln/detail/CVE-2026-5763) | High | 7.8 | A heap buffer overflow vulnerability was found in QEMU. A time-of-check-time-of-use (TOCTOU) race condition on the virt… |
| 2026-12-14 13:17:56 | [CVE-2026-63049](https://nvd.nist.gov/vuln/detail/CVE-2026-63049) |  |  | Missing object-level authorization vulnerability in Apache StreamPipes Data Lake measurement writes allows an authentic… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
