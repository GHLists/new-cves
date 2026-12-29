# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 23:22 UTC

New CVEs published between 2026-12-29 22:18 UTC and 2026-12-29 23:22 UTC.

[Full CSV](data/new-cves-2026-12-29T23-22-19-632936Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 22:19:31 | [CVE-2026-161326](https://nvd.nist.gov/vuln/detail/CVE-2026-161326) |  |  | IO::Socket::SSL versions from 2.091 before 2.100 for Perl leak memory when a TLS handshake error occurs in start_SSL. I… |
| 2026-12-29 22:19:31 | [CVE-2026-161327](https://nvd.nist.gov/vuln/detail/CVE-2026-161327) |  |  | IO::Socket::SSL versions before 2.100 for Perl allow a TLS server to trigger OCSP requests to arbitrary URLs via certif… |
| 2026-12-29 22:19:31 | [CVE-2026-161328](https://nvd.nist.gov/vuln/detail/CVE-2026-161328) |  |  | IO::Socket::SSL versions before 2.100 for Perl allow memory exhaustion via OCSP responses of unlimited size in resolve_… |
| 2026-12-29 22:19:31 | [CVE-2026-161527](https://nvd.nist.gov/vuln/detail/CVE-2026-161527) | Medium | 5.5 | A flaw has been found in doramart DoraCMS up to 1.1.1. This vulnerability affects the function userInfo of the file rou… |
| 2026-12-29 22:19:31 | [CVE-2026-161529](https://nvd.nist.gov/vuln/detail/CVE-2026-161529) | Low | 2.1 | A vulnerability has been found in doramart DoraCMS up to 1.1.1. This issue affects the function checkAdminPower of the… |
| 2026-12-29 22:19:32 | [CVE-2026-161530](https://nvd.nist.gov/vuln/detail/CVE-2026-161530) | Low | 2.1 | A vulnerability was found in doramart DoraCMS 1.1.1. Impacted is an unknown function of the file routes/admin.js of the… |
| 2026-12-29 22:19:32 | [CVE-2026-162144](https://nvd.nist.gov/vuln/detail/CVE-2026-162144) | Medium | 6.9 | needle 3.5.2 before 3.5.3 and 4.0.0 before 4.0.1 contains a CRLF injection vulnerability in escape_name() and strip_new… |
| 2026-12-29 22:19:32 | [CVE-2026-162145](https://nvd.nist.gov/vuln/detail/CVE-2026-162145) | Medium | 6.9 | needle 3.5.1 before 3.5.3 and 4.0.0 before 4.0.1 contains an interpretation conflict in should_follow() that allows mal… |
| 2026-12-29 22:19:32 | [CVE-2026-162146](https://nvd.nist.gov/vuln/detail/CVE-2026-162146) | High | 8.7 | Needle before 2.9.2, 3.0.0 before 3.5.3, and 4.0.0 before 4.0.1 contains an uncaught exception in send_request() in lib… |
| 2026-12-29 22:19:33 | [CVE-2026-162147](https://nvd.nist.gov/vuln/detail/CVE-2026-162147) | High | 8.7 | Needle before 2.9.2, 3.0.0 before 3.5.3, and 4.0.0 before 4.0.1 contains an uncaught exception in the send_request() re… |
| 2026-12-29 22:19:33 | [CVE-2026-162148](https://nvd.nist.gov/vuln/detail/CVE-2026-162148) | Critical | 9.1 | Needle 3.1.0 before 3.5.3 and 4.0.0 before 4.0.1 contains an improper certificate validation vulnerability in Needle.pr… |
| 2026-12-29 22:19:33 | [CVE-2026-162149](https://nvd.nist.gov/vuln/detail/CVE-2026-162149) | High | 8.7 | adm-zip 0.5.15 before 0.6.2 contains an inefficient algorithmic complexity vulnerability in makeTemporaryFolders() in z… |
| 2026-12-29 22:19:33 | [CVE-2026-162150](https://nvd.nist.gov/vuln/detail/CVE-2026-162150) | High | 8.7 | Vigil 1.26.0 before 1.29.2 contains a path traversal vulnerability in the assets handlers in src/responder/routes.rs th… |
| 2026-12-29 22:19:33 | [CVE-2026-162151](https://nvd.nist.gov/vuln/detail/CVE-2026-162151) | High | 7.1 | Streamystats 2.0.0 before 2.23.2 contains a missing authorization vulnerability that allows authenticated non-admin use… |
| 2026-12-29 22:19:34 | [CVE-2026-162152](https://nvd.nist.gov/vuln/detail/CVE-2026-162152) | Critical | 9.1 | HasteHealth before 0.135.1 contains an improper restriction of excessive authentication attempts vulnerability in totp_… |
| 2026-12-29 22:19:34 | [CVE-2026-162153](https://nvd.nist.gov/vuln/detail/CVE-2026-162153) | High | 7.1 | Nebulynk before 0.8.6 contains a sensitive information exposure vulnerability in the users service that allows authenti… |
| 2026-12-29 22:19:34 | [CVE-2026-162154](https://nvd.nist.gov/vuln/detail/CVE-2026-162154) | Medium | 5.3 | Fusio fusio/impl before 8.10.8 contains an incorrect authorization vulnerability in TokenValidator::assertAuthorization… |
| 2026-12-29 22:19:34 | [CVE-2026-162155](https://nvd.nist.gov/vuln/detail/CVE-2026-162155) | High | 8.5 | BentoML 1.4.31 and 1.4.36 through 1.4.40 contains a Dockerfile instruction injection vulnerability in the base_v2.j2 te… |
| 2026-12-29 22:19:35 | [CVE-2026-162156](https://nvd.nist.gov/vuln/detail/CVE-2026-162156) | Medium | 5.3 | django-helpdesk before 2.6.3 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers… |
| 2026-12-29 22:19:35 | [CVE-2026-162157](https://nvd.nist.gov/vuln/detail/CVE-2026-162157) | High | 8.5 | BentoML 1.4.31 through 1.4.40 contains a Dockerfile instruction injection vulnerability in the base_v2.j2 template that… |
| 2026-12-29 22:19:35 | [CVE-2026-162158](https://nvd.nist.gov/vuln/detail/CVE-2026-162158) | High | 8.5 | BentoML 1.3.10 through 1.4.40 contains an OS command injection vulnerability that allows attackers to execute commands… |
| 2026-12-29 22:19:35 | [CVE-2026-162159](https://nvd.nist.gov/vuln/detail/CVE-2026-162159) | High | 7.6 | @faustwp/core before 4.1.3 contains an insufficiently protected credentials vulnerability in authorizeHandler() that re… |
| 2026-12-29 22:19:35 | [CVE-2026-162160](https://nvd.nist.gov/vuln/detail/CVE-2026-162160) | Medium | 6.9 | Faust.js (FaustWP) WordPress plugin before 1.9.3 contains an observable response discrepancy vulnerability that allows… |
| 2026-12-29 22:19:36 | [CVE-2026-162161](https://nvd.nist.gov/vuln/detail/CVE-2026-162161) | High | 8.7 | RAGFlow 0.26.2 before 0.27.3 and 1.0.0-rc1 before 1.0.0-rc3 contains a missing authorization vulnerability allowing any… |
| 2026-12-29 22:19:36 | [CVE-2026-162162](https://nvd.nist.gov/vuln/detail/CVE-2026-162162) | Medium | 6.0 | Meteor before 3.4.4, 3.5 before 3.5.5, and 3.6 before 3.6.1 contains an information disclosure vulnerability caused by… |
| 2026-12-29 22:19:36 | [CVE-2026-162163](https://nvd.nist.gov/vuln/detail/CVE-2026-162163) | Critical | 9.3 | Meteor before 3.3.4, 3.4 before 3.4.3, and 3.5 before 3.5.4 contains a prototype pollution vulnerability in the EJSON $… |
| 2026-12-29 22:19:36 | [CVE-2026-162164](https://nvd.nist.gov/vuln/detail/CVE-2026-162164) | Critical | 9.3 | Meteor before 3.4.4 and 3.5 before 3.5.5 contains a NoSQL injection vulnerability in the accounts-passwordless requestL… |
| 2026-12-29 22:19:36 | [CVE-2026-162165](https://nvd.nist.gov/vuln/detail/CVE-2026-162165) | Medium | 6.9 | Open Wearables through 0.11.0 contains an insufficient verification of data authenticity vulnerability in StravaWebhook… |
| 2026-12-29 22:19:37 | [CVE-2026-162166](https://nvd.nist.gov/vuln/detail/CVE-2026-162166) | Medium | 6.3 | MediaCMS 8.1.0 before 9.8.0 contains an incorrect authorization vulnerability in the X-Accel media file gate that fails… |
| 2026-12-29 22:19:37 | [CVE-2026-162167](https://nvd.nist.gov/vuln/detail/CVE-2026-162167) | Medium | 6.9 | Bit Social 1.0.9 before 1.22.0 contains a missing authorization vulnerability in the plugin-date-from-debug-log REST ro… |
| 2026-12-29 22:19:37 | [CVE-2026-162168](https://nvd.nist.gov/vuln/detail/CVE-2026-162168) | Medium | 5.1 | Magical Shop Builder 2.1.1 before 2.1.4 contains a stored cross-site scripting vulnerability in the Recently Viewed Pro… |
| 2026-12-29 22:19:37 | [CVE-2026-162208](https://nvd.nist.gov/vuln/detail/CVE-2026-162208) | Medium | 5.9 | minimatch is a minimal matching utility for converting glob expressions into JavaScript RegExp objects. From minimatch… |
| 2026-12-29 22:19:37 | [CVE-2026-162209](https://nvd.nist.gov/vuln/detail/CVE-2026-162209) | Medium | 5.9 | minimatch is a minimal matching utility for converting glob expressions into JavaScript RegExp objects. From 11.0.8 unt… |
| 2026-12-29 22:19:38 | [CVE-2026-162211](https://nvd.nist.gov/vuln/detail/CVE-2026-162211) | Low | 3.7 | minimatch is a minimal matching utility for converting glob expressions into JavaScript RegExp objects. From 11.0.3 unt… |
| 2026-12-29 22:19:38 | [CVE-2026-162249](https://nvd.nist.gov/vuln/detail/CVE-2026-162249) | Low | 3.7 | minimatch is a minimal matching utility for converting glob expressions into JavaScript RegExp objects. From 11.0.6 unt… |
| 2026-12-29 22:19:38 | [CVE-2026-162250](https://nvd.nist.gov/vuln/detail/CVE-2026-162250) | High | 7.5 | ws is an open source WebSocket client and server for Node.js. From 2.0.0 until 5.2.10, 6.2.9, 7.5.16, and 8.23.4, ws wi… |
| 2026-12-29 22:19:38 | [CVE-2026-162251](https://nvd.nist.gov/vuln/detail/CVE-2026-162251) | High | 7.5 | ws is an open source WebSocket client and server for Node.js. From 2.0.0 until 5.2.10, 6.2.9, 7.5.16, and 8.23.4, a rem… |
| 2026-12-29 22:19:38 | [CVE-2026-162252](https://nvd.nist.gov/vuln/detail/CVE-2026-162252) | High | 7.5 | ws is an open source WebSocket client and server for Node.js. From 5.0.0 until 5.2.9, 6.2.8, 7.5.15, and 8.23.2, a remo… |
| 2026-12-29 22:19:38 | [CVE-2026-162253](https://nvd.nist.gov/vuln/detail/CVE-2026-162253) | High | 7.5 | ws is an open source WebSocket client and server for Node.js. Prior to 5.2.9, 6.2.8, 7.5.15, and 8.23.2, a remote peer… |
| 2026-12-29 22:19:39 | [CVE-2026-162268](https://nvd.nist.gov/vuln/detail/CVE-2026-162268) | Low | 3.7 | Glob matches files using patterns the shell uses. From 9.2.0 until 15.0.14, GlobWalker.#step() in src/walker.ts checks… |
| 2026-12-29 22:19:39 | [CVE-2026-162270](https://nvd.nist.gov/vuln/detail/CVE-2026-162270) | Medium | 6.3 | Glob matches files using patterns the shell uses. From 10.4.0 until 15.0.5, GlobWalker.#matchEmit in src/walker.ts cons… |
| 2026-12-29 22:19:39 | [CVE-2026-162274](https://nvd.nist.gov/vuln/detail/CVE-2026-162274) | Medium | 6.3 | Glob matches files using patterns the shell uses. From 14.0.0 until 14.0.9 and 15.0.3, the Ignore class in src/ignore.t… |
| 2026-12-29 22:19:39 | [CVE-2026-162277](https://nvd.nist.gov/vuln/detail/CVE-2026-162277) | Medium | 6.3 | Glob matches files using patterns the shell uses. From 14.0.6 until 14.0.8 and 15.0.1, the fix for CVE-2026-144291 is i… |
| 2026-12-29 22:19:39 | [CVE-2026-162278](https://nvd.nist.gov/vuln/detail/CVE-2026-162278) | High | 7.5 | js-yaml is a JavaScript YAML parser and dumper. From 3.0.0 until 3.15.3 and 4.3.3, storeMappingPair() applies String(ke… |
| 2026-12-29 22:19:39 | [CVE-2026-162279](https://nvd.nist.gov/vuln/detail/CVE-2026-162279) | Critical | 9.2 | debug provides debugging functionality for Ruby. Prior to 1.11.2, debug does not enforce a configured connection cookie… |
| 2026-12-29 22:19:40 | [CVE-2026-162280](https://nvd.nist.gov/vuln/detail/CVE-2026-162280) | Critical | 9.2 | debug provides debugging functionality for Ruby. From 1.6.0 until 1.11.2, debug improperly accepts an rdbg greeting tha… |
| 2026-12-29 22:19:40 | [CVE-2026-162284](https://nvd.nist.gov/vuln/detail/CVE-2026-162284) | Medium | 4.4 | Serialize JavaScript serializes JavaScript values to a superset of JSON that includes regular expressions and functions… |
| 2026-12-29 22:19:40 | [CVE-2026-162287](https://nvd.nist.gov/vuln/detail/CVE-2026-162287) | Medium | 5.9 | Serialize JavaScript serializes JavaScript values to a superset of JSON that includes regular expressions and functions… |
| 2026-12-29 22:19:40 | [CVE-2026-162288](https://nvd.nist.gov/vuln/detail/CVE-2026-162288) | High | 8.6 | Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where t… |
| 2026-12-29 22:19:40 | [CVE-2026-162289](https://nvd.nist.gov/vuln/detail/CVE-2026-162289) | High | 7.1 | Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where t… |
| 2026-12-29 22:19:40 | [CVE-2026-162290](https://nvd.nist.gov/vuln/detail/CVE-2026-162290) | High | 7.1 | Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains a missing authorization vulnerability that al… |
| 2026-12-29 22:19:41 | [CVE-2026-162291](https://nvd.nist.gov/vuln/detail/CVE-2026-162291) | High | 7.1 | Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where t… |
| 2026-12-29 22:19:41 | [CVE-2026-162292](https://nvd.nist.gov/vuln/detail/CVE-2026-162292) | Medium | 5.6 | Serialize JavaScript serializes JavaScript values to a superset of JSON that includes regular expressions and functions… |
| 2026-12-29 22:19:41 | [CVE-2026-162293](https://nvd.nist.gov/vuln/detail/CVE-2026-162293) | Medium | 5.9 | Serialize JavaScript serializes JavaScript values to a superset of JSON that includes regular expressions and functions… |
| 2026-12-29 22:19:41 | [CVE-2026-162294](https://nvd.nist.gov/vuln/detail/CVE-2026-162294) | High | 8.1 | Serialize JavaScript serializes JavaScript values to a superset of JSON that includes regular expressions and functions… |
| 2026-12-29 22:19:41 | [CVE-2026-89018](https://nvd.nist.gov/vuln/detail/CVE-2026-89018) | High | 7.7 | Skyline DataMiner Orchestrator contains a missing authorization vulnerability in its deployment handling that allows at… |
| 2026-12-29 23:18:09 | [CVE-2026-161531](https://nvd.nist.gov/vuln/detail/CVE-2026-161531) | Critical | 9.3 | A vulnerability was determined in TRENDnet TEW-673GRU 1.00B40. The affected element is an unknown function of the compo… |
| 2026-12-29 23:18:10 | [CVE-2026-161535](https://nvd.nist.gov/vuln/detail/CVE-2026-161535) | Low | 2.1 | A weakness has been identified in Pimcore. This impacts the function getPhpDocClassString of the file models/DataObject… |
| 2026-12-29 23:18:10 | [CVE-2026-161536](https://nvd.nist.gov/vuln/detail/CVE-2026-161536) | Low | 2.1 | A security vulnerability has been detected in DRYTRIX TimeTracker up to 5.22.0. Affected is the function send_invoice_p… |
| 2026-12-29 23:18:10 | [CVE-2026-161537](https://nvd.nist.gov/vuln/detail/CVE-2026-161537) | Low | 2.1 | A vulnerability was detected in DRYTRIX TimeTracker up to 5.22.0. Affected by this vulnerability is the function list_p… |
| 2026-12-29 23:18:20 | [CVE-2026-18921](https://nvd.nist.gov/vuln/detail/CVE-2026-18921) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-29 23:18:20 | [CVE-2026-63468](https://nvd.nist.gov/vuln/detail/CVE-2026-63468) | Critical | 9.1 | Open Access Management (OpenAM) is an access management solution. Prior to 16.1.2, the /xacml/policies import endpoint… |
| 2026-12-29 23:18:21 | [CVE-2026-87717](https://nvd.nist.gov/vuln/detail/CVE-2026-87717) | High | 7.0 | NASA CryptoLib versions 1.5.0 through 1.5.2 do not validate mandatory TC authentication bit mask coverage. An authentic… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
