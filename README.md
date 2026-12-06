# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-06 01:19 UTC

New CVEs published between 2026-12-06 00:22 UTC and 2026-12-06 01:19 UTC.

[Full CSV](data/new-cves-2026-12-06T01-19-32-093248Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-06 01:17:10 | [CVE-2025-71479](https://nvd.nist.gov/vuln/detail/CVE-2025-71479) | Medium | 5.3 | pyLoad before 0.5.0b3.dev89 contains a log injection vulnerability in the /json/add_package API because newline charact… |
| 2026-12-06 01:18:09 | [CVE-2026-145362](https://nvd.nist.gov/vuln/detail/CVE-2026-145362) | Medium | 4.8 | VideoLAN libdca through 0.0.7 contains an out-of-bounds read vulnerability in dca_subframe_header() in parse.c that all… |
| 2026-12-06 01:18:09 | [CVE-2026-145363](https://nvd.nist.gov/vuln/detail/CVE-2026-145363) | Medium | 6.8 | VideoLAN libdca through 0.0.7 contains an out-of-bounds read vulnerability in bitstream_fill_current() because the bits… |
| 2026-12-06 01:18:09 | [CVE-2026-145578](https://nvd.nist.gov/vuln/detail/CVE-2026-145578) | High | 8.9 | Dockhand from 1.0.18 before 1.0.50 contains a command injection vulnerability that allows non-administrator users to ex… |
| 2026-12-06 01:18:09 | [CVE-2026-145579](https://nvd.nist.gov/vuln/detail/CVE-2026-145579) | Medium | 5.1 | Dockhand before 1.0.58 contains a server-side request forgery vulnerability that allows attackers with settings:edit ac… |
| 2026-12-06 01:18:09 | [CVE-2026-145580](https://nvd.nist.gov/vuln/detail/CVE-2026-145580) | Medium | 5.1 | Dockhand before 1.0.58 contains a server-side request forgery vulnerability that allows users with settings:edit permis… |
| 2026-12-06 01:18:10 | [CVE-2026-145581](https://nvd.nist.gov/vuln/detail/CVE-2026-145581) | High | 8.7 | Dockhand before 1.0.43 contains a missing authorization vulnerability in the server.js WebSocket terminal handler that… |
| 2026-12-06 01:18:10 | [CVE-2026-145582](https://nvd.nist.gov/vuln/detail/CVE-2026-145582) | High | 7.1 | Crawl4AI before 0.9.6 contains a denial of service vulnerability that allows authenticated API clients to exhaust brows… |
| 2026-12-06 01:18:10 | [CVE-2026-145583](https://nvd.nist.gov/vuln/detail/CVE-2026-145583) | Medium | 5.3 | Crawl4AI before 0.9.6 contains a resource exhaustion vulnerability in its Docker API server that allows authenticated c… |
| 2026-12-06 01:18:10 | [CVE-2026-145584](https://nvd.nist.gov/vuln/detail/CVE-2026-145584) | High | 7.1 | Crawl4AI before 0.9.6 contains a denial of service vulnerability that allows authenticated API clients to stall the Doc… |
| 2026-12-06 01:18:10 | [CVE-2026-145585](https://nvd.nist.gov/vuln/detail/CVE-2026-145585) | High | 7.1 | Crawl4AI before 0.9.6 contains a denial of service vulnerability in the Docker API server's BodySizeLimitMiddleware, wh… |
| 2026-12-06 01:18:11 | [CVE-2026-145586](https://nvd.nist.gov/vuln/detail/CVE-2026-145586) | Medium | 6.0 | Crawl4AI before 0.9.6 Docker API server contains an information disclosure vulnerability that allows authenticated API… |
| 2026-12-06 01:18:11 | [CVE-2026-145587](https://nvd.nist.gov/vuln/detail/CVE-2026-145587) | High | 7.1 | Crawl4AI before 0.9.6 contains an uncontrolled resource consumption vulnerability in AsyncUrlSeeder and DomainMapper th… |
| 2026-12-06 01:18:11 | [CVE-2026-145588](https://nvd.nist.gov/vuln/detail/CVE-2026-145588) | High | 7.1 | Crawl4AI Docker server before 0.9.6 contains a memory exhaustion vulnerability that allows authenticated API clients to… |
| 2026-12-06 01:18:11 | [CVE-2026-145589](https://nvd.nist.gov/vuln/detail/CVE-2026-145589) | High | 7.7 | Crawl4AI before 0.9.6 declares a brotli>=1.1.0 dependency that permits, and its Docker image ships, brotli versions aff… |
| 2026-12-06 01:18:12 | [CVE-2026-145590](https://nvd.nist.gov/vuln/detail/CVE-2026-145590) | High | 7.1 | Crawl4AI before 0.9.6 contains a ReDoS gate bypass in _has_regex_field() in crawl4ai/async_configs.py, which rejects on… |
| 2026-12-06 01:18:12 | [CVE-2026-145591](https://nvd.nist.gov/vuln/detail/CVE-2026-145591) | Low | 2.3 | Crawl4AI Docker server before 0.9.6 contains an information disclosure vulnerability that allows authenticated API clie… |
| 2026-12-06 01:18:12 | [CVE-2026-145592](https://nvd.nist.gov/vuln/detail/CVE-2026-145592) | Medium | 6.9 | Crawl4AI before 0.9.6 contains a server-side request forgery vulnerability in its Docker API server that allows API cli… |
| 2026-12-06 01:18:12 | [CVE-2026-145593](https://nvd.nist.gov/vuln/detail/CVE-2026-145593) | High | 7.1 | WWBN AVideo before 29.9.0 contains a missing authorization vulnerability in playlist management that allows registered… |
| 2026-12-06 01:18:12 | [CVE-2026-145594](https://nvd.nist.gov/vuln/detail/CVE-2026-145594) | Medium | 6.9 | WWBN AVideo before 29.9.0 contains a missing authorization vulnerability in objects/comments.json.php that lets unauthe… |
| 2026-12-06 01:18:13 | [CVE-2026-145595](https://nvd.nist.gov/vuln/detail/CVE-2026-145595) | Medium | 6.9 | SiYuan before 3.8.12 contains an uncontrolled resource consumption vulnerability where completed OIDC callback records… |
| 2026-12-06 01:18:13 | [CVE-2026-145596](https://nvd.nist.gov/vuln/detail/CVE-2026-145596) | Medium | 5.3 | SiYuan before 3.8.12 contains an information disclosure vulnerability in /api/system/getConf, where non-administrator c… |
| 2026-12-06 01:18:13 | [CVE-2026-145597](https://nvd.nist.gov/vuln/detail/CVE-2026-145597) | Medium | 5.3 | SiYuan before 3.8.12 contains an information disclosure vulnerability that allows authenticated publish Readers to read… |
| 2026-12-06 01:18:13 | [CVE-2026-145598](https://nvd.nist.gov/vuln/detail/CVE-2026-145598) | Medium | 6.0 | SiYuan before 3.8.12 fully decompresses Zstandard-encoded WebDAV sync index data without bounding decoded output before… |
| 2026-12-06 01:18:13 | [CVE-2026-145599](https://nvd.nist.gov/vuln/detail/CVE-2026-145599) | Medium | 5.3 | SiYuan before 3.8.12 contains a missing authorization vulnerability that allows authenticated publish Readers to read p… |
| 2026-12-06 01:18:14 | [CVE-2026-145600](https://nvd.nist.gov/vuln/detail/CVE-2026-145600) | High | 8.8 | SiYuan before 3.8.12 contains an OAuth mix-up vulnerability in the MCP OAuth callback route that accepts state-valid au… |
| 2026-12-06 01:18:14 | [CVE-2026-145601](https://nvd.nist.gov/vuln/detail/CVE-2026-145601) | High | 7.1 | SiYuan before 3.8.12 contains a missing authorization vulnerability that allows authenticated Reader users to read inde… |
| 2026-12-06 01:18:14 | [CVE-2026-145602](https://nvd.nist.gov/vuln/detail/CVE-2026-145602) | High | 7.7 | SiYuan from 3.8.10 before 3.8.12 contains a DOM-based cross-site scripting vulnerability in AgentSessionPanel.ts, where… |
| 2026-12-06 01:18:14 | [CVE-2026-145603](https://nvd.nist.gov/vuln/detail/CVE-2026-145603) | High | 8.2 | Guzzle before 7.16.5 and 8.5.4 contains a proxy bypass vulnerability in its built-in cURL handlers, which pass malforme… |
| 2026-12-06 01:18:14 | [CVE-2026-145605](https://nvd.nist.gov/vuln/detail/CVE-2026-145605) | High | 7.6 | Adminer before 6.3.1 contains a remote code execution vulnerability that allows authenticated users to create arbitrary… |
| 2026-12-06 01:18:15 | [CVE-2026-145607](https://nvd.nist.gov/vuln/detail/CVE-2026-145607) | High | 8.5 | MONAI before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleAlgo.get_score() that evaluates the ckpt_… |
| 2026-12-06 01:18:15 | [CVE-2026-145608](https://nvd.nist.gov/vuln/detail/CVE-2026-145608) | High | 8.5 | MONAI from 1.0.0 before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleGen that allows attackers to e… |
| 2026-12-06 01:18:15 | [CVE-2026-145609](https://nvd.nist.gov/vuln/detail/CVE-2026-145609) | High | 7.2 | MONAI before 1.6.2 contains an unsafe class loading vulnerability in nnunet_bundle.py that allows attackers to invoke a… |
| 2026-12-06 01:18:15 | [CVE-2026-145610](https://nvd.nist.gov/vuln/detail/CVE-2026-145610) | High | 8.5 | MONAI before 1.6.2 contains a code injection vulnerability in monai.auto3dseg.utils.algo_from_json(), which copies _sta… |
| 2026-12-06 01:18:15 | [CVE-2026-145606](https://nvd.nist.gov/vuln/detail/CVE-2026-145606) | Critical | 9.2 | Contrast before 1.26.2 ships guest images with systemd-gpt-auto-generator enabled, which at boot mounts or activates pl… |
| 2026-12-06 01:18:16 | [CVE-2026-145612](https://nvd.nist.gov/vuln/detail/CVE-2026-145612) | Medium | 5.8 | MONAI from 1.2.0 before 1.6.2 contains an argument injection vulnerability in Auto3DSeg EnsembleRunner that lets attack… |
| 2026-12-06 01:18:16 | [CVE-2026-145613](https://nvd.nist.gov/vuln/detail/CVE-2026-145613) | High | 7.3 | MONAI from 1.0.0 before 1.6.2 contains an OS command injection vulnerability in Auto3DSeg AutoRunner that allows attack… |
| 2026-12-06 01:18:16 | [CVE-2026-145614](https://nvd.nist.gov/vuln/detail/CVE-2026-145614) | High | 8.7 | MONAI before 1.6.2 contains an arbitrary code execution vulnerability in monai.apps.mmars.load_from_mmar(), which impor… |
| 2026-12-06 01:18:16 | [CVE-2026-145615](https://nvd.nist.gov/vuln/detail/CVE-2026-145615) | Medium | 6.9 | Snipe-IT before 8.8.0 ships an insecure default configuration in config/trustedproxy.php that trusts all proxy IP addre… |
| 2026-12-06 01:18:16 | [CVE-2026-145616](https://nvd.nist.gov/vuln/detail/CVE-2026-145616) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability that allows authenticated users to read accesso… |
| 2026-12-06 01:18:16 | [CVE-2026-145611](https://nvd.nist.gov/vuln/detail/CVE-2026-145611) | High | 8.7 | MONAI before 1.6.2 contains a path traversal vulnerability in BundleAlgo.export_to_disk() that fails to verify that a c… |
| 2026-12-06 01:18:17 | [CVE-2026-145617](https://nvd.nist.gov/vuln/detail/CVE-2026-145617) | High | 8.3 | Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability in BulkUsersController::destroy() that allows c… |
| 2026-12-06 01:18:17 | [CVE-2026-145618](https://nvd.nist.gov/vuln/detail/CVE-2026-145618) | High | 7.1 | Snipe-IT before 8.8.0 contains an authorization flaw in BulkUsersController::destroy that allows authenticated users to… |
| 2026-12-06 01:18:17 | [CVE-2026-145619](https://nvd.nist.gov/vuln/detail/CVE-2026-145619) | Medium | 5.3 | Snipe-IT from 8.7.0 before 8.8.0 contains an open redirect vulnerability in Helper::sameOriginUrl() that allows unauthe… |
| 2026-12-06 01:18:17 | [CVE-2026-145620](https://nvd.nist.gov/vuln/detail/CVE-2026-145620) | Critical | 9.3 | Snipe-IT before 8.8.0 contains a stored cross-site scripting vulnerability because uploaded-file notes are HTML-encoded… |
| 2026-12-06 01:18:17 | [CVE-2026-145621](https://nvd.nist.gov/vuln/detail/CVE-2026-145621) | Medium | 5.3 | Snipe-IT from 8.6.2 before 8.8.0 contains an authorization bypass vulnerability that allows authenticated non-superuser… |
| 2026-12-06 01:18:18 | [CVE-2026-145622](https://nvd.nist.gov/vuln/detail/CVE-2026-145622) | Medium | 6.9 | Snipe-IT before 8.8.0 contains an information disclosure vulnerability that allows unauthenticated attackers to enumera… |
| 2026-12-06 01:18:18 | [CVE-2026-145623](https://nvd.nist.gov/vuln/detail/CVE-2026-145623) | Medium | 5.1 | Snipe-IT before 8.8.0 contains a CSV formula injection vulnerability in ReportsController postCustom that allows users… |
| 2026-12-06 01:18:18 | [CVE-2026-145624](https://nvd.nist.gov/vuln/detail/CVE-2026-145624) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability in CompanyableTrait::canCheckoutTo() that allows l… |
| 2026-12-06 01:18:18 | [CVE-2026-145625](https://nvd.nist.gov/vuln/detail/CVE-2026-145625) | Medium | 5.3 | Snipe-IT before 8.8.0 contains a stored CSS injection vulnerability that allows low-privileged users with statuslabels.… |
| 2026-12-06 01:18:18 | [CVE-2026-145626](https://nvd.nist.gov/vuln/detail/CVE-2026-145626) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an improper authorization vulnerability that allows scoped users.edit holders to detach… |
| 2026-12-06 01:18:19 | [CVE-2026-145627](https://nvd.nist.gov/vuln/detail/CVE-2026-145627) | Critical | 9.3 | Snipe-IT from 8.7.0 before 8.8.0 contains a CSS injection vulnerability that allows superusers to bypass the Custom CSS… |
| 2026-12-06 01:18:19 | [CVE-2026-145628](https://nvd.nist.gov/vuln/detail/CVE-2026-145628) | Medium | 6.9 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows company-scoped users with edit users p… |
| 2026-12-06 01:18:19 | [CVE-2026-145629](https://nvd.nist.gov/vuln/detail/CVE-2026-145629) | High | 7.1 | Snipe-IT before 8.8.0 contains a broken state machine vulnerability in LicenseCheckoutController that allows users with… |
| 2026-12-06 01:18:19 | [CVE-2026-145630](https://nvd.nist.gov/vuln/detail/CVE-2026-145630) | High | 8.2 | Snipe-IT from 8.7.0 before 8.8.0 contains a custom CSS sanitizer bypass vulnerability that allows superusers to inject… |
| 2026-12-06 01:18:22 | [CVE-2026-145631](https://nvd.nist.gov/vuln/detail/CVE-2026-145631) | High | 7.4 | Snipe-IT before 8.8.0 contains an authentication bypass vulnerability in the snipe-it:ldap-sync command that matches lo… |
| 2026-12-06 01:18:22 | [CVE-2026-145632](https://nvd.nist.gov/vuln/detail/CVE-2026-145632) | Medium | 5.3 | Snipe-IT before 8.8.0 contains a missing authorization vulnerability that allows authenticated users with only create p… |
| 2026-12-06 01:18:22 | [CVE-2026-145633](https://nvd.nist.gov/vuln/detail/CVE-2026-145633) | Medium | 6.9 | Grokability Snipe-IT from 8.5.0 before 8.8.0 contains an improper restriction of excessive authentication attempts vuln… |
| 2026-12-06 01:18:23 | [CVE-2026-145634](https://nvd.nist.gov/vuln/detail/CVE-2026-145634) | Medium | 5.1 | Grokability Snipe-IT before 8.8.0 contains a CSV formula injection vulnerability in ReportsController::postAssetAccepta… |
| 2026-12-06 01:18:23 | [CVE-2026-145635](https://nvd.nist.gov/vuln/detail/CVE-2026-145635) | High | 8.3 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows authenticated users with assets.edit p… |
| 2026-12-06 01:18:23 | [CVE-2026-145636](https://nvd.nist.gov/vuln/detail/CVE-2026-145636) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability in the fmcs_location validator that allows scoped… |
| 2026-12-06 01:18:24 | [CVE-2026-145637](https://nvd.nist.gov/vuln/detail/CVE-2026-145637) | High | 8.3 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows non-superusers with companies.edit per… |
| 2026-12-06 01:18:24 | [CVE-2026-145638](https://nvd.nist.gov/vuln/detail/CVE-2026-145638) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability in AssetCheckoutController that allows authenti… |
| 2026-12-06 01:18:24 | [CVE-2026-145639](https://nvd.nist.gov/vuln/detail/CVE-2026-145639) | High | 7.1 | Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability that allows authenticated users without the lic… |
| 2026-12-06 01:18:25 | [CVE-2026-145640](https://nvd.nist.gov/vuln/detail/CVE-2026-145640) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows users with only the assets.create perm… |
| 2026-12-06 01:18:25 | [CVE-2026-145641](https://nvd.nist.gov/vuln/detail/CVE-2026-145641) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows users holding only licenses.checkout t… |
| 2026-12-06 01:18:25 | [CVE-2026-145642](https://nvd.nist.gov/vuln/detail/CVE-2026-145642) | Medium | 5.3 | Snipe-IT from 8.7.0 before 8.8.0 contains a missing authorization vulnerability in the users.transfer.store endpoint th… |
| 2026-12-06 01:18:25 | [CVE-2026-145643](https://nvd.nist.gov/vuln/detail/CVE-2026-145643) | High | 7.1 | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability in the CSV importer that allows authenticated user… |
| 2026-12-06 01:18:26 | [CVE-2026-145644](https://nvd.nist.gov/vuln/detail/CVE-2026-145644) | Medium | 5.3 | Snipe-IT before 8.8.0 contains an authorization flaw in UsersController sendPasswordReset() that performs only a class-… |
| 2026-12-06 01:18:26 | [CVE-2026-145645](https://nvd.nist.gov/vuln/detail/CVE-2026-145645) | Medium | 5.3 | Snipe-IT before 8.8.0 contains a missing authorization vulnerability in the GET /api/v1/users/{id}/licenses endpoint th… |
| 2026-12-06 01:18:26 | [CVE-2026-145646](https://nvd.nist.gov/vuln/detail/CVE-2026-145646) | Medium | 5.3 | Grokability Snipe-IT from 8.7.0 before 8.8.0 contains a race condition in the AdjustsQuantity trait that lets authentic… |
| 2026-12-06 01:18:26 | [CVE-2026-145647](https://nvd.nist.gov/vuln/detail/CVE-2026-145647) | Medium | 5.1 | Snipe-IT from 8.7.0 before 8.8.0 contains a DOM-based cross-site scripting vulnerability that allows unauthenticated at… |
| 2026-12-06 01:18:26 | [CVE-2026-145648](https://nvd.nist.gov/vuln/detail/CVE-2026-145648) | Medium | 5.3 | Snipe-IT from 8.6.2 before 8.8.0 contains an authorization bypass vulnerability that allows authenticated users to read… |
| 2026-12-06 01:18:27 | [CVE-2026-145650](https://nvd.nist.gov/vuln/detail/CVE-2026-145650) | Critical | 10.0 | pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write fil… |
| 2026-12-06 01:18:27 | [CVE-2026-145651](https://nvd.nist.gov/vuln/detail/CVE-2026-145651) | High | 7.6 | Obot before 0.28.2 contains a cross-site request forgery vulnerability that allows same-site attackers to perform actio… |
| 2026-12-06 01:18:27 | [CVE-2026-145652](https://nvd.nist.gov/vuln/detail/CVE-2026-145652) | High | 7.0 | Obot from 0.12.0 before 0.28.2 contains a URL template injection vulnerability that allows authenticated users to redir… |
| 2026-12-06 01:18:27 | [CVE-2026-145653](https://nvd.nist.gov/vuln/detail/CVE-2026-145653) | Critical | 9.3 | Obot 0.8.0 before 0.28.2 does not verify that the user completing an OAuth sign-in to a remote MCP server is the user w… |
| 2026-12-06 01:18:27 | [CVE-2026-145654](https://nvd.nist.gov/vuln/detail/CVE-2026-145654) | Critical | 9.3 | Obot from 0.21.1 before 0.28.2 contains an authorization bypass vulnerability that allows authenticated users to skip M… |
| 2026-12-06 01:18:28 | [CVE-2026-145655](https://nvd.nist.gov/vuln/detail/CVE-2026-145655) | Medium | 5.3 | Obot from 0.15.0 before 0.28.2 contains an open redirect vulnerability that allows unauthenticated attackers to redirec… |
| 2026-12-06 01:18:28 | [CVE-2026-145656](https://nvd.nist.gov/vuln/detail/CVE-2026-145656) | Medium | 5.3 | Trigger.dev before 4.8.7 contains a server-side request forgery vulnerability in webhook alerts that allows users to re… |
| 2026-12-06 01:18:28 | [CVE-2026-145657](https://nvd.nist.gov/vuln/detail/CVE-2026-145657) | High | 7.7 | Trigger.dev before 4.7.4 contains an improper token revocation vulnerability in CLI sign-in that allows revoked CLI per… |
| 2026-12-06 01:18:28 | [CVE-2026-145658](https://nvd.nist.gov/vuln/detail/CVE-2026-145658) | High | 7.1 | BaaRai ARTEX before 0.7.0 contains an authorization bypass vulnerability that allows task agents or operators to read o… |
| 2026-12-06 01:18:28 | [CVE-2026-145659](https://nvd.nist.gov/vuln/detail/CVE-2026-145659) | Critical | 9.3 | ARTEX from 0.6.0 before 0.7.0 contains an IP pinning bypass vulnerability that lets proxy-routed requests skip the targ… |
| 2026-12-06 01:18:29 | [CVE-2026-145660](https://nvd.nist.gov/vuln/detail/CVE-2026-145660) | Medium | 6.9 | BaaRai ARTEX before 0.7.0 contains a server-side request forgery vulnerability in the legacy MCP SSE client that accept… |
| 2026-12-06 01:18:29 | [CVE-2026-145661](https://nvd.nist.gov/vuln/detail/CVE-2026-145661) | High | 8.7 | ARTEX before 0.7.0 exposes the capture-proxy MITM CA private key because the workspace file API resolves paths under th… |
| 2026-12-06 01:18:29 | [CVE-2026-145662](https://nvd.nist.gov/vuln/detail/CVE-2026-145662) | Medium | 5.3 | BaaRai ARTEX before 0.7.0 contains a server-side request forgery vulnerability that allows authenticated users to make… |
| 2026-12-06 01:18:29 | [CVE-2026-145663](https://nvd.nist.gov/vuln/detail/CVE-2026-145663) | Medium | 6.3 | RabbitMQ Server 3.13.0 before 3.13.19, 4.0.0 before 4.0.24, 4.1.0 before 4.1.15, 4.2.0 before 4.2.10, and 4.3.0 before… |
| 2026-12-06 01:18:29 | [CVE-2026-145664](https://nvd.nist.gov/vuln/detail/CVE-2026-145664) | Medium | 5.3 | pyLoad before 0.5.0b3.dev103 contains a server-side request forgery vulnerability in the XDCC downloader that connects… |
| 2026-12-06 01:18:29 | [CVE-2026-145665](https://nvd.nist.gov/vuln/detail/CVE-2026-145665) | Medium | 6.0 | pyLoad before 0.5.0b3.dev102 contains an improper handling of highly compressed data vulnerability that allows remote a… |
| 2026-12-06 01:18:30 | [CVE-2026-145666](https://nvd.nist.gov/vuln/detail/CVE-2026-145666) | Medium | 5.3 | pyLoad before 0.5.0b3.dev102 contains a server-side request forgery vulnerability in SafeAiaChaser because is_global_ho… |
| 2026-12-06 01:18:30 | [CVE-2026-145667](https://nvd.nist.gov/vuln/detail/CVE-2026-145667) | High | 7.7 | pyLoad (pyload-ng) before 0.5.0b3.dev102 preserves setuid/setgid mode bits on extracted regular files because UnTar._sa… |
| 2026-12-06 01:18:30 | [CVE-2026-145668](https://nvd.nist.gov/vuln/detail/CVE-2026-145668) | High | 8.6 | pyLoad from 0.5.0b3.dev1 before 0.5.0b3.dev102 contains an improper authorization vulnerability that allows any authent… |
| 2026-12-06 01:18:30 | [CVE-2026-145671](https://nvd.nist.gov/vuln/detail/CVE-2026-145671) | High | 8.3 | BerriAI LiteLLM before 1.106.9, and later branches before 1.108.6, 1.109.1, and 1.110.0-rc.2, has an incomplete proxy r… |
| 2026-12-06 01:18:30 | [CVE-2026-145672](https://nvd.nist.gov/vuln/detail/CVE-2026-145672) | Critical | 10.0 | BerriAI LiteLLM before 1.103.10, 1.104.x before 1.104.8, 1.105.x before 1.105.6, and 1.106.x before 1.106.5 contains an… |
| 2026-12-06 01:18:31 | [CVE-2026-145673](https://nvd.nist.gov/vuln/detail/CVE-2026-145673) | High | 8.6 | BerriAI LiteLLM before 1.88.6, 1.89.x before 1.89.7, 1.90.x before 1.90.7, 1.91.x before 1.91.5, 1.92.x before 1.92.2,… |
| 2026-12-06 01:18:31 | [CVE-2026-145674](https://nvd.nist.gov/vuln/detail/CVE-2026-145674) | High | 7.6 | BerriAI LiteLLM from 1.65.5 before 1.85.0 contains a reflected cross-site scripting vulnerability in the unauthenticate… |
| 2026-12-06 01:18:31 | [CVE-2026-145675](https://nvd.nist.gov/vuln/detail/CVE-2026-145675) | Medium | 5.3 | BerriAI LiteLLM before 1.106.12, 1.108.x before 1.108.13, 1.109.x before 1.109.3, and 1.110.x before 1.110.2 contains a… |
| 2026-12-06 01:18:31 | [CVE-2026-145676](https://nvd.nist.gov/vuln/detail/CVE-2026-145676) | High | 8.6 | LiteLLM before 1.83.0 contains an authentication bypass vulnerability that allows authenticated users to log in as othe… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
