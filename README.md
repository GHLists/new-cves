# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 03:18 UTC

New CVEs published between 2026-12-28 02:18 UTC and 2026-12-28 03:18 UTC.

[Full CSV](data/new-cves-2026-12-28T03-18-47-271345Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 02:19:16 | [CVE-2026-105053](https://nvd.nist.gov/vuln/detail/CVE-2026-105053) | Medium | 4.0 | browser-use (aka Browser Use) 0.6.0 through 0.13.14 before 1.0.0 contains a partial string comparison vulnerability in… |
| 2026-12-28 02:19:17 | [CVE-2026-138593](https://nvd.nist.gov/vuln/detail/CVE-2026-138593) | High | 7.5 | H323 in Pexip Infinity before 42.1 is affected by improper input validation in the signaling implementation that allows… |
| 2026-12-28 02:19:17 | [CVE-2026-138594](https://nvd.nist.gov/vuln/detail/CVE-2026-138594) | High | 7.5 | Pexip Infinity 41.x through 42.x before 42.1 are affected by improper input validation in the media implementation that… |
| 2026-12-28 02:19:17 | [CVE-2026-138595](https://nvd.nist.gov/vuln/detail/CVE-2026-138595) | High | 8.2 | Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation in the media implementation that allows… |
| 2026-12-28 02:19:17 | [CVE-2026-138596](https://nvd.nist.gov/vuln/detail/CVE-2026-138596) | High | 7.5 | Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation in the media implementation that allows… |
| 2026-12-28 02:19:17 | [CVE-2026-138597](https://nvd.nist.gov/vuln/detail/CVE-2026-138597) | High | 8.1 | Pexip Infinity before 41.2, plus 42.0, is affected by improper access control that allows an administrative user with i… |
| 2026-12-28 02:19:18 | [CVE-2026-138598](https://nvd.nist.gov/vuln/detail/CVE-2026-138598) | High | 7.5 | Pexip Infinity 36.x through 41.x before 41.2, plus 42.0, is affected by improper access control that allows a remote at… |
| 2026-12-28 02:19:18 | [CVE-2026-138599](https://nvd.nist.gov/vuln/detail/CVE-2026-138599) | Critical | 9.8 | Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation that allows a remote attacker to execut… |
| 2026-12-28 02:19:18 | [CVE-2026-145753](https://nvd.nist.gov/vuln/detail/CVE-2026-145753) | High | 8.3 | Pexip Infinity before 42.1 is affected by improper neutralization of input when rendering chat messages in the legacy w… |
| 2026-12-28 02:19:18 | [CVE-2026-160470](https://nvd.nist.gov/vuln/detail/CVE-2026-160470) | Low | 2.1 | A vulnerability was found in doramart DoraCMS up to 1.1.1. Affected by this vulnerability is the function fileReName of… |
| 2026-12-28 02:19:18 | [CVE-2026-160471](https://nvd.nist.gov/vuln/detail/CVE-2026-160471) | Low | 2.1 | A vulnerability was determined in doramart DoraCMS up to 1.1.1. Affected by this issue is the function updateFileInfo o… |
| 2026-12-28 02:19:19 | [CVE-2026-160472](https://nvd.nist.gov/vuln/detail/CVE-2026-160472) | Low | 2.1 | A vulnerability was identified in doramart DoraCMS 1.1.1. This affects the function updateCMSTemplate of the file route… |
| 2026-12-28 02:19:19 | [CVE-2026-160473](https://nvd.nist.gov/vuln/detail/CVE-2026-160473) | Medium | 5.5 | A security flaw has been discovered in doramart DoraCMS up to 1.1.1. This vulnerability affects unknown code of the fil… |
| 2026-12-28 02:19:19 | [CVE-2026-160650](https://nvd.nist.gov/vuln/detail/CVE-2026-160650) | High | 7.1 | jupyter-mcp-server 0.22.1 before 2.2.6 contains a missing authorization vulnerability in the connect_to_jupyter MCP too… |
| 2026-12-28 02:19:19 | [CVE-2026-160651](https://nvd.nist.gov/vuln/detail/CVE-2026-160651) | Critical | 10.0 | sshpiper before 1.6.4 contains an authentication bypass vulnerability in the kubernetes and yaml plugins, whose TestPas… |
| 2026-12-28 02:19:20 | [CVE-2026-160652](https://nvd.nist.gov/vuln/detail/CVE-2026-160652) | Medium | 5.3 | drawio-mcp-server before 2.6.0 contains a cross-site WebSocket hijacking vulnerability because startWebSocketServer() o… |
| 2026-12-28 02:19:20 | [CVE-2026-160653](https://nvd.nist.gov/vuln/detail/CVE-2026-160653) | High | 8.7 | go-libp2p 0.42.0 before 0.54.0 contains a resource limit bypass in the WebTransport listener httpHandler that releases… |
| 2026-12-28 02:19:20 | [CVE-2026-160654](https://nvd.nist.gov/vuln/detail/CVE-2026-160654) | High | 8.5 | Semantic Notes Vault MCP (obsidian-mcp-plugin) before 0.13.4 contains a code injection vulnerability in ExpressionEvalu… |
| 2026-12-28 02:19:20 | [CVE-2026-160655](https://nvd.nist.gov/vuln/detail/CVE-2026-160655) | Medium | 5.3 | justhtml 0.20.0 before 3.24.0 contains a cross-site scripting vulnerability in to_markdown() that writes code text outs… |
| 2026-12-28 02:19:20 | [CVE-2026-160656](https://nvd.nist.gov/vuln/detail/CVE-2026-160656) | High | 8.6 | Dromara Warm-Flow 1.8.6 before 2.1.2 contains an expression language injection vulnerability in SpelHelper.parseExpress… |
| 2026-12-28 02:19:20 | [CVE-2026-160657](https://nvd.nist.gov/vuln/detail/CVE-2026-160657) | Critical | 9.3 | Papercut SMTP 8.0.0 before 8.1.1 contains a missing authentication vulnerability in the PUT /api/rules handler that all… |
| 2026-12-28 02:19:21 | [CVE-2026-160658](https://nvd.nist.gov/vuln/detail/CVE-2026-160658) | High | 8.6 | PegaProx before 1.6.0 contains an authorization bypass vulnerability in update_vm_config_api() and the cdrom route that… |
| 2026-12-28 02:19:21 | [CVE-2026-160659](https://nvd.nist.gov/vuln/detail/CVE-2026-160659) | High | 8.7 | RustFS 1.0.5 before 1.1.0-preview.1 contains a stored cross-site scripting vulnerability in the Console PDF preview cau… |
| 2026-12-28 02:19:21 | [CVE-2026-160660](https://nvd.nist.gov/vuln/detail/CVE-2026-160660) | High | 8.7 | Etherpad before 3.3.22 on Windows contains a path traversal vulnerability in sanitizeRoot() that allows unauthenticated… |
| 2026-12-28 02:19:21 | [CVE-2026-160661](https://nvd.nist.gov/vuln/detail/CVE-2026-160661) | High | 8.5 | TREK 5.0.0 before 5.2.0 contains an authentication bypass vulnerability because the email_self_asserted backfill migrat… |
| 2026-12-28 02:19:22 | [CVE-2026-160662](https://nvd.nist.gov/vuln/detail/CVE-2026-160662) | High | 8.6 | Atlantis 0.30.0 before 0.50.0 contains an OS command injection vulnerability in buildCommandString() that allows attack… |
| 2026-12-28 02:19:22 | [CVE-2026-160663](https://nvd.nist.gov/vuln/detail/CVE-2026-160663) | High | 8.6 | Magic before 24.5.19 contains a path traversal vulnerability in the HTTP client slots that allows authenticated users t… |
| 2026-12-28 02:19:22 | [CVE-2026-160664](https://nvd.nist.gov/vuln/detail/CVE-2026-160664) | Medium | 6.9 | Magic before 24.5.19 contains a missing authorization vulnerability in the magic.ai.chat slot that allows unauthenticat… |
| 2026-12-28 02:19:22 | [CVE-2026-160665](https://nvd.nist.gov/vuln/detail/CVE-2026-160665) | High | 8.7 | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in Node.Clone() that allows unauthenticated attac… |
| 2026-12-28 02:19:22 | [CVE-2026-160666](https://nvd.nist.gov/vuln/detail/CVE-2026-160666) | High | 8.7 | Magic before 24.5.19 contains an insufficient session expiration vulnerability in the refresh-ticket endpoint that allo… |
| 2026-12-28 02:19:23 | [CVE-2026-160668](https://nvd.nist.gov/vuln/detail/CVE-2026-160668) | High | 8.7 | Magic before 24.5.19 contains a memory allocation with excessive size value vulnerability in the [format] slot that all… |
| 2026-12-28 02:19:23 | [CVE-2026-160669](https://nvd.nist.gov/vuln/detail/CVE-2026-160669) | High | 8.7 | Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the [html2lambda] and [html2markdo… |
| 2026-12-28 02:19:23 | [CVE-2026-160670](https://nvd.nist.gov/vuln/detail/CVE-2026-160670) | Medium | 5.3 | Magic before 24.5.19 allows sandboxed Hyperlambda to set a cookie named ticket through the response.cookies.set slot, w… |
| 2026-12-28 02:19:23 | [CVE-2026-160671](https://nvd.nist.gov/vuln/detail/CVE-2026-160671) | Medium | 6.9 | Magic before 24.5.19 contains an observable timing discrepancy vulnerability that allows unauthenticated attackers to e… |
| 2026-12-28 02:19:23 | [CVE-2026-160672](https://nvd.nist.gov/vuln/detail/CVE-2026-160672) | High | 8.7 | Magic before 24.5.19 contains a credential disclosure vulnerability that allows sandboxed Hyperlambda to set arbitrary… |
| 2026-12-28 02:19:23 | [CVE-2026-160667](https://nvd.nist.gov/vuln/detail/CVE-2026-160667) | High | 8.3 | Magic before 24.5.19 contains an insufficiently protected credentials vulnerability in the mail plugin helpers that all… |
| 2026-12-28 02:19:24 | [CVE-2026-160673](https://nvd.nist.gov/vuln/detail/CVE-2026-160673) | High | 8.4 | Magic through 24.5.19 contains a cross-site scripting vulnerability in the dashboard because oidcAuthorizeUrl() in oidc… |
| 2026-12-28 02:19:24 | [CVE-2026-160674](https://nvd.nist.gov/vuln/detail/CVE-2026-160674) | High | 8.4 | The Magic Cloud OAuth module before 1.0.1 contains a cross-site scripting and open redirect vulnerability in authorize.… |
| 2026-12-28 02:19:24 | [CVE-2026-160675](https://nvd.nist.gov/vuln/detail/CVE-2026-160675) | Critical | 9.3 | Magic before 24.5.19 contains an unverified password change vulnerability in the magic.auth.change-password slot that a… |
| 2026-12-28 02:19:24 | [CVE-2026-160676](https://nvd.nist.gov/vuln/detail/CVE-2026-160676) | High | 8.6 | The Magic Cloud MCP module before 1.0.1 contains a missing authorization vulnerability in tools.hl that allows authenti… |
| 2026-12-28 02:19:24 | [CVE-2026-160677](https://nvd.nist.gov/vuln/detail/CVE-2026-160677) | High | 8.7 | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in the [apply] slot, where Transform() in Apply.c… |
| 2026-12-28 02:19:25 | [CVE-2026-160678](https://nvd.nist.gov/vuln/detail/CVE-2026-160678) | High | 8.7 | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in the [or] and [and] slots that allows unauthent… |
| 2026-12-28 02:19:25 | [CVE-2026-160679](https://nvd.nist.gov/vuln/detail/CVE-2026-160679) | High | 8.7 | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in lambda expression evaluation that allows unaut… |
| 2026-12-28 02:19:25 | [CVE-2026-160680](https://nvd.nist.gov/vuln/detail/CVE-2026-160680) | High | 8.7 | Magic before 24.5.19 contains an infinite loop vulnerability in the [validators.default] slot that allows unauthenticat… |
| 2026-12-28 02:19:25 | [CVE-2026-160681](https://nvd.nist.gov/vuln/detail/CVE-2026-160681) | High | 8.7 | Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the ** and ! expression iterators,… |
| 2026-12-28 02:19:25 | [CVE-2026-160682](https://nvd.nist.gov/vuln/detail/CVE-2026-160682) | High | 8.7 | Magic before 24.5.19 contains an allocation of resources without limits vulnerability in the JSON request handler in Re… |
| 2026-12-28 02:19:26 | [CVE-2026-160683](https://nvd.nist.gov/vuln/detail/CVE-2026-160683) | Medium | 6.9 | Magic before 24.5.19 contains an information disclosure vulnerability in the [whitelist] slot that allows unauthenticat… |
| 2026-12-28 02:19:26 | [CVE-2026-160684](https://nvd.nist.gov/vuln/detail/CVE-2026-160684) | High | 8.7 | Magic before 24.5.19 contains an infinite loop vulnerability in the [yield] slot that allows unauthenticated attackers… |
| 2026-12-28 03:18:02 | [CVE-2026-118872](https://nvd.nist.gov/vuln/detail/CVE-2026-118872) | Low | 2.0 | An improper access control vulnerability exists in the Third-Party Proxy Service Module of the ZTE Z80 Ultra App Center… |
| 2026-12-28 03:18:02 | [CVE-2026-138588](https://nvd.nist.gov/vuln/detail/CVE-2026-138588) | High | 7.8 | Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation (for an internal service) that allows a… |
| 2026-12-28 03:18:02 | [CVE-2026-138589](https://nvd.nist.gov/vuln/detail/CVE-2026-138589) | High | 7.5 | Pexip Infinity before 42.1 is affected by improper input validation in the signaling implementation that allows a remot… |
| 2026-12-28 03:18:02 | [CVE-2026-138592](https://nvd.nist.gov/vuln/detail/CVE-2026-138592) | High | 7.5 | SIP in Pexip Infinity before 42.1 is affected by improper input validation in the signaling implementation that allows… |
| 2026-12-28 03:18:03 | [CVE-2026-160487](https://nvd.nist.gov/vuln/detail/CVE-2026-160487) | Critical | 9.3 | A security vulnerability has been detected in TRENDnet TEW-632BRP 1.10B32. Impacted is the function httpd_main of the f… |
| 2026-12-28 03:18:03 | [CVE-2026-160488](https://nvd.nist.gov/vuln/detail/CVE-2026-160488) | Medium | 5.3 | A vulnerability was detected in EasySoft ZenTao PMS up to 22.7. The affected element is the function checkPriv of the f… |
| 2026-12-28 03:18:03 | [CVE-2026-160489](https://nvd.nist.gov/vuln/detail/CVE-2026-160489) | Medium | 5.3 | A flaw has been found in EasySoft ZenTao PMS up to 22.7. The impacted element is the function unbindWhitelist of the fi… |
| 2026-12-28 03:18:04 | [CVE-2026-160490](https://nvd.nist.gov/vuln/detail/CVE-2026-160490) | Medium | 5.3 | A vulnerability has been found in EasySoft ZenTao PMS up to 22.7. This affects the function downloadArtifact of the fil… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
