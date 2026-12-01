# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 16:20 UTC

New CVEs published between 2026-12-01 15:19 UTC and 2026-12-01 16:20 UTC.

[Full CSV](data/new-cves-2026-12-01T16-20-21-29501Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 16:18:06 | [CVE-2026-104015](https://nvd.nist.gov/vuln/detail/CVE-2026-104015) | High | 7.5 | In jackson-dataformat-avro, decodeBytes() in both the default native decoder (JacksonAvroParserImpl) and the Apache-dec… |
| 2026-12-01 16:18:06 | [CVE-2026-104017](https://nvd.nist.gov/vuln/detail/CVE-2026-104017) | High | 7.5 | In jackson-dataformat-protobuf, ProtobufParser._finishBytes() allocates a byte[] from the attacker-controlled length pr… |
| 2026-12-01 16:18:08 | [CVE-2026-110729](https://nvd.nist.gov/vuln/detail/CVE-2026-110729) | Low | 3.7 | In jackson-core 3.2.0 through 3.2.3, the non-blocking (async) JSON parser does not check the length of a hexadecimal nu… |
| 2026-12-01 16:18:15 | [CVE-2026-135485](https://nvd.nist.gov/vuln/detail/CVE-2026-135485) | High | 8.5 | Comodo Internet Security through 13.0.0.8190 with Cleaning Essentials or Kill Switch installed contains a local privile… |
| 2026-12-01 16:18:15 | [CVE-2026-135494](https://nvd.nist.gov/vuln/detail/CVE-2026-135494) | Medium | 6.9 | Sliver versions 1.5.27 through 1.7.9, fixed in commit cfc3f58, contain an unchecked type assertion in the multiplayer g… |
| 2026-12-01 16:18:17 | [CVE-2026-140013](https://nvd.nist.gov/vuln/detail/CVE-2026-140013) |  |  | Rejected reason: Further research determined the issue is not a vulnerability. |
| 2026-12-01 16:18:20 | [CVE-2026-140423](https://nvd.nist.gov/vuln/detail/CVE-2026-140423) | Medium | 6.9 | Haraka before 3.4.2 contains a header injection vulnerability in plugins/auth/auth_base.js check_user() that writes fai… |
| 2026-12-01 16:18:21 | [CVE-2026-140424](https://nvd.nist.gov/vuln/detail/CVE-2026-140424) | High | 8.7 | markdownify-mcp before 1.2.0 contains a path traversal vulnerability in isWithinDirectory() that allows attackers to by… |
| 2026-12-01 16:18:21 | [CVE-2026-140425](https://nvd.nist.gov/vuln/detail/CVE-2026-140425) | High | 7.3 | Hermes Agent 0.16.0 before 0.22.7 contains a permissive CORS and WebSocket origin check that lets other local-port page… |
| 2026-12-01 16:18:21 | [CVE-2026-140426](https://nvd.nist.gov/vuln/detail/CVE-2026-140426) | Medium | 5.3 | Zereight gitlab-mcp 2.1.26 before 3.0.0 contains an authorization bypass vulnerability that allows restricted MCP clien… |
| 2026-12-01 16:18:21 | [CVE-2026-140427](https://nvd.nist.gov/vuln/detail/CVE-2026-140427) | High | 7.1 | Durable Workflow 2.0.0-alpha.1 before 2.46.1 contains a missing authorization vulnerability that allows worker API call… |
| 2026-12-01 16:18:22 | [CVE-2026-141307](https://nvd.nist.gov/vuln/detail/CVE-2026-141307) | High | 7.1 | AiSOC 7.2.0 before 24.0.1 contains an authorization bypass vulnerability that allows authenticated MSSP parent-tenant u… |
| 2026-12-01 16:18:22 | [CVE-2026-141308](https://nvd.nist.gov/vuln/detail/CVE-2026-141308) | Medium | 6.9 | BeikeShop 1.5.6.6 through 2.0.0.32 contains an insecure direct object reference vulnerability in the Wintopay payment p… |
| 2026-12-01 16:18:22 | [CVE-2026-141309](https://nvd.nist.gov/vuln/detail/CVE-2026-141309) | Medium | 5.3 | ZenTao PMS through 22.7 contains a missing authorization vulnerability in bug::edit that allows authenticated users to… |
| 2026-12-01 16:18:22 | [CVE-2026-141310](https://nvd.nist.gov/vuln/detail/CVE-2026-141310) | Medium | 5.3 | ZenTao PMS through 22.7 contains a missing authorization vulnerability in bug::view that allows authenticated users to… |
| 2026-12-01 16:18:22 | [CVE-2026-141311](https://nvd.nist.gov/vuln/detail/CVE-2026-141311) | High | 7.1 | Zr.Admin.NET before 4.0.0 contains a path traversal vulnerability that allows any authenticated user to write files out… |
| 2026-12-01 16:18:22 | [CVE-2026-141312](https://nvd.nist.gov/vuln/detail/CVE-2026-141312) | Medium | 5.3 | Zr.Admin.NET through 4.0.0 contains a missing authorization vulnerability that allows any authenticated back-office use… |
| 2026-12-01 16:18:23 | [CVE-2026-141313](https://nvd.nist.gov/vuln/detail/CVE-2026-141313) | Medium | 6.3 | Higress 2.0.0 before 2.2.4 contains an authentication bypass vulnerability in the Go jwt-auth Wasm plugin that allows r… |
| 2026-12-01 16:18:23 | [CVE-2026-141314](https://nvd.nist.gov/vuln/detail/CVE-2026-141314) | Medium | 5.3 | Zephyr Project Manager before 3.3.301 contains an insecure direct object reference vulnerability in the get_project() a… |
| 2026-12-01 16:18:23 | [CVE-2026-141315](https://nvd.nist.gov/vuln/detail/CVE-2026-141315) | Medium | 6.9 | Invidious through 2.20261114.0 contains a server-side request forgery vulnerability in the /videoplayback route that al… |
| 2026-12-01 16:18:23 | [CVE-2026-141316](https://nvd.nist.gov/vuln/detail/CVE-2026-141316) | Medium | 6.9 | AiToEarn through 2.5.0 contains an insecure direct object reference vulnerability in aitoearn-server by-id read endpoin… |
| 2026-12-01 16:18:23 | [CVE-2026-141317](https://nvd.nist.gov/vuln/detail/CVE-2026-141317) | Medium | 6.9 | Parkour2 before 26.11.26 contains an authentication bypass vulnerability in the ApproveViewSet.this action that allows… |
| 2026-12-01 16:18:23 | [CVE-2026-141318](https://nvd.nist.gov/vuln/detail/CVE-2026-141318) | Medium | 5.3 | imagor-studio before 1.2.5 contains an authorization bypass vulnerability that allows low-privileged embedded users to… |
| 2026-12-01 16:18:24 | [CVE-2026-141319](https://nvd.nist.gov/vuln/detail/CVE-2026-141319) | Medium | 5.9 | SQLBot before 1.10.4 contains a hard-coded cryptographic key vulnerability that allows attackers to decrypt stored data… |
| 2026-12-01 16:18:24 | [CVE-2026-141320](https://nvd.nist.gov/vuln/detail/CVE-2026-141320) | Medium | 5.1 | Metapi before 1.3.1 contains an IP allowlist bypass vulnerability in the admin API middleware in src/server/middleware/… |
| 2026-12-01 16:18:24 | [CVE-2026-141321](https://nvd.nist.gov/vuln/detail/CVE-2026-141321) | Medium | 5.3 | AdminForth through 4.27.3 contains a missing authorization vulnerability in the get_min_max_for_columns endpoint that a… |
| 2026-12-01 16:18:24 | [CVE-2026-141322](https://nvd.nist.gov/vuln/detail/CVE-2026-141322) | Medium | 5.3 | Terrastories 2.0.0 through 2.1.0 contains an arbitrary file read vulnerability in Dashboard::ImportsController#preview… |
| 2026-12-01 16:18:24 | [CVE-2026-141323](https://nvd.nist.gov/vuln/detail/CVE-2026-141323) | Medium | 6.9 | better-auth 1.2.6-beta.8 before 1.7.16 contains an authentication bypass vulnerability in the phone-number plugin that… |
| 2026-12-01 16:18:25 | [CVE-2026-141324](https://nvd.nist.gov/vuln/detail/CVE-2026-141324) | High | 7.2 | Taskosaur before 0.1.3 contains a missing authorization vulnerability in ProjectInboxController that allows any registe… |
| 2026-12-01 16:18:25 | [CVE-2026-141325](https://nvd.nist.gov/vuln/detail/CVE-2026-141325) | Low | 2.3 | Genealogy 5.4.1 before 6.6.0 contains an authorization bypass vulnerability that allows authenticated users to access o… |
| 2026-12-01 16:18:25 | [CVE-2026-141326](https://nvd.nist.gov/vuln/detail/CVE-2026-141326) | Medium | 5.3 | Roster Wizard before commit 4ba357b contains an improper authorization vulnerability in the LeaveViewSet REST API that… |
| 2026-12-01 16:18:25 | [CVE-2026-141327](https://nvd.nist.gov/vuln/detail/CVE-2026-141327) | High | 8.7 | AgileConfig before 1.13.4 contains a broken access control vulnerability in PermissionCheckAttribute that allows non-ad… |
| 2026-12-01 16:18:25 | [CVE-2026-141328](https://nvd.nist.gov/vuln/detail/CVE-2026-141328) | High | 8.7 | MeepleStats before commit 17b84d0 contains a missing authentication vulnerability that allows unauthenticated attackers… |
| 2026-12-01 16:18:25 | [CVE-2026-141329](https://nvd.nist.gov/vuln/detail/CVE-2026-141329) | High | 8.5 | Fossasia eventyay before commit d6e8f9f contains a privilege escalation vulnerability that allows organizer members wit… |
| 2026-12-01 16:18:25 | [CVE-2026-141330](https://nvd.nist.gov/vuln/detail/CVE-2026-141330) | High | 8.6 | oPodSync through 0.6.0 contains a session fixation vulnerability that allows unauthenticated attackers to hijack sessio… |
| 2026-12-01 16:18:26 | [CVE-2026-141331](https://nvd.nist.gov/vuln/detail/CVE-2026-141331) | Medium | 5.1 | Mycorrhiza Wiki before 1.16.1 contains a stored cross-site scripting vulnerability that allows editors to serve HTML an… |
| 2026-12-01 16:18:26 | [CVE-2026-141332](https://nvd.nist.gov/vuln/detail/CVE-2026-141332) | Medium | 6.3 | Vanilla Cookbook before 1.9.0 contains a missing authorization vulnerability that allows unauthenticated attackers to r… |
| 2026-12-01 16:18:26 | [CVE-2026-141333](https://nvd.nist.gov/vuln/detail/CVE-2026-141333) | Medium | 5.3 | Taskosaur before 0.1.3 contains a missing authorization vulnerability in the activity-log and gantt controllers that al… |
| 2026-12-01 16:18:26 | [CVE-2026-141334](https://nvd.nist.gov/vuln/detail/CVE-2026-141334) | High | 7.5 | ValueMelody melody-auth through 1.3.8 contains a privilege escalation vulnerability in impersonateUser that allows user… |
| 2026-12-01 16:18:26 | [CVE-2026-141335](https://nvd.nist.gov/vuln/detail/CVE-2026-141335) | Medium | 5.1 | oPodSync through 0.6.0 contains a stored cross-site scripting vulnerability in GPodder::updateAllFeeds() that allows au… |
| 2026-12-01 16:18:26 | [CVE-2026-141336](https://nvd.nist.gov/vuln/detail/CVE-2026-141336) | Medium | 5.3 | PHP Censor through 2.1.8 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers to… |
| 2026-12-01 16:18:27 | [CVE-2026-141337](https://nvd.nist.gov/vuln/detail/CVE-2026-141337) | Low | 2.3 | Vereinfacht through 0.1.0 contains a cross-tenant insecure direct object reference vulnerability in the Receipt and Mem… |
| 2026-12-01 16:18:27 | [CVE-2026-141338](https://nvd.nist.gov/vuln/detail/CVE-2026-141338) | High | 8.5 | inStrain before 1.12.1 contains an OS command injection vulnerability that allows attackers to execute commands by embe… |
| 2026-12-01 16:18:27 | [CVE-2026-141339](https://nvd.nist.gov/vuln/detail/CVE-2026-141339) | High | 8.5 | Teriks dgenerate 6.0.0 development builds before commit b64fe08 contain an unsafe deserialization vulnerability in load… |
| 2026-12-01 16:18:27 | [CVE-2026-141340](https://nvd.nist.gov/vuln/detail/CVE-2026-141340) | High | 7.3 | dRep before 4.0.5 contains an OS command injection vulnerability that allows attackers to execute commands by supplying… |
| 2026-12-01 16:18:27 | [CVE-2026-141341](https://nvd.nist.gov/vuln/detail/CVE-2026-141341) | High | 8.5 | Coconut through 3.3.0 contains an untrusted search path vulnerability in its Jupyter kernelspec that allows attackers t… |
| 2026-12-01 16:18:27 | [CVE-2026-141342](https://nvd.nist.gov/vuln/detail/CVE-2026-141342) | High | 8.7 | HoloViz Lumen through 1.4.0 contains a remote code execution vulnerability that allows dashboard viewers or Lumen AI ch… |
| 2026-12-01 16:18:27 | [CVE-2026-141343](https://nvd.nist.gov/vuln/detail/CVE-2026-141343) | High | 8.5 | DLOmix 0.2.8 before 0.4.1 contains an unsafe deserialization vulnerability that allows attackers to execute code by sup… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
