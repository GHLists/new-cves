# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 23:20 UTC

New CVEs published between 2026-12-15 22:19 UTC and 2026-12-15 23:20 UTC.

[Full CSV](data/new-cves-2026-12-15T23-20-27-017435Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 22:19:42 | [CVE-2026-138264](https://nvd.nist.gov/vuln/detail/CVE-2026-138264) | High | 8.6 | Plesk for Windows from 18.0.32 to 18.0.82.6, 18.0.83 allows to read and write other customers’ specific files. |
| 2026-12-15 22:19:42 | [CVE-2026-138268](https://nvd.nist.gov/vuln/detail/CVE-2026-138268) | High | 8.7 | Externally controlled resource reference in WebPros Plesk before 18.0.82.7 and 18.0.83 before 18.0.83.1 allows remote a… |
| 2026-12-15 22:19:42 | [CVE-2026-140285](https://nvd.nist.gov/vuln/detail/CVE-2026-140285) | High | 7.1 | With WISE enabled, ARKIME_ALLOW_WISE_GUI_CONFIG=true set, and the example PIN left unchanged, an attacker who can reach… |
| 2026-12-15 22:19:42 | [CVE-2026-140286](https://nvd.nist.gov/vuln/detail/CVE-2026-140286) | Medium | 6.9 | An attacker who can reach an exposed Beats listener on port 5044, such as one deployed behind one of the public Kuberne… |
| 2026-12-15 22:19:43 | [CVE-2026-140287](https://nvd.nist.gov/vuln/detail/CVE-2026-140287) | Low | 2.1 | An authenticated SFTP user with access to Malcolm's upload service creates a symbolic link inside the upload directory… |
| 2026-12-15 22:19:43 | [CVE-2026-140288](https://nvd.nist.gov/vuln/detail/CVE-2026-140288) | High | 7.4 | An attacker positioned to intercept or redirect traffic between Malcolm's Nginx and a remote Keycloak server (man-in-th… |
| 2026-12-15 22:19:43 | [CVE-2026-140296](https://nvd.nist.gov/vuln/detail/CVE-2026-140296) | Low | 2.3 | An attacker who can reach the readiness endpoint sends concurrent requests to /mapi/ready while a monitored dependency… |
| 2026-12-15 22:19:43 | [CVE-2026-140305](https://nvd.nist.gov/vuln/detail/CVE-2026-140305) | Medium | 4.8 | A local unprivileged user on an affected host reads the htpasswd file directly (cat /home/<user>/Malcolm/nginx/htpasswd… |
| 2026-12-15 22:19:43 | [CVE-2026-140308](https://nvd.nist.gov/vuln/detail/CVE-2026-140308) | Medium | 6.9 | During a build, a local user, process, or CI job with visibility into the build workspace or process table can read GIT… |
| 2026-12-15 22:19:44 | [CVE-2026-140309](https://nvd.nist.gov/vuln/detail/CVE-2026-140309) | Medium | 6.9 | A local attacker pre-creates a symbolic link at a predictable path (e.g. /tmp/malcolm.answer) pointing at a target file… |
| 2026-12-15 22:19:44 | [CVE-2026-140310](https://nvd.nist.gov/vuln/detail/CVE-2026-140310) | Medium | 6.8 | An attacker supplies, or convinces an administrator to import, a Malcolm configuration file (via `--import-malcolm-conf… |
| 2026-12-15 22:19:44 | [CVE-2026-140311](https://nvd.nist.gov/vuln/detail/CVE-2026-140311) | Critical | 9.2 | An authenticated user with upload access submits an HTML file containing an inline script through FilePond’s process st… |
| 2026-12-15 22:19:44 | [CVE-2026-142546](https://nvd.nist.gov/vuln/detail/CVE-2026-142546) | Medium | 5.9 | In jackson-databind, when a polymorphic value uses a type id property (JsonTypeInfo.As.PROPERTY) and that property is n… |
| 2026-12-15 22:19:44 | [CVE-2026-142547](https://nvd.nist.gov/vuln/detail/CVE-2026-142547) | Medium | 5.3 | In jackson-core 2.6.0 through 2.21.9, 2.22.0 through 2.23.0, 3.0.0 through 3.1.9, and 3.2.0 through 3.3.0, ByteQuadsCan… |
| 2026-12-15 22:19:45 | [CVE-2026-142548](https://nvd.nist.gov/vuln/detail/CVE-2026-142548) | Medium | 5.6 | In jackson-databind 2.11.0 through 2.18.12, 2.19.0 through 2.21.8, and 2.22.0 through 2.23.0, MapperFeature.BLOCK_UNSAF… |
| 2026-12-15 22:19:45 | [CVE-2026-142554](https://nvd.nist.gov/vuln/detail/CVE-2026-142554) | High | 7.7 | A flaw was found in pulpcore. Azure Domain storage settings for sas_token, connection_string, and token_credential are… |
| 2026-12-15 22:19:51 | [CVE-2026-148763](https://nvd.nist.gov/vuln/detail/CVE-2026-148763) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Hidekazu Ishikawa VK All… |
| 2026-12-15 22:19:52 | [CVE-2026-149851](https://nvd.nist.gov/vuln/detail/CVE-2026-149851) |  |  | Cookie versions before 0.5.0 for Perl strip the __Host- and __Secure- prefixes from cookie names, removing the protecti… |
| 2026-12-15 22:19:52 | [CVE-2026-149853](https://nvd.nist.gov/vuln/detail/CVE-2026-149853) |  |  | Cookie versions before 0.5.0 for Perl encrypt cookie values without authentication, allowing a client to alter the decr… |
| 2026-12-15 22:19:52 | [CVE-2026-149852](https://nvd.nist.gov/vuln/detail/CVE-2026-149852) |  |  | Cookie versions before 0.5.0 for Perl encrypt cookie values with a key and IV reduced to 16 possible values each. Cooki… |
| 2026-12-15 22:19:52 | [CVE-2026-149854](https://nvd.nist.gov/vuln/detail/CVE-2026-149854) |  |  | Cookie versions before 0.5.0 for Perl send a cookie value unencrypted when both sign and encrypt are enabled. Cookie re… |
| 2026-12-15 22:19:53 | [CVE-2026-149855](https://nvd.nist.gov/vuln/detail/CVE-2026-149855) |  |  | Cookie::Jar versions before 0.5.0 for Perl write cookies to disk unencrypted when autosaving a jar created with encrypt… |
| 2026-12-15 22:19:53 | [CVE-2026-149856](https://nvd.nist.gov/vuln/detail/CVE-2026-149856) |  |  | Cookie::Jar versions before 0.5.0 for Perl send cookies set without a Domain attribute to every host under the same reg… |
| 2026-12-15 22:19:53 | [CVE-2026-149857](https://nvd.nist.gov/vuln/detail/CVE-2026-149857) |  |  | Cookie::Jar versions before 0.5.0 for Perl allow SQL and command injection via cookie values when save_as_mozilla uses… |
| 2026-12-15 22:19:53 | [CVE-2026-149858](https://nvd.nist.gov/vuln/detail/CVE-2026-149858) |  |  | Cookie::Jar versions before 0.5.0 for Perl allow a site to plant cookies for other domains via line breaks in cookie va… |
| 2026-12-15 22:19:53 | [CVE-2026-149859](https://nvd.nist.gov/vuln/detail/CVE-2026-149859) |  |  | Cookie::Jar versions before 0.5.0 for Perl import a cookie under another domain when load_as_mozilla uses the sqlite3 b… |
| 2026-12-15 22:19:53 | [CVE-2026-149860](https://nvd.nist.gov/vuln/detail/CVE-2026-149860) |  |  | Cookie::Domain versions before 0.5.0 for Perl load the public suffix list from a cache file in the shared temporary dir… |
| 2026-12-15 22:19:53 | [CVE-2026-149861](https://nvd.nist.gov/vuln/detail/CVE-2026-149861) |  |  | Cookie versions before 0.5.0 for Perl allow cookie attribute injection via path and domain, and HTTP header injection v… |
| 2026-12-15 22:19:53 | [CVE-2026-149862](https://nvd.nist.gov/vuln/detail/CVE-2026-149862) |  |  | Cookie::Jar versions before 0.5.0 for Perl discard every cookie in a request when the Cookie header contains a cookie n… |
| 2026-12-15 22:19:53 | [CVE-2026-149863](https://nvd.nist.gov/vuln/detail/CVE-2026-149863) |  |  | Cookie::Jar versions before 0.5.0 for Perl leave a readable copy of the browser cookie database in the temporary direct… |
| 2026-12-15 22:19:54 | [CVE-2026-149864](https://nvd.nist.gov/vuln/detail/CVE-2026-149864) |  |  | Cookie::Jar versions before 0.5.0 for Perl allow any server to set cookies for another host via a Host header in its re… |
| 2026-12-15 22:19:54 | [CVE-2026-149865](https://nvd.nist.gov/vuln/detail/CVE-2026-149865) |  |  | Cookie::Jar versions before 0.5.0 for Perl accept a Domain attribute for another registrable domain because its dots ar… |
| 2026-12-15 22:19:57 | [CVE-2026-150521](https://nvd.nist.gov/vuln/detail/CVE-2026-150521) | Medium | 5.6 | In jackson-databind, polymorphic deduction (@JsonTypeInfo(use = JsonTypeInfo.Id.DEDUCTION)) accepts a type id from the… |
| 2026-12-15 22:19:57 | [CVE-2026-150837](https://nvd.nist.gov/vuln/detail/CVE-2026-150837) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in WPDeveloper Templately t… |
| 2026-12-15 22:20:03 | [CVE-2026-151629](https://nvd.nist.gov/vuln/detail/CVE-2026-151629) | High | 8.5 | Uncontrolled search path element in the update command in AWS CLI v2 versions 2.36.0 through 2.39.0 on Windows might al… |
| 2026-12-15 22:20:03 | [CVE-2026-151630](https://nvd.nist.gov/vuln/detail/CVE-2026-151630) | High | 8.7 | Improper preservation of permissions in the Gen1 to Gen2 migration storage generator in AWS Amplify CLI before 14.6.0 m… |
| 2026-12-15 22:20:04 | [CVE-2026-152752](https://nvd.nist.gov/vuln/detail/CVE-2026-152752) | Low | 1.1 | A weakness has been identified in AstrBotDevs AstrBot up to 4.30.4. Affected by this issue is the function _resolve_usi… |
| 2026-12-15 22:20:06 | [CVE-2026-152917](https://nvd.nist.gov/vuln/detail/CVE-2026-152917) | High | 7.1 | Orthanc Authorization Plugin before 0.12.2 contains an incorrect authorization vulnerability that allows label-restrict… |
| 2026-12-15 22:20:06 | [CVE-2026-152918](https://nvd.nist.gov/vuln/detail/CVE-2026-152918) | Medium | 6.8 | GPAC MP4Box through 26.07.0 contains a type confusion vulnerability in Bitmap_BuildGraph() because xmt_parse_element()… |
| 2026-12-15 22:20:06 | [CVE-2026-152919](https://nvd.nist.gov/vuln/detail/CVE-2026-152919) | Medium | 6.8 | GPAC MP4Box through 26.07.0 contains a NULL pointer dereference vulnerability in gf_node_replace_child() that allows at… |
| 2026-12-15 22:20:06 | [CVE-2026-152920](https://nvd.nist.gov/vuln/detail/CVE-2026-152920) | Medium | 5.3 | Stump before 0.1.15 contains a missing authorization vulnerability in its GraphQL API that allows authenticated users t… |
| 2026-12-15 22:20:06 | [CVE-2026-152921](https://nvd.nist.gov/vuln/detail/CVE-2026-152921) | Medium | 5.3 | GetSimpleCMS-CE 3.3.19.1 before 3.3.23 contains a reflected cross-site scripting vulnerability in Massive Admin's fileb… |
| 2026-12-15 22:20:06 | [CVE-2026-152922](https://nvd.nist.gov/vuln/detail/CVE-2026-152922) | Medium | 5.3 | Kavita through 0.9.1.4 contains a missing authorization vulnerability that allows authenticated users to read person re… |
| 2026-12-15 22:20:07 | [CVE-2026-152923](https://nvd.nist.gov/vuln/detail/CVE-2026-152923) | Medium | 4.8 | SQLite through 3.55.0 contains a use-after-free vulnerability in the FTS5 extension that allows attackers able to execu… |
| 2026-12-15 22:20:07 | [CVE-2026-152929](https://nvd.nist.gov/vuln/detail/CVE-2026-152929) | Low | 2.3 | mcp-atlassian before 0.24.9 contains an authorization bypass vulnerability that allows callers to send project updates… |
| 2026-12-15 22:20:07 | [CVE-2026-152930](https://nvd.nist.gov/vuln/detail/CVE-2026-152930) | Medium | 5.3 | mcp-atlassian from 0.24.8 before 0.24.9 contains an algorithmic complexity denial of service vulnerability that allows… |
| 2026-12-15 22:20:07 | [CVE-2026-152931](https://nvd.nist.gov/vuln/detail/CVE-2026-152931) | Low | 2.3 | mcp-atlassian before 0.24.8 contains an improper certificate validation vulnerability that applies one service's JIRA_S… |
| 2026-12-15 22:20:07 | [CVE-2026-152932](https://nvd.nist.gov/vuln/detail/CVE-2026-152932) | Low | 2.3 | mcp-atlassian before 0.24.8 does not bind sse and streamable-http transport session IDs to the credential that opened t… |
| 2026-12-15 22:20:08 | [CVE-2026-152933](https://nvd.nist.gov/vuln/detail/CVE-2026-152933) | Medium | 5.3 | mcp-atlassian before 0.24.8 contains an access control bypass vulnerability that allows callers to reach Jira issues ou… |
| 2026-12-15 22:20:08 | [CVE-2026-152934](https://nvd.nist.gov/vuln/detail/CVE-2026-152934) | Medium | 5.3 | mcp-atlassian from 0.24.7 before 0.24.8 contains a denial of service vulnerability that allows users to exhaust server… |
| 2026-12-15 22:20:08 | [CVE-2026-152935](https://nvd.nist.gov/vuln/detail/CVE-2026-152935) | Medium | 5.3 | mcp-atlassian before 0.24.8 contains a denial of service vulnerability that allows users with write tool access to exha… |
| 2026-12-15 22:20:08 | [CVE-2026-152936](https://nvd.nist.gov/vuln/detail/CVE-2026-152936) | Medium | 6.9 | mcp-atlassian before 0.24.8 allows exhaustion of shared worker threads on the sse and streamable-http transports becaus… |
| 2026-12-15 22:20:08 | [CVE-2026-152937](https://nvd.nist.gov/vuln/detail/CVE-2026-152937) | High | 7.1 | mcp-atlassian before 0.24.7 contains a regular expression denial of service vulnerability that allows users to exhaust… |
| 2026-12-15 22:20:08 | [CVE-2026-152938](https://nvd.nist.gov/vuln/detail/CVE-2026-152938) | Low | 2.3 | mcp-atlassian from 0.24.5 before 0.24.8 contains a path traversal vulnerability that allows attackers to bypass the dot… |
| 2026-12-15 22:20:09 | [CVE-2026-152943](https://nvd.nist.gov/vuln/detail/CVE-2026-152943) | Low | 2.3 | mcp-atlassian 0.24.5 contains a race condition vulnerability where Confluence write tools share one Markdown converter… |
| 2026-12-15 22:20:09 | [CVE-2026-152944](https://nvd.nist.gov/vuln/detail/CVE-2026-152944) | High | 8.7 | mcp-atlassian before 0.24.5 contains a denial of service vulnerability that allows users with write access to stall the… |
| 2026-12-15 22:20:09 | [CVE-2026-152945](https://nvd.nist.gov/vuln/detail/CVE-2026-152945) | High | 8.7 | mcp-atlassian before 0.24.5 contains a denial of service vulnerability that allows remote callers to stall HTTP transpo… |
| 2026-12-15 22:20:09 | [CVE-2026-152946](https://nvd.nist.gov/vuln/detail/CVE-2026-152946) | High | 8.7 | mcp-atlassian before 0.24.5 contains a DNS rebinding vulnerability that allows malicious web pages to use the operator'… |
| 2026-12-15 22:20:09 | [CVE-2026-152947](https://nvd.nist.gov/vuln/detail/CVE-2026-152947) | Medium | 6.9 | mcp-atlassian before 0.24.5 does not bind Jira attachment downloads or operator TLS settings to the configured Atlassia… |
| 2026-12-15 22:20:09 | [CVE-2026-152948](https://nvd.nist.gov/vuln/detail/CVE-2026-152948) | High | 7.1 | mcp-atlassian before 0.24.5 does not consistently enforce the JIRA_PROJECTS_FILTER, CONFLUENCE_SPACES_FILTER and JIRA_I… |
| 2026-12-15 22:20:10 | [CVE-2026-152949](https://nvd.nist.gov/vuln/detail/CVE-2026-152949) | High | 8.7 | mcp-atlassian before 0.24.5 contains a path traversal vulnerability because several tools insert caller-supplied IDs in… |
| 2026-12-15 22:20:10 | [CVE-2026-152950](https://nvd.nist.gov/vuln/detail/CVE-2026-152950) | Low | 2.3 | mcp-atlassian before 0.24.2 contains a missing authorization vulnerability that allows users to bypass JIRA_PROJECTS_FI… |
| 2026-12-15 22:20:10 | [CVE-2026-152951](https://nvd.nist.gov/vuln/detail/CVE-2026-152951) | Medium | 6.3 | mcp-atlassian from 0.23.1 before 0.24.1 contains an authentication bypass in UserTokenMiddleware, which only gates exac… |
| 2026-12-15 22:20:10 | [CVE-2026-152952](https://nvd.nist.gov/vuln/detail/CVE-2026-152952) | Critical | 9.3 | mcp-atlassian before 0.24.1 contains a path injection and SSRF vulnerability that allows tool callers to make authentic… |
| 2026-12-15 22:20:11 | [CVE-2026-152960](https://nvd.nist.gov/vuln/detail/CVE-2026-152960) | Medium | 5.3 | mcp-atlassian before 0.24.1 contains a reflected cross-site scripting vulnerability in scripts/oauth_authorize.py that… |
| 2026-12-15 22:20:11 | [CVE-2026-152961](https://nvd.nist.gov/vuln/detail/CVE-2026-152961) | Low | 2.0 | mcp-atlassian before 0.24.1 contains an information exposure vulnerability in get_masked_session_headers that logs lowe… |
| 2026-12-15 22:20:12 | [CVE-2026-152962](https://nvd.nist.gov/vuln/detail/CVE-2026-152962) | High | 8.7 | mcp-atlassian before 0.24.1 contains a credential disclosure vulnerability in its Jira and Confluence attachment downlo… |
| 2026-12-15 22:20:14 | [CVE-2026-152963](https://nvd.nist.gov/vuln/detail/CVE-2026-152963) | High | 7.1 | mcp-atlassian from 0.22.1 before 0.24.1 contains a server-side request forgery vulnerability in SsrfPinningAdapter that… |
| 2026-12-15 22:20:14 | [CVE-2026-152964](https://nvd.nist.gov/vuln/detail/CVE-2026-152964) | Medium | 6.0 | mcp-atlassian from 0.13.1 before 0.24.1 contains a server-side request forgery vulnerability in FormsApiMixin._make_for… |
| 2026-12-15 22:20:14 | [CVE-2026-152965](https://nvd.nist.gov/vuln/detail/CVE-2026-152965) | High | 8.2 | mcp-atlassian before 0.24.1 contains a server-side request forgery vulnerability in external-auth mode: it skips non-gl… |
| 2026-12-15 22:20:15 | [CVE-2026-152966](https://nvd.nist.gov/vuln/detail/CVE-2026-152966) | Medium | 6.9 | mcp-atlassian from 0.22.0 before 0.24.1, when run with the streamable-http or sse transport, contains a server-side req… |
| 2026-12-15 22:20:15 | [CVE-2026-152967](https://nvd.nist.gov/vuln/detail/CVE-2026-152967) | High | 8.7 | mcp-atlassian from 0.22.0 before 0.24.0 contains an information disclosure vulnerability in jira_add_comment that silen… |
| 2026-12-15 22:20:16 | [CVE-2026-152968](https://nvd.nist.gov/vuln/detail/CVE-2026-152968) | High | 8.7 | mcp-atlassian from 0.22.0 before 0.24.1 contains a missing path restriction in the ConfluenceFetcher download_attachmen… |
| 2026-12-15 22:20:16 | [CVE-2026-152969](https://nvd.nist.gov/vuln/detail/CVE-2026-152969) | High | 7.0 | mcp-atlassian before 0.24.1 binds its OAuth setup callback server to all network interfaces even when the redirect URI… |
| 2026-12-15 22:20:16 | [CVE-2026-152975](https://nvd.nist.gov/vuln/detail/CVE-2026-152975) | High | 8.6 | mcp-atlassian before 0.24.1 contains an authorization bypass vulnerability that allows restricted users to escape JIRA_… |
| 2026-12-15 22:20:16 | [CVE-2026-152976](https://nvd.nist.gov/vuln/detail/CVE-2026-152976) | High | 7.1 | mcp-atlassian from 0.22.0 before 0.24.1 contains a JQL/CQL injection vulnerability that allows MCP server users to bypa… |
| 2026-12-15 22:20:16 | [CVE-2026-152977](https://nvd.nist.gov/vuln/detail/CVE-2026-152977) | High | 7.1 | mcp-atlassian before 0.24.1 contains a path traversal vulnerability in the jira_remove_issue_link MCP tool because the… |
| 2026-12-15 22:20:17 | [CVE-2026-152978](https://nvd.nist.gov/vuln/detail/CVE-2026-152978) | Low | 2.3 | mcp-atlassian from 0.17.0 before 0.24.1 contains a server-side request forgery vulnerability that allows authenticated… |
| 2026-12-15 22:20:17 | [CVE-2026-152979](https://nvd.nist.gov/vuln/detail/CVE-2026-152979) | Critical | 10.0 | mcp-atlassian from 0.22.0 before 0.23.1 contains an authentication bypass vulnerability that allows unauthenticated att… |
| 2026-12-15 22:20:17 | [CVE-2026-152997](https://nvd.nist.gov/vuln/detail/CVE-2026-152997) | Medium | 5.3 | Event Organiser WordPress plugin versions prior to 3.12.13 contain a missing authorization vulnerability that allows lo… |
| 2026-12-15 22:20:17 | [CVE-2026-3127](https://nvd.nist.gov/vuln/detail/CVE-2026-3127) | High | 8.0 | A flaw was found in realmd. A network attacker can exploit this vulnerability by impersonating an Active Directory (AD)… |
| 2026-12-15 22:20:18 | [CVE-2026-71516](https://nvd.nist.gov/vuln/detail/CVE-2026-71516) | High | 8.5 | minizip-ng 4.2.2 contains a heap-based buffer overflow in mz_path_is_symlink_target_safe() in mz_os.c that allows an at… |
| 2026-12-15 22:20:18 | [CVE-2026-72706](https://nvd.nist.gov/vuln/detail/CVE-2026-72706) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-15 22:20:18 | [CVE-2026-73525](https://nvd.nist.gov/vuln/detail/CVE-2026-73525) | Medium | 5.1 | Hi.Events before 1.11.1-beta contains a formula injection vulnerability in its organizer spreadsheet exports that allow… |
| 2026-12-15 22:20:19 | [CVE-2026-73681](https://nvd.nist.gov/vuln/detail/CVE-2026-73681) | High | 7.1 | FFmpeg before 8.1.3 contains an information disclosure vulnerability in the LCL/ZLIB video decoder that allows attacker… |
| 2026-12-15 22:20:19 | [CVE-2026-83812](https://nvd.nist.gov/vuln/detail/CVE-2026-83812) | Medium | 6.1 | ChurchCRM is an open-source church management system. In versions up to and including 7.4.0, ChurchCRM's Pledge Editor… |
| 2026-12-15 22:20:19 | [CVE-2026-87368](https://nvd.nist.gov/vuln/detail/CVE-2026-87368) | Medium | 5.5 | Vulnerability in the Oracle Communications ASAP product of Oracle Communications (component: Security). Supported versi… |
| 2026-12-15 23:18:17 | [CVE-2026-108170](https://nvd.nist.gov/vuln/detail/CVE-2026-108170) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-15 23:18:29 | [CVE-2026-122268](https://nvd.nist.gov/vuln/detail/CVE-2026-122268) | Medium | 5.3 | In PgCat releases through 1.2.0, certain PostgreSQL client messages can end an authenticated client's handling while it… |
| 2026-12-15 23:18:35 | [CVE-2026-150269](https://nvd.nist.gov/vuln/detail/CVE-2026-150269) | High | 7.1 | PgCat releases through 1.2.1 allocate memory based on a client-declared PostgreSQL message length before the message bo… |
| 2026-12-15 23:18:38 | [CVE-2026-153067](https://nvd.nist.gov/vuln/detail/CVE-2026-153067) | Medium | 6.3 | Improper restriction of excessive authentication attempts in Cyberwatch Vulnerability Manager and Compliance Manager 14… |
| 2026-12-15 23:18:38 | [CVE-2026-153068](https://nvd.nist.gov/vuln/detail/CVE-2026-153068) | Low | 2.1 | Missing integrity protection and use of a predictable initialization vector in the AES-256-CBC encryption of stored API… |
| 2026-12-15 23:18:38 | [CVE-2026-153069](https://nvd.nist.gov/vuln/detail/CVE-2026-153069) | Medium | 6.3 | Improper restriction of excessive authentication attempts in Cyberwatch Vulnerability Manager and Compliance Manager 15… |
| 2026-12-15 23:18:38 | [CVE-2026-153070](https://nvd.nist.gov/vuln/detail/CVE-2026-153070) | Medium | 6.9 | Authentication bypass using an alternate path in the bundled nginx configuration of Cyberwatch Vulnerability Manager an… |
| 2026-12-15 23:18:39 | [CVE-2026-153071](https://nvd.nist.gov/vuln/detail/CVE-2026-153071) | Low | 2.3 | Insufficient session expiration in Cyberwatch Vulnerability Manager and Compliance Manager before 15.7.0 allows a remot… |
| 2026-12-15 23:18:39 | [CVE-2026-153072](https://nvd.nist.gov/vuln/detail/CVE-2026-153072) | High | 7.2 | Missing verification of SSH host keys in the agentless connections of Cyberwatch Vulnerability Manager and Compliance M… |
| 2026-12-15 23:18:39 | [CVE-2026-153073](https://nvd.nist.gov/vuln/detail/CVE-2026-153073) | High | 8.6 | Improper neutralization of special elements in the Windows patch deployment script generator of Cyberwatch Vulnerabilit… |
| 2026-12-15 23:18:39 | [CVE-2026-153074](https://nvd.nist.gov/vuln/detail/CVE-2026-153074) | Low | 2.3 | Improper neutralization of special elements in the LDAP authentication of Cyberwatch Vulnerability Manager and Complian… |
| 2026-12-15 23:18:39 | [CVE-2026-153075](https://nvd.nist.gov/vuln/detail/CVE-2026-153075) | Medium | 5.3 | Authorization bypass through a user-controlled key in the product name filter of the Technologies tab of the asset page… |
| 2026-12-15 23:18:39 | [CVE-2026-153076](https://nvd.nist.gov/vuln/detail/CVE-2026-153076) | Medium | 6.9 | Improper verification of cryptographic signature in the /saml_logout endpoint of Cyberwatch Vulnerability Manager and C… |
| 2026-12-15 23:18:40 | [CVE-2026-153077](https://nvd.nist.gov/vuln/detail/CVE-2026-153077) | Medium | 6.9 | Missing authentication for a critical function in the Cyberwatch WAPT integration proxy (cyberwatch_wapt_proxy) before… |
| 2026-12-15 23:18:40 | [CVE-2026-153078](https://nvd.nist.gov/vuln/detail/CVE-2026-153078) | High | 7.1 | Incorrect authorization in the exports endpoints of the REST API of Cyberwatch Vulnerability Manager and Compliance Man… |
| 2026-12-15 23:18:40 | [CVE-2026-153079](https://nvd.nist.gov/vuln/detail/CVE-2026-153079) | Low | 2.0 | Stored cross-site scripting in the Markdown rendering of asset comments of Cyberwatch Vulnerability Manager and Complia… |
| 2026-12-15 23:18:40 | [CVE-2026-153080](https://nvd.nist.gov/vuln/detail/CVE-2026-153080) | High | 7.3 | Uncontrolled search path element in the fr.cyberwatch.agent.pkg LaunchDaemon of the Cyberwatch agent for macOS 3.0 befo… |
| 2026-12-15 23:18:40 | [CVE-2026-153081](https://nvd.nist.gov/vuln/detail/CVE-2026-153081) | High | 8.5 | Uncontrolled search path element in the optional Linux applicative packages scan of Cyberwatch Vulnerability Manager an… |
| 2026-12-15 23:18:41 | [CVE-2026-153082](https://nvd.nist.gov/vuln/detail/CVE-2026-153082) | High | 8.5 | Uncontrolled search path element in the optional Linux Log4j, Spring4Shell and Apache Commons Text scans of Cyberwatch… |
| 2026-12-15 23:18:41 | [CVE-2026-153083](https://nvd.nist.gov/vuln/detail/CVE-2026-153083) | High | 7.4 | Improper privilege management in the role mapping of SAML and OpenID Connect identity providers of Cyberwatch Vulnerabi… |
| 2026-12-15 23:18:41 | [CVE-2026-153084](https://nvd.nist.gov/vuln/detail/CVE-2026-153084) | Medium | 5.3 | Incorrect authorization in API v3 of Cyberwatch Vulnerability Manager and Compliance Manager 14.6.0 before 16.3.0 allow… |
| 2026-12-15 23:18:41 | [CVE-2026-153085](https://nvd.nist.gov/vuln/detail/CVE-2026-153085) | Medium | 5.3 | Incorrect authorization in the JSON export of vulnerabilities of Cyberwatch Vulnerability Manager and Compliance Manage… |
| 2026-12-15 23:18:41 | [CVE-2026-153086](https://nvd.nist.gov/vuln/detail/CVE-2026-153086) | Medium | 6.9 | Insufficiently protected credentials in the edit form of stored credentials of Cyberwatch Vulnerability Manager and Com… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
