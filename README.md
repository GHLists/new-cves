# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-30 01:18 UTC

New CVEs published between 2026-12-30 00:18 UTC and 2026-12-30 01:18 UTC.

[Full CSV](data/new-cves-2026-12-30T01-18-36-382509Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-30 00:19:13 | [CVE-2023-54432](https://nvd.nist.gov/vuln/detail/CVE-2023-54432) | Critical | 9.3 | PGYER CodeFever before commit 21078db contains an authentication bypass vulnerability that allows unauthenticated attac… |
| 2026-12-30 00:19:14 | [CVE-2026-110272](https://nvd.nist.gov/vuln/detail/CVE-2026-110272) |  |  | Mojo::Message::Request versions before 9.51 for Perl remove a SCRIPT_NAME prefix from PATH_INFO under CGI and PSGI even… |
| 2026-12-30 00:19:14 | [CVE-2026-114632](https://nvd.nist.gov/vuln/detail/CVE-2026-114632) |  |  | Audio::Scan versions before 1.15 for Perl read out of bounds when scanning a file with a crafted APE tag. Audio::Scan i… |
| 2026-12-30 00:19:14 | [CVE-2026-146561](https://nvd.nist.gov/vuln/detail/CVE-2026-146561) |  |  | Mojo::Content::MultiPart versions before 9.56 for Perl allow memory exhaustion via deeply nested multipart bodies. Mojo… |
| 2026-12-30 00:19:14 | [CVE-2026-161538](https://nvd.nist.gov/vuln/detail/CVE-2026-161538) | Critical | 9.3 | A flaw has been found in Star Micronics TSP100 up to 20261202. Affected by this issue is some unknown functionality of… |
| 2026-12-30 00:19:14 | [CVE-2026-161539](https://nvd.nist.gov/vuln/detail/CVE-2026-161539) | Medium | 5.5 | A vulnerability has been found in Xinhu RockOA up to 2.7.7. This affects the function downimgnewAction of the file webm… |
| 2026-12-30 00:19:15 | [CVE-2026-161540](https://nvd.nist.gov/vuln/detail/CVE-2026-161540) | Medium | 5.5 | A vulnerability was found in Xinhu Rainrock RockOA up to 2.7.7. This vulnerability affects the function backAction of t… |
| 2026-12-30 00:19:15 | [CVE-2026-161581](https://nvd.nist.gov/vuln/detail/CVE-2026-161581) | Critical | 10.0 | A vulnerability was identified in Mercury B360G 1.0.5 Build 20241220 Rel.16619. Impacted is the function uhttpdSetPassw… |
| 2026-12-30 01:18:04 | [CVE-2025-71507](https://nvd.nist.gov/vuln/detail/CVE-2025-71507) | Medium | 6.8 | Nginx Proxy Manager before 2.15.0 contains an information exposure vulnerability that writes DNS provider credentials t… |
| 2026-12-30 01:18:05 | [CVE-2026-160251](https://nvd.nist.gov/vuln/detail/CVE-2026-160251) |  |  | Mojo::Headers versions before 9.56 for Perl allow HTTP header injection via line breaks in values set through the per-h… |
| 2026-12-30 01:18:05 | [CVE-2026-160252](https://nvd.nist.gov/vuln/detail/CVE-2026-160252) |  |  | Mojolicious::Static versions before 9.56 for Perl serve files for non-canonical paths, bypassing access checks on the r… |
| 2026-12-30 01:18:05 | [CVE-2026-160253](https://nvd.nist.gov/vuln/detail/CVE-2026-160253) |  |  | Mojolicious versions before 9.56 for Perl route paths that only share a prefix with a mounted application to that appli… |
| 2026-12-30 01:18:05 | [CVE-2026-160254](https://nvd.nist.gov/vuln/detail/CVE-2026-160254) |  |  | Mojo::Cookie::Request versions before 9.56 for Perl read additional cookies from the value of a single cookie. Mojo::Co… |
| 2026-12-30 01:18:05 | [CVE-2026-160256](https://nvd.nist.gov/vuln/detail/CVE-2026-160256) |  |  | Mojo::URL versions before 9.56 for Perl render a path that starts with two slashes as a link to another host. Mojo::URL… |
| 2026-12-30 01:18:06 | [CVE-2026-160257](https://nvd.nist.gov/vuln/detail/CVE-2026-160257) |  |  | Mojo::Server::Daemon versions before 9.56 for Perl pass requests that exceed the header limits to the application witho… |
| 2026-12-30 01:18:06 | [CVE-2026-160258](https://nvd.nist.gov/vuln/detail/CVE-2026-160258) |  |  | Mojo::UserAgent versions before 9.56 for Perl send proxy credentials to the target of a redirect. Mojo::UserAgent is a… |
| 2026-12-30 01:18:06 | [CVE-2026-160261](https://nvd.nist.gov/vuln/detail/CVE-2026-160261) |  |  | Mojo::UserAgent versions before 9.56 for Perl send proxy credentials to the target server when a proxy tunnel is reused… |
| 2026-12-30 01:18:06 | [CVE-2026-160263](https://nvd.nist.gov/vuln/detail/CVE-2026-160263) |  |  | Mojo::Message versions before 9.56 for Perl decode form parameters with any charset named in the request Content-Type.… |
| 2026-12-30 01:18:06 | [CVE-2026-160264](https://nvd.nist.gov/vuln/detail/CVE-2026-160264) |  |  | Mojo::Content versions from 9.41 before 9.56 for Perl allow CPU exhaustion via requests with a text/event-stream body.… |
| 2026-12-30 01:18:06 | [CVE-2026-160265](https://nvd.nist.gov/vuln/detail/CVE-2026-160265) |  |  | Mojo::Content versions before 9.56 for Perl allow CPU exhaustion via a multipart Content-Type that is matched again on… |
| 2026-12-30 01:18:06 | [CVE-2026-160266](https://nvd.nist.gov/vuln/detail/CVE-2026-160266) |  |  | Mojo::Headers versions before 9.56 for Perl do not count folded header lines toward max_lines. Mojo::Headers holds the… |
| 2026-12-30 01:18:06 | [CVE-2026-160267](https://nvd.nist.gov/vuln/detail/CVE-2026-160267) |  |  | Mojo::Cookie::Request versions before 9.56 for Perl allow CPU exhaustion via Cookie headers with many names without val… |
| 2026-12-30 01:18:06 | [CVE-2026-160268](https://nvd.nist.gov/vuln/detail/CVE-2026-160268) |  |  | Mojo::Message::Request versions before 9.56 for Perl allow CPU exhaustion via whitespace before the request line. Mojo:… |
| 2026-12-30 01:18:06 | [CVE-2026-160270](https://nvd.nist.gov/vuln/detail/CVE-2026-160270) |  |  | Mojo::Content versions before 9.56 for Perl allow HTTP request smuggling via a Content-Length sent with a chunked reque… |
| 2026-12-30 01:18:07 | [CVE-2026-160271](https://nvd.nist.gov/vuln/detail/CVE-2026-160271) |  |  | Mojo::DOM versions before 9.56 for Perl allow CPU exhaustion via HTML with many incomplete start tags. Mojo::DOM is an… |
| 2026-12-30 01:18:07 | [CVE-2026-160272](https://nvd.nist.gov/vuln/detail/CVE-2026-160272) |  |  | Mojo::Message versions before 9.56 for Perl allow memory exhaustion via unknown charset names in the Content-Type of fo… |
| 2026-12-30 01:18:07 | [CVE-2026-160273](https://nvd.nist.gov/vuln/detail/CVE-2026-160273) |  |  | Mojo::Headers versions before 9.56 for Perl allow HTTP request smuggling via whitespace between a header name and the c… |
| 2026-12-30 01:18:07 | [CVE-2026-160274](https://nvd.nist.gov/vuln/detail/CVE-2026-160274) |  |  | Mojo::Util versions before 9.56 for Perl allow CPU exhaustion via long entity names in html_unescape. Mojo::Util provid… |
| 2026-12-30 01:18:07 | [CVE-2026-160276](https://nvd.nist.gov/vuln/detail/CVE-2026-160276) |  |  | Mojo::UserAgent versions before 9.56 for Perl send cookies for HTTPS sites to the HTTP proxy in cleartext. Mojo::UserAg… |
| 2026-12-30 01:18:07 | [CVE-2026-160278](https://nvd.nist.gov/vuln/detail/CVE-2026-160278) |  |  | Mojo::DOM versions from 9.51 before 9.56 for Perl allow CPU exhaustion via HTML with many CDATA sections, processing in… |
| 2026-12-30 01:18:07 | [CVE-2026-160279](https://nvd.nist.gov/vuln/detail/CVE-2026-160279) |  |  | Mojo::DOM versions before 9.56 for Perl allow CPU exhaustion via long runs of whitespace in attribute values matched by… |
| 2026-12-30 01:18:07 | [CVE-2026-160280](https://nvd.nist.gov/vuln/detail/CVE-2026-160280) |  |  | Mojolicious::Controller versions from 9.39 before 9.56 for Perl accept the value of one encrypted cookie under the name… |
| 2026-12-30 01:18:08 | [CVE-2026-160282](https://nvd.nist.gov/vuln/detail/CVE-2026-160282) |  |  | Mojo::Content versions before 9.56 for Perl merge trailer fields of chunked requests into the request headers. Mojo::Co… |
| 2026-12-30 01:18:08 | [CVE-2026-160283](https://nvd.nist.gov/vuln/detail/CVE-2026-160283) |  |  | Mojo::Content versions before 9.56 for Perl allow HTTP request smuggling via repeated or malformed Content-Length heade… |
| 2026-12-30 01:18:08 | [CVE-2026-160286](https://nvd.nist.gov/vuln/detail/CVE-2026-160286) |  |  | Mojo::Message versions before 9.56 for Perl allow memory exhaustion via form bodies with many small parameters. Mojo::M… |
| 2026-12-30 01:18:08 | [CVE-2026-160288](https://nvd.nist.gov/vuln/detail/CVE-2026-160288) |  |  | Mojo::UserAgent versions before 9.56 for Perl allow memory exhaustion via many 1xx informational responses in one read.… |
| 2026-12-30 01:18:08 | [CVE-2026-160289](https://nvd.nist.gov/vuln/detail/CVE-2026-160289) |  |  | Mojo::UserAgent versions from 9.31 before 9.56 for Perl keep TLS certificate verification disabled after the insecure a… |
| 2026-12-30 01:18:08 | [CVE-2026-160290](https://nvd.nist.gov/vuln/detail/CVE-2026-160290) |  |  | Mojo::UserAgent versions before 9.56 for Perl connect to the local host for URLs with the empty bracketed host "[]". Mo… |
| 2026-12-30 01:18:08 | [CVE-2026-160291](https://nvd.nist.gov/vuln/detail/CVE-2026-160291) |  |  | Mojo::UserAgent versions before 9.56 for Perl discard response size limits and event subscribers when a server sends a… |
| 2026-12-30 01:18:08 | [CVE-2026-160292](https://nvd.nist.gov/vuln/detail/CVE-2026-160292) |  |  | Mojo::UserAgent::CookieJar versions from 9.35 before 9.56 for Perl save cookie files readable by other users and write… |
| 2026-12-30 01:18:08 | [CVE-2026-160302](https://nvd.nist.gov/vuln/detail/CVE-2026-160302) |  |  | Mojo::Server versions from 8.72 before 9.56 for Perl accept the X-Forwarded-Proto header from clients that are not trus… |
| 2026-12-30 01:18:09 | [CVE-2026-160304](https://nvd.nist.gov/vuln/detail/CVE-2026-160304) |  |  | Mojo::UserAgent::CookieJar versions before 9.56 for Perl allow unencrypted responses to replace Secure cookies. Mojo::U… |
| 2026-12-30 01:18:09 | [CVE-2026-160305](https://nvd.nist.gov/vuln/detail/CVE-2026-160305) |  |  | Mojolicious::Plugin::DefaultHelpers versions from 8.18 before 9.56 for Perl relay truncated chunked responses as comple… |
| 2026-12-30 01:18:09 | [CVE-2026-160322](https://nvd.nist.gov/vuln/detail/CVE-2026-160322) |  |  | Mojo::IOLoop::Server versions before 9.56 for Perl keep connections with an unfinished TLS handshake open without a tim… |
| 2026-12-30 01:18:09 | [CVE-2026-160327](https://nvd.nist.gov/vuln/detail/CVE-2026-160327) |  |  | Mojo::IOLoop versions before 9.56 for Perl do not count unfinished TLS handshakes toward the connection limit. Mojo::IO… |
| 2026-12-30 01:18:09 | [CVE-2026-160328](https://nvd.nist.gov/vuln/detail/CVE-2026-160328) |  |  | Mojo::Server::Daemon versions before 9.56 for Perl allow memory exhaustion via WebSocket clients that send pings withou… |
| 2026-12-30 01:18:09 | [CVE-2026-160334](https://nvd.nist.gov/vuln/detail/CVE-2026-160334) |  |  | Mojo::UserAgent versions before 9.56 for Perl allow memory exhaustion via WebSocket servers that send pings without rea… |
| 2026-12-30 01:18:09 | [CVE-2026-160335](https://nvd.nist.gov/vuln/detail/CVE-2026-160335) |  |  | Mojo::UserAgent::CookieJar versions before 9.56 for Perl accept cookies for a whole top-level domain. Mojo::UserAgent::… |
| 2026-12-30 01:18:09 | [CVE-2026-160336](https://nvd.nist.gov/vuln/detail/CVE-2026-160336) |  |  | Mojo::Path versions before 9.56 for Perl treat an escaped slash as a path separator, allowing path traversal in generat… |
| 2026-12-30 01:18:09 | [CVE-2026-160337](https://nvd.nist.gov/vuln/detail/CVE-2026-160337) |  |  | Mojo::URL versions before 9.56 for Perl do not end the host at a backslash, allowing URLs to pass host checks and lead… |
| 2026-12-30 01:18:09 | [CVE-2026-160303](https://nvd.nist.gov/vuln/detail/CVE-2026-160303) |  |  | Mojolicious::Plugin::DefaultHelpers versions from 8.18 before 9.56 for Perl share backend cookies between clients in th… |
| 2026-12-30 01:18:10 | [CVE-2026-160338](https://nvd.nist.gov/vuln/detail/CVE-2026-160338) |  |  | Mojolicious::Command::Author::generate::dockerfile versions from 8.65 before 9.56 for Perl generate a Dockerfile that r… |
| 2026-12-30 01:18:10 | [CVE-2026-160422](https://nvd.nist.gov/vuln/detail/CVE-2026-160422) |  |  | Mojo::Exception versions before 9.56 for Perl allow CPU exhaustion via long exception messages. Mojo::Exception provide… |
| 2026-12-30 01:18:10 | [CVE-2026-160423](https://nvd.nist.gov/vuln/detail/CVE-2026-160423) |  |  | Mojolicious::Types versions before 9.56 for Perl allow CPU exhaustion via malformed Accept headers when the header size… |
| 2026-12-30 01:18:10 | [CVE-2026-160424](https://nvd.nist.gov/vuln/detail/CVE-2026-160424) |  |  | Mojolicious::Routes::Pattern versions before 9.56 for Perl allow CPU exhaustion via long paths matched against routes w… |
| 2026-12-30 01:18:10 | [CVE-2026-160425](https://nvd.nist.gov/vuln/detail/CVE-2026-160425) |  |  | Mojolicious::Validator versions before 9.56 for Perl allow CPU exhaustion via whitespace in values passed to the comma_… |
| 2026-12-30 01:18:10 | [CVE-2026-160426](https://nvd.nist.gov/vuln/detail/CVE-2026-160426) |  |  | Mojo::EventEmitter versions before 9.56 for Perl allow CPU exhaustion via many one-time subscribers to an event. Mojo::… |
| 2026-12-30 01:18:10 | [CVE-2026-160427](https://nvd.nist.gov/vuln/detail/CVE-2026-160427) |  |  | Mojo::UserAgent::CookieJar versions before 9.56 for Perl store an unlimited number of cookies, allowing CPU exhaustion.… |
| 2026-12-30 01:18:10 | [CVE-2026-160428](https://nvd.nist.gov/vuln/detail/CVE-2026-160428) |  |  | Mojo::DOM versions before 9.56 for Perl allow CPU exhaustion when selecting, traversing or inserting nodes of large doc… |
| 2026-12-30 01:18:10 | [CVE-2026-160429](https://nvd.nist.gov/vuln/detail/CVE-2026-160429) |  |  | Mojo::Path versions before 9.56 for Perl allow CPU exhaustion via paths with many empty segments in canonicalize. Mojo:… |
| 2026-12-30 01:18:11 | [CVE-2026-160430](https://nvd.nist.gov/vuln/detail/CVE-2026-160430) |  |  | Mojo::Content versions before 9.56 for Perl allow CPU exhaustion via chunked bodies with many small chunks. Mojo::Conte… |
| 2026-12-30 01:18:11 | [CVE-2026-160431](https://nvd.nist.gov/vuln/detail/CVE-2026-160431) |  |  | Mojo::Message::Request versions before 9.56 for Perl keep the request path percent-encoded, allowing access checks on t… |
| 2026-12-30 01:18:11 | [CVE-2026-160432](https://nvd.nist.gov/vuln/detail/CVE-2026-160432) |  |  | Mojo::Message::Request versions before 9.56 for Perl decode the request path twice under CGI and PSGI, allowing access… |
| 2026-12-30 01:18:11 | [CVE-2026-160433](https://nvd.nist.gov/vuln/detail/CVE-2026-160433) |  |  | Mojo::Message::Request versions from 9.51 before 9.56 for Perl remove the SCRIPT_NAME prefix twice from some request pa… |
| 2026-12-30 01:18:11 | [CVE-2026-160434](https://nvd.nist.gov/vuln/detail/CVE-2026-160434) |  |  | Mojolicious::Routes::Pattern versions before 9.56 for Perl do not escape placeholder values in generated paths. Mojolic… |
| 2026-12-30 01:18:11 | [CVE-2026-160435](https://nvd.nist.gov/vuln/detail/CVE-2026-160435) |  |  | Mojo::Date versions before 9.56 for Perl accept years with more than four digits, causing later dates to be parsed inco… |
| 2026-12-30 01:18:11 | [CVE-2026-160436](https://nvd.nist.gov/vuln/detail/CVE-2026-160436) |  |  | Mojo::UserAgent versions before 9.56 for Perl reuse connections after incomplete requests and responses with ambiguous… |
| 2026-12-30 01:18:11 | [CVE-2026-160437](https://nvd.nist.gov/vuln/detail/CVE-2026-160437) |  |  | Mojo::UserAgent versions before 9.56 for Perl send cookies to the wrong host for URLs with a null character in the host… |
| 2026-12-30 01:18:11 | [CVE-2026-160438](https://nvd.nist.gov/vuln/detail/CVE-2026-160438) |  |  | Mojo::Content versions from 9.55 before 9.56 for Perl check the size limit of compressed messages only after all receiv… |
| 2026-12-30 01:18:12 | [CVE-2026-160439](https://nvd.nist.gov/vuln/detail/CVE-2026-160439) |  |  | Mojo::JSON versions before 9.56 for Perl allow memory exhaustion via long strings in the pure-Perl decoder. Mojo::JSON… |
| 2026-12-30 01:18:12 | [CVE-2026-160440](https://nvd.nist.gov/vuln/detail/CVE-2026-160440) |  |  | Mojo::Server::Daemon versions before 9.56 for Perl allow CPU exhaustion via many small WebSocket messages. Mojo::Server… |
| 2026-12-30 01:18:12 | [CVE-2026-160441](https://nvd.nist.gov/vuln/detail/CVE-2026-160441) |  |  | Mojo::Transaction::WebSocket versions before 9.56 for Perl allow CPU exhaustion via many small compressed messages. Moj… |
| 2026-12-30 01:18:12 | [CVE-2026-160442](https://nvd.nist.gov/vuln/detail/CVE-2026-160442) |  |  | Mojo::Transaction::WebSocket versions before 9.56 for Perl continue to buffer data after a message has exceeded max_web… |
| 2026-12-30 01:18:12 | [CVE-2026-160443](https://nvd.nist.gov/vuln/detail/CVE-2026-160443) |  |  | Mojolicious::Plugin::DefaultHelpers versions from 8.18 before 9.56 for Perl buffer whole backend responses in memory fo… |
| 2026-12-30 01:18:12 | [CVE-2026-160444](https://nvd.nist.gov/vuln/detail/CVE-2026-160444) |  |  | Mojo::IOLoop::Stream versions before 9.56 for Perl allow CPU exhaustion via connections that are reset while the stream… |
| 2026-12-30 01:18:13 | [CVE-2026-161583](https://nvd.nist.gov/vuln/detail/CVE-2026-161583) | Medium | 5.3 | A weakness has been identified in coralogix coralogix-aws-shipper up to 1.6.1. The impacted element is the function con… |
| 2026-12-30 01:18:13 | [CVE-2026-161584](https://nvd.nist.gov/vuln/detail/CVE-2026-161584) | Low | 2.1 | A security vulnerability has been detected in Dataease SQLBot. This affects an unknown function of the file /api/v1/sys… |
| 2026-12-30 01:18:13 | [CVE-2026-161585](https://nvd.nist.gov/vuln/detail/CVE-2026-161585) | Low | 2.1 | A vulnerability was detected in Dataease SQLBot up to 1.10.4. This impacts the function question_answer_inner of the fi… |
| 2026-12-30 01:18:13 | [CVE-2026-161586](https://nvd.nist.gov/vuln/detail/CVE-2026-161586) | Low | 2.1 | A flaw has been found in DataEase SQLBot up to 1.10.4. Affected is the function load_resource of the file backend/apps/… |
| 2026-12-30 01:18:14 | [CVE-2026-162298](https://nvd.nist.gov/vuln/detail/CVE-2026-162298) | Medium | 5.3 | WPS Hide Login 1.9.13 before 1.9.24 contains a missing authorization vulnerability in the dismiss_admin_notice() AJAX h… |
| 2026-12-30 01:18:14 | [CVE-2026-162301](https://nvd.nist.gov/vuln/detail/CVE-2026-162301) | Medium | 6.9 | TubeHaus server before 3.1.0 contains an incorrect authorization vulnerability in public_blocked() that allows unauthen… |
| 2026-12-30 01:18:14 | [CVE-2026-162302](https://nvd.nist.gov/vuln/detail/CVE-2026-162302) | Medium | 6.0 | Yunion Cloudpods through 4.1.0-rc.4 contains an authorization bypass vulnerability in the llm service MCP agent feature… |
| 2026-12-30 01:18:14 | [CVE-2026-162303](https://nvd.nist.gov/vuln/detail/CVE-2026-162303) | High | 7.1 | Yunion Cloudpods through 4.1.0-rc.4 contains an external control of file name vulnerability that allows authenticated p… |
| 2026-12-30 01:18:14 | [CVE-2026-162304](https://nvd.nist.gov/vuln/detail/CVE-2026-162304) | Medium | 5.3 | MCP Registry 0.0.1 before 1.8.57 contains an allocation of resources without limits vulnerability in package ownership… |
| 2026-12-30 01:18:15 | [CVE-2026-162305](https://nvd.nist.gov/vuln/detail/CVE-2026-162305) | Medium | 6.9 | SQLite through 3.55.0 built with the R-Tree extension contains an out-of-bounds read vulnerability in rtreeUpdate() tha… |
| 2026-12-30 01:18:15 | [CVE-2026-162306](https://nvd.nist.gov/vuln/detail/CVE-2026-162306) | Medium | 4.8 | SQLite through 3.55.0 built with FTS5 contains a use-after-free vulnerability in fts5VocabOpenMethod() that resolves cu… |
| 2026-12-30 01:18:15 | [CVE-2026-162307](https://nvd.nist.gov/vuln/detail/CVE-2026-162307) | Medium | 6.9 | SQLite through 3.55.0 built with FTS3 or FTS4 contains a heap-based buffer overflow vulnerability in fts3TruncateNode()… |
| 2026-12-30 01:18:15 | [CVE-2026-162308](https://nvd.nist.gov/vuln/detail/CVE-2026-162308) | Medium | 5.3 | JeeSite before 5.18.1 contains an insecure direct object reference vulnerability in MsgInnerController that allows auth… |
| 2026-12-30 01:18:15 | [CVE-2026-162309](https://nvd.nist.gov/vuln/detail/CVE-2026-162309) | Medium | 6.9 | Memtly.Community before 1.0.7.8 contains an authorization bypass vulnerability in the UploadFileChunk and UploadComplet… |
| 2026-12-30 01:18:16 | [CVE-2026-162311](https://nvd.nist.gov/vuln/detail/CVE-2026-162311) | Medium | 6.8 | python-hdwallet 3.6.0 before 3.9.2 contains an incorrect calculation vulnerability in AlgorandHD.drive() where non-hard… |
| 2026-12-30 01:18:16 | [CVE-2026-162312](https://nvd.nist.gov/vuln/detail/CVE-2026-162312) | Medium | 4.8 | SQLite through 3.55.0 contains a heap buffer over-read vulnerability in the json_each, json_tree, jsonb_each and jsonb_… |
| 2026-12-30 01:18:16 | [CVE-2026-16483](https://nvd.nist.gov/vuln/detail/CVE-2026-16483) |  |  | Mojo::UserAgent versions before 9.55 for Perl do not apply max_response_size to decompressed content, allowing memory e… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
