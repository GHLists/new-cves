# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 15:20 UTC

New CVEs published between 2026-12-14 14:19 UTC and 2026-12-14 15:20 UTC.

[Full CSV](data/new-cves-2026-12-14T15-20-32-617334Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 15:17:54 | [CVE-2003-20002](https://nvd.nist.gov/vuln/detail/CVE-2003-20002) | Medium | 4.8 | id3lib through 3.8.3 contains a stack-based buffer overflow in Mp3Info::Parse() because VBR_HEADER_MAX_SIZE is miscompu… |
| 2026-12-14 15:17:55 | [CVE-2021-48029](https://nvd.nist.gov/vuln/detail/CVE-2021-48029) | High | 7.7 | libcddb through 1.3.2 contains a stack-based buffer overflow in cddb_write_data() where the CDDB_WRITE_APPEND macro adv… |
| 2026-12-14 15:17:58 | [CVE-2026-116777](https://nvd.nist.gov/vuln/detail/CVE-2026-116777) | Medium | 5.5 | Wazuh is a free and open source platform used for threat prevention, detection, and response. Starting in version 4.4.4… |
| 2026-12-14 15:17:59 | [CVE-2026-125939](https://nvd.nist.gov/vuln/detail/CVE-2026-125939) | High | 8.8 | In Valkey before 7.2.17, 8.0.x before 8.0.14, 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x bef… |
| 2026-12-14 15:17:59 | [CVE-2026-125940](https://nvd.nist.gov/vuln/detail/CVE-2026-125940) | High | 8.8 | In Valkey 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, RESTORE can load a hash that repeats an alread… |
| 2026-12-14 15:17:59 | [CVE-2026-125941](https://nvd.nist.gov/vuln/detail/CVE-2026-125941) | High | 8.8 | In Valkey 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, sdsnsplitargs_internal()… |
| 2026-12-14 15:17:59 | [CVE-2026-125943](https://nvd.nist.gov/vuln/detail/CVE-2026-125943) | High | 8.8 | In Valkey 9.1.x before 9.1.5 and 9.2.x before 9.2.2, the Lua script debugger's eval command leaves an error message on… |
| 2026-12-14 15:18:00 | [CVE-2026-125944](https://nvd.nist.gov/vuln/detail/CVE-2026-125944) | High | 8.8 | In Valkey before 7.2.17, 8.0.x before 8.0.14, 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x bef… |
| 2026-12-14 15:18:00 | [CVE-2026-125945](https://nvd.nist.gov/vuln/detail/CVE-2026-125945) | High | 7.5 | In Valkey before 7.2.17, 8.0.x before 8.0.14, 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x bef… |
| 2026-12-14 15:18:00 | [CVE-2026-125946](https://nvd.nist.gov/vuln/detail/CVE-2026-125946) | High | 7.6 | In Valkey 9.0.x from 9.0.2 before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, hsetexCommand() does not reject a n… |
| 2026-12-14 15:18:00 | [CVE-2026-125947](https://nvd.nist.gov/vuln/detail/CVE-2026-125947) | High | 7.2 | In Valkey 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, CLUSTER REPLICATE lacks the NOSCRIPT flag, so… |
| 2026-12-14 15:18:02 | [CVE-2026-142094](https://nvd.nist.gov/vuln/detail/CVE-2026-142094) | High | 7.1 | OpenVPN version 2.4.0 through 2.7.9 allows adjacent-network attackers to cause a denial of service via a crafted UDP da… |
| 2026-12-14 15:18:03 | [CVE-2026-142125](https://nvd.nist.gov/vuln/detail/CVE-2026-142125) | Medium | 5.2 | Improper privilege management in the DNS script hook handling in OpenVPN 2.7_alpha1 through 2.7.9 on POSIX platforms al… |
| 2026-12-14 15:18:03 | [CVE-2026-146440](https://nvd.nist.gov/vuln/detail/CVE-2026-146440) | Medium | 5.3 | Verbose error messages in Checkmk <2.5.0p24, <2.4.0p44 and 2.3.0 (EOL) allow an authenticated user with the permissions… |
| 2026-12-14 15:18:04 | [CVE-2026-151158](https://nvd.nist.gov/vuln/detail/CVE-2026-151158) | Low | 2.1 | A flaw has been found in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. The impacted element is… |
| 2026-12-14 15:18:04 | [CVE-2026-151159](https://nvd.nist.gov/vuln/detail/CVE-2026-151159) | Low | 2.1 | A vulnerability has been found in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. This affects th… |
| 2026-12-14 15:18:05 | [CVE-2026-151160](https://nvd.nist.gov/vuln/detail/CVE-2026-151160) | Low | 2.1 | A vulnerability was found in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. This impacts the fun… |
| 2026-12-14 15:18:05 | [CVE-2026-151161](https://nvd.nist.gov/vuln/detail/CVE-2026-151161) | Medium | 5.5 | A vulnerability was determined in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. Affected is the… |
| 2026-12-14 15:18:05 | [CVE-2026-151461](https://nvd.nist.gov/vuln/detail/CVE-2026-151461) | Low | 3.1 | Keycloak is an open-source identity and access management solution. A flaw was found in how Keycloak handles SAML reque… |
| 2026-12-14 15:18:06 | [CVE-2026-151496](https://nvd.nist.gov/vuln/detail/CVE-2026-151496) | High | 7.1 | WWBN AVideo before 29.10.0 contains a cross-site request forgery vulnerability in plugin/API/kill.ffmpeg.json.php and c… |
| 2026-12-14 15:18:06 | [CVE-2026-151497](https://nvd.nist.gov/vuln/detail/CVE-2026-151497) | High | 8.8 | WWBN AVideo before 29.10.0 contains an improper authentication vulnerability in plugin/Live/verifyToken.json.php that a… |
| 2026-12-14 15:18:06 | [CVE-2026-151498](https://nvd.nist.gov/vuln/detail/CVE-2026-151498) | Medium | 5.3 | WWBN AVideo before 29.10.0 contains an authorization bypass vulnerability in objects/videoAddNew.json.php that allows a… |
| 2026-12-14 15:18:06 | [CVE-2026-151499](https://nvd.nist.gov/vuln/detail/CVE-2026-151499) | High | 8.7 | Parse Server before 9.12.0-alpha.7 contains a denial of service vulnerability that allows unauthenticated attackers to… |
| 2026-12-14 15:18:06 | [CVE-2026-151500](https://nvd.nist.gov/vuln/detail/CVE-2026-151500) | High | 8.7 | SiYuan before 3.9.0 contains a code execution vulnerability that allows attackers to run bundled executables by luring… |
| 2026-12-14 15:18:07 | [CVE-2026-151501](https://nvd.nist.gov/vuln/detail/CVE-2026-151501) | Medium | 6.9 | SiYuan before 3.9.0 contains an information disclosure vulnerability that allows anonymous publish readers to discover… |
| 2026-12-14 15:18:07 | [CVE-2026-151502](https://nvd.nist.gov/vuln/detail/CVE-2026-151502) | Medium | 6.9 | SiYuan before 3.9.0 contains an information disclosure vulnerability that allows anonymous publish readers to retrieve… |
| 2026-12-14 15:18:07 | [CVE-2026-151503](https://nvd.nist.gov/vuln/detail/CVE-2026-151503) | Medium | 5.3 | SiYuan before 3.9.0 contains an information disclosure vulnerability that allows publish readers to view password-prote… |
| 2026-12-14 15:18:07 | [CVE-2026-151504](https://nvd.nist.gov/vuln/detail/CVE-2026-151504) | Medium | 5.3 | SiYuan before 3.9.0 contains an improper access control vulnerability that allows publish readers to list and read atta… |
| 2026-12-14 15:18:07 | [CVE-2026-151505](https://nvd.nist.gov/vuln/detail/CVE-2026-151505) | Medium | 5.3 | SiYuan before 3.9.0 contains an uncontrolled resource consumption vulnerability that allows attackers to exhaust worksp… |
| 2026-12-14 15:18:08 | [CVE-2026-151506](https://nvd.nist.gov/vuln/detail/CVE-2026-151506) | Medium | 6.9 | vLLM from 0.26.0 before 0.34.0 contains a regular expression denial of service vulnerability in the sanitize_message()… |
| 2026-12-14 15:18:08 | [CVE-2026-151508](https://nvd.nist.gov/vuln/detail/CVE-2026-151508) | High | 8.7 | vLLM 0.17.1 before 0.34.0 contains a denial of service vulnerability in Model Runner V1 (MRV1) because the scheduler pa… |
| 2026-12-14 15:18:08 | [CVE-2026-151509](https://nvd.nist.gov/vuln/detail/CVE-2026-151509) | High | 8.7 | NocoDB before 2026.10.2 contains an information disclosure vulnerability in the shared view link-record picker that let… |
| 2026-12-14 15:18:08 | [CVE-2026-151510](https://nvd.nist.gov/vuln/detail/CVE-2026-151510) | Medium | 6.9 | Axios 0.20.0 before 0.35.0 and 1.0.0 before 1.21.0 undercount request body size on the default redirect-capable Node.js… |
| 2026-12-14 15:18:08 | [CVE-2026-151511](https://nvd.nist.gov/vuln/detail/CVE-2026-151511) | Medium | 6.9 | Axios 1.16.0 before 1.21.0 contains a memory allocation flaw in the Fetch adapter, where getBodyLength() in lib/adapter… |
| 2026-12-14 15:18:09 | [CVE-2026-151512](https://nvd.nist.gov/vuln/detail/CVE-2026-151512) | Medium | 6.9 | Axios 0.30.2 before 0.35.0 and 1.12.0 before 1.21.0 contains a resource allocation vulnerability in the Node.js HTTP ad… |
| 2026-12-14 15:18:09 | [CVE-2026-151513](https://nvd.nist.gov/vuln/detail/CVE-2026-151513) | High | 8.2 | Axios 0.25.0 before 0.35.0 and 1.0.0 before 1.21.0 forwards caller-supplied Authorization and Cookie headers when its N… |
| 2026-12-14 15:18:09 | [CVE-2026-151514](https://nvd.nist.gov/vuln/detail/CVE-2026-151514) | Medium | 6.3 | Axios 1.8.2 before 1.21.0 and 0.30.0 before 0.31.1 contains a prototype pollution gadget in which request configuration… |
| 2026-12-14 15:18:09 | [CVE-2026-151515](https://nvd.nist.gov/vuln/detail/CVE-2026-151515) | High | 8.7 | Axios 0.28.0 before 0.35.0 and 1.0.0 before 1.21.0 contains a denial of service vulnerability in formDataToJSON that le… |
| 2026-12-14 15:18:10 | [CVE-2026-151516](https://nvd.nist.gov/vuln/detail/CVE-2026-151516) | High | 8.7 | Axios 0.27.0 before 0.35.0 and 1.0.0 before 1.21.0 contains an uncontrolled resource consumption vulnerability in the d… |
| 2026-12-14 15:18:10 | [CVE-2026-151517](https://nvd.nist.gov/vuln/detail/CVE-2026-151517) | High | 8.7 | Axios from 1.0.0 before 1.21.0 contains an event-loop starvation vulnerability in the Node.js HTTP adapter that allows… |
| 2026-12-14 15:18:10 | [CVE-2026-151518](https://nvd.nist.gov/vuln/detail/CVE-2026-151518) | Low | 2.3 | Axios from 1.7.8 before 1.21.0 contains an origin validation flaw in isURLSameOrigin that allows attackers to obtain XS… |
| 2026-12-14 15:18:10 | [CVE-2026-151519](https://nvd.nist.gov/vuln/detail/CVE-2026-151519) | Medium | 6.9 | Axios from 1.16.1 before 1.21.0 contains a proxy-policy bypass in the Node.js HTTP adapter that reuses a stale CONNECT-… |
| 2026-12-14 15:18:10 | [CVE-2026-151520](https://nvd.nist.gov/vuln/detail/CVE-2026-151520) | Medium | 6.9 | Axios 1.16.0 through 1.22.0 can fail to enforce a configured maxContentLength response limit in its Fetch adapter, beca… |
| 2026-12-14 15:18:11 | [CVE-2026-151521](https://nvd.nist.gov/vuln/detail/CVE-2026-151521) | Medium | 6.3 | Axios from 1.12.2 before 1.21.0 contains a prototype pollution gadget in the fetch adapter that reads an inherited Obje… |
| 2026-12-14 15:18:11 | [CVE-2026-151522](https://nvd.nist.gov/vuln/detail/CVE-2026-151522) | High | 8.7 | Axios 0.20.0 before 0.35.0 and 1.0.0 before 1.21.0 contains an uncontrolled recursion vulnerability in utils.merge(), w… |
| 2026-12-14 15:18:11 | [CVE-2026-151523](https://nvd.nist.gov/vuln/detail/CVE-2026-151523) | Medium | 5.3 | AzuraCast through 0.24.1 contains an information disclosure vulnerability because getFilteredPasswords omits remote rel… |
| 2026-12-14 15:18:11 | [CVE-2026-151524](https://nvd.nist.gov/vuln/detail/CVE-2026-151524) | Medium | 5.3 | AzuraCast through 0.24.1 contains an insecure direct object reference in the podcasts API, which resolves a podcast's p… |
| 2026-12-14 15:18:11 | [CVE-2026-151526](https://nvd.nist.gov/vuln/detail/CVE-2026-151526) | High | 8.5 | AzuraCast through 0.24.1 contains a privilege escalation vulnerability that allows users with the Administer API Keys p… |
| 2026-12-14 15:18:12 | [CVE-2026-151527](https://nvd.nist.gov/vuln/detail/CVE-2026-151527) | High | 7.7 | AzuraCast through 0.24.1 contains a command injection vulnerability that allows users with only Manage Station Media pe… |
| 2026-12-14 15:18:12 | [CVE-2026-151528](https://nvd.nist.gov/vuln/detail/CVE-2026-151528) | Medium | 5.3 | AzuraCast through 0.24.1 contains a server-side request forgery vulnerability that allows low-privilege station users t… |
| 2026-12-14 15:18:12 | [CVE-2026-151529](https://nvd.nist.gov/vuln/detail/CVE-2026-151529) | High | 7.1 | AzuraCast through 0.24.1 accepts a user-supplied intro_path in PUT /api/station/{id}/mount/{mount_id} and streams that… |
| 2026-12-14 15:18:13 | [CVE-2026-151530](https://nvd.nist.gov/vuln/detail/CVE-2026-151530) | High | 8.7 | AzuraCast through 0.24.1 allows OS command execution because each line of a remote playlist is passed unvalidated to Li… |
| 2026-12-14 15:18:13 | [CVE-2026-151531](https://nvd.nist.gov/vuln/detail/CVE-2026-151531) | High | 7.7 | pnpm from 11.5.3 before 11.28.5 contains a verification bypass that lets attackers evade tarball URL binding by wrappin… |
| 2026-12-14 15:18:13 | [CVE-2026-151532](https://nvd.nist.gov/vuln/detail/CVE-2026-151532) | Medium | 5.3 | pnpm before 11.28.1 contains a denial of service vulnerability that allows attackers to exhaust memory through gzip tar… |
| 2026-12-14 15:18:13 | [CVE-2026-151533](https://nvd.nist.gov/vuln/detail/CVE-2026-151533) | Low | 2.3 | Nezha before 2.8.1 contains a time-of-check time-of-use race condition in the /api/v1/batch-delete/notification-group e… |
| 2026-12-14 15:18:14 | [CVE-2026-151534](https://nvd.nist.gov/vuln/detail/CVE-2026-151534) | High | 8.7 | web-token jwt-framework and jwt-library before 4.2.9, jwt-core, jwt-signature-algorithm-rsa and jwt-encryption-algorith… |
| 2026-12-14 15:18:14 | [CVE-2026-151640](https://nvd.nist.gov/vuln/detail/CVE-2026-151640) | Low | 2.3 | Horde Mnemo before 5.0.1 contains an authorization bypass vulnerability in the save_memo action of memo.php that checks… |
| 2026-12-14 15:18:14 | [CVE-2026-151641](https://nvd.nist.gov/vuln/detail/CVE-2026-151641) | Critical | 9.4 | ToolJet before 4.0.11-lts contains an sql injection vulnerability that allows builder accounts to execute SQL as the To… |
| 2026-12-14 15:18:15 | [CVE-2026-151642](https://nvd.nist.gov/vuln/detail/CVE-2026-151642) | High | 8.7 | ToolJet before 4.0.11-lts contains an information disclosure vulnerability in runQuery() that allows unauthenticated at… |
| 2026-12-14 15:18:15 | [CVE-2026-151643](https://nvd.nist.gov/vuln/detail/CVE-2026-151643) | High | 8.7 | ToolJet before 4.0.11-lts contains an information disclosure vulnerability that allows unauthenticated attackers to ret… |
| 2026-12-14 15:18:15 | [CVE-2026-151644](https://nvd.nist.gov/vuln/detail/CVE-2026-151644) | Low | 2.3 | Horde Nag through 5.0.1 contains an authorization bypass vulnerability in SaveTaskController.php that allows authentica… |
| 2026-12-14 15:18:15 | [CVE-2026-151645](https://nvd.nist.gov/vuln/detail/CVE-2026-151645) | High | 8.2 | Memcached 1.6.40 before 1.6.47 contains an out-of-bounds read vulnerability in process_mset_cmd_start() that allows una… |
| 2026-12-14 15:18:15 | [CVE-2026-151646](https://nvd.nist.gov/vuln/detail/CVE-2026-151646) | High | 8.6 | RMQTT through 0.24.0 contains an authorization bypass vulnerability in the rmqtt-acl plugin that allows authenticated M… |
| 2026-12-14 15:18:16 | [CVE-2026-151647](https://nvd.nist.gov/vuln/detail/CVE-2026-151647) | High | 8.5 | Game Music Emu (libgme) before 0.6.6 contains a heap-based buffer overflow vulnerability because Vgm_Emu::load_mem_() a… |
| 2026-12-14 15:18:16 | [CVE-2026-151648](https://nvd.nist.gov/vuln/detail/CVE-2026-151648) | High | 7.3 | Game Music Emu (libgme) before 0.6.6 contains an out-of-bounds write vulnerability because Ay_Emu::apu_addr is never in… |
| 2026-12-14 15:18:16 | [CVE-2026-151649](https://nvd.nist.gov/vuln/detail/CVE-2026-151649) | Medium | 6.9 | id3lib through 3.8.3 contains a heap-based buffer overflow vulnerability caused by ID3_TagImpl::Size() in src/tag_rende… |
| 2026-12-14 15:18:16 | [CVE-2026-151650](https://nvd.nist.gov/vuln/detail/CVE-2026-151650) | Medium | 6.8 | Antiword before 0.38 contains an out-of-bounds read vulnerability in vGet6Stylesheet() and vGet8Stylesheet() in stylesh… |
| 2026-12-14 15:18:16 | [CVE-2026-151651](https://nvd.nist.gov/vuln/detail/CVE-2026-151651) | Medium | 4.8 | antiword before 0.38 contains an out-of-bounds read vulnerability in vSet0SummaryInfo() in summary.c that uses unchecke… |
| 2026-12-14 15:18:17 | [CVE-2026-151652](https://nvd.nist.gov/vuln/detail/CVE-2026-151652) | Medium | 6.8 | AzPainter 3.0.0 through 3.0.13 contains an out-of-bounds read vulnerability in _read_layerinfo_ex_keys() and _read_laye… |
| 2026-12-14 15:18:17 | [CVE-2026-151653](https://nvd.nist.gov/vuln/detail/CVE-2026-151653) | Medium | 6.9 | AzPainter 3.0.0 through 3.0.13 contains an integer overflow vulnerability in _add_unicode_string() in mlk_psd_load.c th… |
| 2026-12-14 15:18:19 | [CVE-2026-8343](https://nvd.nist.gov/vuln/detail/CVE-2026-8343) | Medium | 4.3 | A heap out-of-bounds read vulnerability was found in QEMU. The VNC extended clipboard handler has an off-by-4 bounds ch… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
