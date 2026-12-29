# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 20:18 UTC

New CVEs published between 2026-12-29 19:22 UTC and 2026-12-29 20:18 UTC.

[Full CSV](data/new-cves-2026-12-29T20-18-41-949901Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 19:25:42 | [CVE-2026-159501](https://nvd.nist.gov/vuln/detail/CVE-2026-159501) | Medium | 6.3 | When a client upgraded a connection to TLS with asyncio.StreamWriter.start_tls(), data that was received before the upg… |
| 2026-12-29 19:25:45 | [CVE-2026-160792](https://nvd.nist.gov/vuln/detail/CVE-2026-160792) | High | 8.7 | NUglify before 1.24.2 contains a regular expression denial of service vulnerability in the CSS scanner that allows atta… |
| 2026-12-29 19:25:46 | [CVE-2026-160793](https://nvd.nist.gov/vuln/detail/CVE-2026-160793) | High | 8.7 | NUglify before 1.24.2 contains an uncontrolled recursion vulnerability in the CSS parser that allows attackers who can… |
| 2026-12-29 19:25:46 | [CVE-2026-160794](https://nvd.nist.gov/vuln/detail/CVE-2026-160794) | High | 8.7 | NUglify before 1.24.2 contains an uncontrolled recursion vulnerability in the JavaScript parser that allows attackers w… |
| 2026-12-29 19:25:46 | [CVE-2026-160795](https://nvd.nist.gov/vuln/detail/CVE-2026-160795) | High | 8.7 | SOPE through 5.12.14, the application server framework used by SOGo, contains a path traversal vulnerability in the web… |
| 2026-12-29 19:25:46 | [CVE-2026-160796](https://nvd.nist.gov/vuln/detail/CVE-2026-160796) | High | 7.3 | SellYourSaas prior to commit 10a487b contains an OS command injection vulnerability in scripts/master_move_instance.php… |
| 2026-12-29 19:25:48 | [CVE-2026-161502](https://nvd.nist.gov/vuln/detail/CVE-2026-161502) | Medium | 4.8 | A vulnerability was found in IDRIX VeraCrypt up to 1.26.31. The impacted element is an unknown function of the file Ver… |
| 2026-12-29 19:25:48 | [CVE-2026-161503](https://nvd.nist.gov/vuln/detail/CVE-2026-161503) | Medium | 4.8 | A vulnerability was determined in IDRIX VeraCrypt 1.26.29/1.26.30/1.26.31. This affects the function ProcessMainDeviceC… |
| 2026-12-29 19:25:49 | [CVE-2026-162049](https://nvd.nist.gov/vuln/detail/CVE-2026-162049) | Medium | 5.3 | Rocket.Chat through 9.1.2 contains an insufficient verification of data authenticity vulnerability in the notify-room-u… |
| 2026-12-29 19:25:49 | [CVE-2026-162050](https://nvd.nist.gov/vuln/detail/CVE-2026-162050) | Critical | 9.1 | dj-rest-auth 7.2.0 before 7.3.2 contains an authentication bypass by capture-replay vulnerability in TOTP.validate_code… |
| 2026-12-29 19:25:50 | [CVE-2026-162051](https://nvd.nist.gov/vuln/detail/CVE-2026-162051) | Critical | 9.3 | NocoBase @nocobase/plugin-ai 2.1.0 before 2.2.66 contains a missing authorization vulnerability that allows logged-in u… |
| 2026-12-29 19:25:50 | [CVE-2026-162052](https://nvd.nist.gov/vuln/detail/CVE-2026-162052) | High | 8.5 | Logseq through 2.0.4 exposes a dangerous method via call-api in sci.cljs that allows attackers to invoke privileged win… |
| 2026-12-29 19:25:50 | [CVE-2026-162053](https://nvd.nist.gov/vuln/detail/CVE-2026-162053) | Medium | 6.9 | Coder 2.37.0 through 2.37.15 contains a server-side request forgery vulnerability in isBlockedMCPDiscoveryAddr() becaus… |
| 2026-12-29 19:25:50 | [CVE-2026-162054](https://nvd.nist.gov/vuln/detail/CVE-2026-162054) | Medium | 6.9 | Documenso through 2.23.1 contains an authentication bypass vulnerability in handleV1Loader() that allows unauthenticate… |
| 2026-12-29 19:25:51 | [CVE-2026-162055](https://nvd.nist.gov/vuln/detail/CVE-2026-162055) | Medium | 6.9 | Documenso through 2.23.1 contains an authentication bypass vulnerability in getEnvelopeForDirectTemplateSigning() that… |
| 2026-12-29 19:25:51 | [CVE-2026-162056](https://nvd.nist.gov/vuln/detail/CVE-2026-162056) | High | 8.7 | PGYER CodeFever before commit 665d40d contains an OS command injection vulnerability in GitCommand::getCommitList() tha… |
| 2026-12-29 19:25:51 | [CVE-2026-162057](https://nvd.nist.gov/vuln/detail/CVE-2026-162057) | High | 7.1 | Magpie 0.1.4629 before 0.1.7844 contains a missing authorization vulnerability in the MCP router's run_code tool that l… |
| 2026-12-29 19:25:51 | [CVE-2026-162058](https://nvd.nist.gov/vuln/detail/CVE-2026-162058) | Critical | 9.1 | Nebulynk before 0.8.6 contains an authentication bypass vulnerability in backend/src/authentication.js that exposes the… |
| 2026-12-29 19:25:52 | [CVE-2026-162059](https://nvd.nist.gov/vuln/detail/CVE-2026-162059) | High | 8.6 | Skyvern before 1.0.60 contains an incomplete denylist vulnerability in is_safe_script_code() that allows authenticated… |
| 2026-12-29 19:25:52 | [CVE-2026-162060](https://nvd.nist.gov/vuln/detail/CVE-2026-162060) | Medium | 6.9 | xiaoju-survey through 1.3.4 contains a missing authentication vulnerability in AIGenerateController.callDeepseek() that… |
| 2026-12-29 19:25:52 | [CVE-2026-162061](https://nvd.nist.gov/vuln/detail/CVE-2026-162061) | High | 8.7 | S3Proxy 4.2.0 before 4.4.0 contains an uncontrolled resource allocation vulnerability in ChunkedInputStream that allows… |
| 2026-12-29 19:25:52 | [CVE-2026-162062](https://nvd.nist.gov/vuln/detail/CVE-2026-162062) | High | 8.6 | Krayin CRM before 2.2.9 contains a password reset poisoning vulnerability that allows unauthenticated attackers to hija… |
| 2026-12-29 19:25:53 | [CVE-2026-162063](https://nvd.nist.gov/vuln/detail/CVE-2026-162063) | Medium | 5.1 | UnoPim 3.0.0 before 3.1.5 contains a stored cross-site scripting vulnerability that allows authenticated users to injec… |
| 2026-12-29 19:25:53 | [CVE-2026-162064](https://nvd.nist.gov/vuln/detail/CVE-2026-162064) | Low | 2.3 | DeepWiki-Open through commit ae9300c contains a sensitive information exposure vulnerability that leaks private-reposit… |
| 2026-12-29 19:25:53 | [CVE-2026-162065](https://nvd.nist.gov/vuln/detail/CVE-2026-162065) | Critical | 9.3 | jiuwenswarm through 0.2.11 contains a missing authentication vulnerability in the JiuwenBox sandbox server, which liste… |
| 2026-12-29 19:25:53 | [CVE-2026-162066](https://nvd.nist.gov/vuln/detail/CVE-2026-162066) | Medium | 6.9 | DjVuLibre through 3.5.30.1 contains a format string vulnerability in DjVuFile::decode_chunk() that concatenates an indi… |
| 2026-12-29 19:25:54 | [CVE-2026-162067](https://nvd.nist.gov/vuln/detail/CVE-2026-162067) | Medium | 6.9 | DjVuLibre through 3.5.30.1 contains a format string vulnerability in DjVuMessageLite::InsertArg() that passes substitut… |
| 2026-12-29 19:25:54 | [CVE-2026-162068](https://nvd.nist.gov/vuln/detail/CVE-2026-162068) | Medium | 5.3 | Experiential through 0.8.2 contains an incorrect authorization vulnerability in BatchControlPlane.batch_create() that a… |
| 2026-12-29 19:25:54 | [CVE-2026-162069](https://nvd.nist.gov/vuln/detail/CVE-2026-162069) | Medium | 5.3 | DeepWiki-Open through commit ae9300c contains a cache poisoning vulnerability in Repo._extract_repo_name that derives c… |
| 2026-12-29 19:25:54 | [CVE-2026-162070](https://nvd.nist.gov/vuln/detail/CVE-2026-162070) | Low | 2.3 | DeepWiki-Open through commit ae9300c contains a cross-site scripting vulnerability in the Slides view that renders mode… |
| 2026-12-29 19:25:55 | [CVE-2026-162071](https://nvd.nist.gov/vuln/detail/CVE-2026-162071) | High | 7.7 | AstronRPA through 1.1.9 contains a code injection vulnerability in the astronverse-cua computer-use agent that allows a… |
| 2026-12-29 19:25:55 | [CVE-2026-162072](https://nvd.nist.gov/vuln/detail/CVE-2026-162072) | High | 7.1 | qpdf before 12.4.4 contains an allocation of resources without limits vulnerability in Lin::readHPageOffset() that boun… |
| 2026-12-29 19:25:55 | [CVE-2026-162073](https://nvd.nist.gov/vuln/detail/CVE-2026-162073) | High | 7.1 | qpdf before 12.4.4 contains an allocation of resources without limits vulnerability in Lin::checkHSharedObject() and Li… |
| 2026-12-29 19:25:55 | [CVE-2026-162074](https://nvd.nist.gov/vuln/detail/CVE-2026-162074) | High | 7.1 | UVdesk core-framework through 1.1.7 contains an incorrect authorization vulnerability in TicketXHR::getTicketQuickViewD… |
| 2026-12-29 19:25:56 | [CVE-2026-162075](https://nvd.nist.gov/vuln/detail/CVE-2026-162075) | High | 7.6 | Termix before 26.10.0 contains an authentication bypass vulnerability in the remember-this-device feature that allows a… |
| 2026-12-29 19:25:56 | [CVE-2026-162076](https://nvd.nist.gov/vuln/detail/CVE-2026-162076) | Critical | 9.2 | Rasa through 3.6.21 contains a path traversal vulnerability in _pull_model_and_fingerprint() in rasa/core/agent.py that… |
| 2026-12-29 19:25:56 | [CVE-2026-162077](https://nvd.nist.gov/vuln/detail/CVE-2026-162077) | Medium | 6.9 | Rasa through 3.6.21 contains an insufficient verification of data authenticity vulnerability in the /webhook routes of… |
| 2026-12-29 19:25:56 | [CVE-2026-162078](https://nvd.nist.gov/vuln/detail/CVE-2026-162078) | Critical | 9.3 | UVdesk core-framework through 1.1.7 contains a path traversal vulnerability in TicketService::saveThreadEmailAttachment… |
| 2026-12-29 19:25:57 | [CVE-2026-162079](https://nvd.nist.gov/vuln/detail/CVE-2026-162079) | High | 7.2 | UVdesk core-framework through 1.1.7 contains a missing authorization vulnerability that allows authenticated non-admini… |
| 2026-12-29 19:25:57 | [CVE-2026-162080](https://nvd.nist.gov/vuln/detail/CVE-2026-162080) | Medium | 5.3 | UVdesk core-framework through 1.1.7 contains an authorization bypass vulnerability in AccountXHR::savedFiltersXHR() tha… |
| 2026-12-29 19:25:57 | [CVE-2026-162081](https://nvd.nist.gov/vuln/detail/CVE-2026-162081) | Critical | 9.1 | CoAI through 4.0.0 contains an improper certificate validation vulnerability in newClient() in utils/net.go that disabl… |
| 2026-12-29 19:25:57 | [CVE-2026-162082](https://nvd.nist.gov/vuln/detail/CVE-2026-162082) | High | 8.7 | gh-dash through 4.28.1 contains an OS command injection vulnerability in runCustomIssueCommand() and runCustomCommand()… |
| 2026-12-29 19:25:57 | [CVE-2026-162083](https://nvd.nist.gov/vuln/detail/CVE-2026-162083) | High | 7.1 | Mapas Culturais 7.6.0 before 7.9.2 contains a missing authorization vulnerability in the OpportunityWorkplan Workplan c… |
| 2026-12-29 19:25:58 | [CVE-2026-162097](https://nvd.nist.gov/vuln/detail/CVE-2026-162097) | Medium | 5.7 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.5, src/header.ts joins the ustar prefix field… |
| 2026-12-29 19:25:58 | [CVE-2026-162098](https://nvd.nist.gov/vuln/detail/CVE-2026-162098) | Medium | 5.3 | A flaw was found in Quay. Improper validation of Open Authorization (OAuth) redirect addresses allows the system to acc… |
| 2026-12-29 19:25:58 | [CVE-2026-162099](https://nvd.nist.gov/vuln/detail/CVE-2026-162099) | Medium | 5.7 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.5, GNU L and K entries followed by a PAX heade… |
| 2026-12-29 19:25:59 | [CVE-2026-162100](https://nvd.nist.gov/vuln/detail/CVE-2026-162100) | Medium | 5.7 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.5, src/header.ts accepts a ustar header with r… |
| 2026-12-29 19:25:59 | [CVE-2026-162101](https://nvd.nist.gov/vuln/detail/CVE-2026-162101) | Medium | 5.7 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.4, src/parser.ts silently skips a PAX extended… |
| 2026-12-29 19:25:59 | [CVE-2026-162102](https://nvd.nist.gov/vuln/detail/CVE-2026-162102) | Medium | 6.9 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.3, checks in src/parser.ts that refuse a heade… |
| 2026-12-29 19:25:59 | [CVE-2026-162103](https://nvd.nist.gov/vuln/detail/CVE-2026-162103) | High | 8.1 | HTML Minifier is an HTML minifier written in JavaScript. Prior to 5.6.4, HTML Minifier could create template delimiters… |
| 2026-12-29 19:26:00 | [CVE-2026-162104](https://nvd.nist.gov/vuln/detail/CVE-2026-162104) | Medium | 4.7 | HTML Minifier is a highly effective, configurable, and well-tested web page minifier. From 0.6.0 until 5.6.3, with mini… |
| 2026-12-29 19:26:00 | [CVE-2026-162106](https://nvd.nist.gov/vuln/detail/CVE-2026-162106) | Medium | 6.1 | HTML Minifier is an HTML minifier written in JavaScript. From 1.0.0 until 5.6.2, the default ignoreCustomFragments patt… |
| 2026-12-29 19:26:00 | [CVE-2026-162107](https://nvd.nist.gov/vuln/detail/CVE-2026-162107) | Medium | 6.1 | HTML Minifier is an HTML minifier written in JavaScript. Prior to 5.6.1, the minifiers can interpret malformed end tags… |
| 2026-12-29 19:26:00 | [CVE-2026-162109](https://nvd.nist.gov/vuln/detail/CVE-2026-162109) | Medium | 6.1 | HTML Minifier is an HTML minifier written in JavaScript. Prior to 5.6.1, the minifiers process noscript, noframes, and… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
