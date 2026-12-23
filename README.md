# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 16:19 UTC

New CVEs published between 2026-12-23 15:18 UTC and 2026-12-23 16:19 UTC.

[Full CSV](data/new-cves-2026-12-23T16-19-25-489413Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 15:18:51 | [CVE-2026-158821](https://nvd.nist.gov/vuln/detail/CVE-2026-158821) | High | 8.7 | web2Project before 5.0.0 contains an sql injection vulnerability in the do_user_aed.php sign-up handler that allows una… |
| 2026-12-23 15:18:51 | [CVE-2026-158822](https://nvd.nist.gov/vuln/detail/CVE-2026-158822) | High | 7.1 | MediKeep 0.20.0 before 0.73.0 contains a path traversal vulnerability that allows authenticated attackers to read arbit… |
| 2026-12-23 15:18:51 | [CVE-2026-158823](https://nvd.nist.gov/vuln/detail/CVE-2026-158823) | Medium | 5.3 | Teable before 2026-09-02T03-16-51Z.2899 contains a server-side request forgery vulnerability in DataDbPreflightService.… |
| 2026-12-23 15:18:51 | [CVE-2026-158824](https://nvd.nist.gov/vuln/detail/CVE-2026-158824) | Medium | 5.3 | Simple Machines Forum (SMF) 2.1.0 before 2.1.8 contains a server-side request forgery vulnerability in profileSaveAvata… |
| 2026-12-23 15:18:52 | [CVE-2026-158825](https://nvd.nist.gov/vuln/detail/CVE-2026-158825) | High | 8.7 | TanStack devtools-vite through 0.8.8 contains a cross-site request forgery vulnerability in the ServerEventBus that acc… |
| 2026-12-23 15:18:52 | [CVE-2026-158826](https://nvd.nist.gov/vuln/detail/CVE-2026-158826) | Medium | 5.3 | Flextype CMS through 1.0.0-alpha.3 contains an incorrect authorization vulnerability in the Entries REST API that allow… |
| 2026-12-23 15:18:52 | [CVE-2026-158827](https://nvd.nist.gov/vuln/detail/CVE-2026-158827) | Critical | 9.1 | Komodo 2.0.0 before 2.4.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to act… |
| 2026-12-23 15:18:52 | [CVE-2026-158828](https://nvd.nist.gov/vuln/detail/CVE-2026-158828) | High | 7.1 | Blackboard LMS from commit bb385c2 through commit 9fe7d64 contains an authorization bypass vulnerability in ReportsCont… |
| 2026-12-23 15:18:52 | [CVE-2026-158829](https://nvd.nist.gov/vuln/detail/CVE-2026-158829) | High | 7.1 | Blackboard LMS through 0.1.15 contains a missing authorization vulnerability in TeamsController#all_users and UserSearc… |
| 2026-12-23 15:18:53 | [CVE-2026-158830](https://nvd.nist.gov/vuln/detail/CVE-2026-158830) | Medium | 5.3 | Blackboard LMS from commit 97596fe through commit 9fe7d64 contains a missing authorization vulnerability in MaterialsCo… |
| 2026-12-23 15:18:53 | [CVE-2026-158831](https://nvd.nist.gov/vuln/detail/CVE-2026-158831) | Medium | 5.3 | Blackboard LMS 0.1.8 through 0.1.15 contains an authorization bypass vulnerability in Embeds::VideosController#show tha… |
| 2026-12-23 15:18:53 | [CVE-2026-158832](https://nvd.nist.gov/vuln/detail/CVE-2026-158832) | Medium | 5.3 | Blackboard LMS 0.1.7 through 0.1.15 contains a reflected cross-site scripting vulnerability in Commons::AlertModalContr… |
| 2026-12-23 15:18:53 | [CVE-2026-158833](https://nvd.nist.gov/vuln/detail/CVE-2026-158833) | Medium | 6.9 | Blackboard LMS from commit e5caf2c through commit 9fe7d64 contains a missing authentication vulnerability in the Chatwo… |
| 2026-12-23 15:18:53 | [CVE-2026-158838](https://nvd.nist.gov/vuln/detail/CVE-2026-158838) | Medium | 6.9 | Arcjet JavaScript SDK packages arcjet, @arcjet/analyze and @arcjet/redact before 1.12.0 contain an uncontrolled recursi… |
| 2026-12-23 15:18:53 | [CVE-2026-158876](https://nvd.nist.gov/vuln/detail/CVE-2026-158876) | High | 8.7 | Goccy go-json 0.10.0 before 0.12.0 contains a NULL pointer dereference vulnerability in the JSON Path Get methods in in… |
| 2026-12-23 15:18:54 | [CVE-2026-158877](https://nvd.nist.gov/vuln/detail/CVE-2026-158877) | Medium | 6.8 | Graphify before 0.9.70 contains a local file read vulnerability in _cpp_preprocess() that allows attackers to read vict… |
| 2026-12-23 15:18:54 | [CVE-2026-158878](https://nvd.nist.gov/vuln/detail/CVE-2026-158878) | Medium | 6.0 | Plannotator before 0.28.21 contains a cross-site request forgery vulnerability in its local plan review server, which a… |
| 2026-12-23 15:18:54 | [CVE-2026-158879](https://nvd.nist.gov/vuln/detail/CVE-2026-158879) | Critical | 9.3 | InsForge through 2.3.5 contains an authentication bypass vulnerability in findOrCreateThirdPartyUser() that links OAuth… |
| 2026-12-23 15:18:54 | [CVE-2026-158880](https://nvd.nist.gov/vuln/detail/CVE-2026-158880) | High | 7.1 | code-review-graph before 2.4.0 contains a path traversal vulnerability in get_review_context() that allows attackers to… |
| 2026-12-23 15:18:54 | [CVE-2026-158881](https://nvd.nist.gov/vuln/detail/CVE-2026-158881) | High | 8.5 | ngboost 0.5.10 before 0.7.0 contains a deserialization of untrusted data vulnerability in load_ngboost_model() in ngboo… |
| 2026-12-23 15:18:55 | [CVE-2026-158882](https://nvd.nist.gov/vuln/detail/CVE-2026-158882) | Medium | 5.3 | Aimeos 2026.10.1 before 2026.10.4 contains an incorrect authorization vulnerability that allows unverified sellers to a… |
| 2026-12-23 15:18:55 | [CVE-2026-158883](https://nvd.nist.gov/vuln/detail/CVE-2026-158883) | Critical | 9.3 | Gravitee API Management through 4.9.42, 4.10.x before 4.10.48, 4.11.x before 4.11.45, 4.12.x before 4.12.39, 4.13.x bef… |
| 2026-12-23 15:18:55 | [CVE-2026-158884](https://nvd.nist.gov/vuln/detail/CVE-2026-158884) | High | 7.6 | Gravitee API Management 4.9.0 before 4.9.38, 4.10.0 before 4.10.34, 4.11.0 before 4.11.31, and 4.12.0 before 4.12.24 co… |
| 2026-12-23 15:18:55 | [CVE-2026-158885](https://nvd.nist.gov/vuln/detail/CVE-2026-158885) | High | 8.7 | Osmocom libosmo-sigtran through 2.3.0 contains a denial of service vulnerability in xua_to_msg() that allocates a fixed… |
| 2026-12-23 15:18:55 | [CVE-2026-158886](https://nvd.nist.gov/vuln/detail/CVE-2026-158886) | High | 8.7 | Osmocom libosmocore 1.13.0 through 1.14.2 contains a NULL pointer dereference vulnerability in iofd_handle_segmented_re… |
| 2026-12-23 15:18:56 | [CVE-2026-158887](https://nvd.nist.gov/vuln/detail/CVE-2026-158887) | High | 8.7 | Osmocom libosmo-netif 1.4.0 through 1.8.0 contains a denial of service vulnerability in osmo_ipa_segmentation_cb() in s… |
| 2026-12-23 15:18:56 | [CVE-2026-158888](https://nvd.nist.gov/vuln/detail/CVE-2026-158888) | High | 8.7 | Mirage before 0.0.2 contains an origin validation error in its local daemon that allows remote attackers to access the… |
| 2026-12-23 15:18:56 | [CVE-2026-158889](https://nvd.nist.gov/vuln/detail/CVE-2026-158889) | High | 7.7 | Ruflo before 3.7.0-alpha.70 contains an improper signature verification vulnerability in PluginDiscoveryService where v… |
| 2026-12-23 15:18:56 | [CVE-2026-158890](https://nvd.nist.gov/vuln/detail/CVE-2026-158890) | Medium | 5.3 | files-sdk 1.0.0 before 1.5.0 contains a metadata sidecar overwrite vulnerability in the fs adapter because resolveKeyPa… |
| 2026-12-23 15:18:57 | [CVE-2026-158891](https://nvd.nist.gov/vuln/detail/CVE-2026-158891) | High | 8.7 | Atlas before alpha-0.3.1 contains a cross-site scripting vulnerability in the reader view because sanitize_html in know… |
| 2026-12-23 15:18:57 | [CVE-2026-158892](https://nvd.nist.gov/vuln/detail/CVE-2026-158892) | Medium | 6.9 | Presenton 0.4.7-beta before 0.8.7-beta contains a path traversal vulnerability that allows unauthenticated attackers to… |
| 2026-12-23 15:18:57 | [CVE-2026-158897](https://nvd.nist.gov/vuln/detail/CVE-2026-158897) | Critical | 9.3 | tick-stock-panel before 0.1.86 contains a code injection vulnerability that allows unauthenticated attackers to bypass… |
| 2026-12-23 15:18:57 | [CVE-2026-158898](https://nvd.nist.gov/vuln/detail/CVE-2026-158898) | Medium | 5.3 | infinite-canvas before 0.2.1 contains an open redirect vulnerability in post-login redirect handling that only checks w… |
| 2026-12-23 15:18:57 | [CVE-2026-158899](https://nvd.nist.gov/vuln/detail/CVE-2026-158899) | Medium | 5.3 | Smallcode before 1.1.0 contains a server-side request forgery vulnerability that allows attackers to bypass the SSRF gu… |
| 2026-12-23 15:18:57 | [CVE-2026-158900](https://nvd.nist.gov/vuln/detail/CVE-2026-158900) | High | 8.2 | dlt through 1.34.0 contains a server-side request forgery vulnerability in BaseNextUrlPaginator.update_request() that a… |
| 2026-12-23 15:18:58 | [CVE-2026-158901](https://nvd.nist.gov/vuln/detail/CVE-2026-158901) | High | 8.7 | DeepTutor through 1.7.7 contains a permissive CORS policy vulnerability that allows any origin with credentials when au… |
| 2026-12-23 15:18:58 | [CVE-2026-158902](https://nvd.nist.gov/vuln/detail/CVE-2026-158902) | High | 7.1 | Earendil-works Absurd through 0.5.1 contains a missing authentication vulnerability in the Habitat dashboard that allow… |
| 2026-12-23 15:18:58 | [CVE-2026-19180](https://nvd.nist.gov/vuln/detail/CVE-2026-19180) | Critical | 9.4 | Missing authentication for critical function vulnerability in XONA CSG. This issue affects CSG: 5.3.0. |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
