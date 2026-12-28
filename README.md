# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 22:21 UTC

New CVEs published between 2026-12-28 21:21 UTC and 2026-12-28 22:21 UTC.

[Full CSV](data/new-cves-2026-12-28T22-21-07-28377Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 22:19:22 | [CVE-2026-155543](https://nvd.nist.gov/vuln/detail/CVE-2026-155543) |  |  | Template::Stash::Context versions before 3.107 for Perl allow request data to call class methods and run Perl by assign… |
| 2026-12-28 22:19:22 | [CVE-2026-155544](https://nvd.nist.gov/vuln/detail/CVE-2026-155544) |  |  | Template::Provider versions before 3.107 for Perl allow reading files outside INCLUDE_PATH on Windows and Cygwin via ba… |
| 2026-12-28 22:19:22 | [CVE-2026-155545](https://nvd.nist.gov/vuln/detail/CVE-2026-155545) |  |  | Template::Plugin::Datafile versions before 3.107 for Perl allow templates to read Perl package variables via PerlIO lay… |
| 2026-12-28 22:19:22 | [CVE-2026-155546](https://nvd.nist.gov/vuln/detail/CVE-2026-155546) |  |  | Template::Plugin::Assert versions before 3.107 for Perl expose one request's template variables to later templates via… |
| 2026-12-28 22:19:22 | [CVE-2026-155547](https://nvd.nist.gov/vuln/detail/CVE-2026-155547) |  |  | Template::Document versions before 3.107 for Perl allow templates to plant blocks in cached templates that run in other… |
| 2026-12-28 22:19:22 | [CVE-2026-155548](https://nvd.nist.gov/vuln/detail/CVE-2026-155548) |  |  | Template::View versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via unchecked base an… |
| 2026-12-28 22:19:22 | [CVE-2026-155549](https://nvd.nist.gov/vuln/detail/CVE-2026-155549) |  |  | Template::VMethods versions before 3.107 for Perl expose and delete private members via a key argument to the item, exi… |
| 2026-12-28 22:19:22 | [CVE-2026-155550](https://nvd.nist.gov/vuln/detail/CVE-2026-155550) |  |  | Template::Directive versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a hash with… |
| 2026-12-28 22:19:23 | [CVE-2026-155551](https://nvd.nist.gov/vuln/detail/CVE-2026-155551) |  |  | Template::Stash::XS versions before 3.107 for Perl return an object's hash field in place of a method's error when the… |
| 2026-12-28 22:19:23 | [CVE-2026-155552](https://nvd.nist.gov/vuln/detail/CVE-2026-155552) |  |  | Template::Parser versions before 3.107 for Perl allow cross-site scripting into other templates via a DEBUG directive h… |
| 2026-12-28 22:19:23 | [CVE-2026-155553](https://nvd.nist.gov/vuln/detail/CVE-2026-155553) |  |  | Template::Filters versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a PerlIO layer… |
| 2026-12-28 22:19:23 | [CVE-2026-155554](https://nvd.nist.gov/vuln/detail/CVE-2026-155554) |  |  | Template::Stash::XS versions before 3.107 for Perl build malformed UTF-8 strings when the list join virtual method join… |
| 2026-12-28 22:19:23 | [CVE-2026-155555](https://nvd.nist.gov/vuln/detail/CVE-2026-155555) |  |  | Template::Stash::XS versions before 3.107 for Perl read freed memory when a list held in a template variable is used as… |
| 2026-12-28 22:19:23 | [CVE-2026-155556](https://nvd.nist.gov/vuln/detail/CVE-2026-155556) |  |  | Template::Context versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled by passing a macro… |
| 2026-12-28 22:19:23 | [CVE-2026-155557](https://nvd.nist.gov/vuln/detail/CVE-2026-155557) |  |  | Template::Plugin::Filter versions before 3.107 for Perl allow a template to replace the html filter for later requests… |
| 2026-12-28 22:19:23 | [CVE-2026-155560](https://nvd.nist.gov/vuln/detail/CVE-2026-155560) |  |  | Template::VMethods versions before 3.107 for Perl allow CPU exhaustion via a regular expression built from the size arg… |
| 2026-12-28 22:19:24 | [CVE-2026-155561](https://nvd.nist.gov/vuln/detail/CVE-2026-155561) |  |  | Template::Namespace::Constants versions before 3.107 for Perl allow a constant value containing a backslash to run Perl… |
| 2026-12-28 22:19:24 | [CVE-2026-155563](https://nvd.nist.gov/vuln/detail/CVE-2026-155563) |  |  | Template::Stash versions before 3.107 for Perl leak one request's variables into later requests via a key in imported d… |
| 2026-12-28 22:19:24 | [CVE-2026-155564](https://nvd.nist.gov/vuln/detail/CVE-2026-155564) |  |  | Template::Plugin::String versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled by freeing… |
| 2026-12-28 22:19:24 | [CVE-2026-155567](https://nvd.nist.gov/vuln/detail/CVE-2026-155567) |  |  | Template::Directive versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a double-quo… |
| 2026-12-28 22:19:24 | [CVE-2026-155600](https://nvd.nist.gov/vuln/detail/CVE-2026-155600) |  |  | Template::Plugin::Scalar versions before 3.107 for Perl expose private stash members to templates via a method name wit… |
| 2026-12-28 22:19:24 | [CVE-2026-155601](https://nvd.nist.gov/vuln/detail/CVE-2026-155601) |  |  | Template::Directive versions before 3.107 for Perl let the string Template::Iterator in FOREACH data make template proc… |
| 2026-12-28 22:19:24 | [CVE-2026-155602](https://nvd.nist.gov/vuln/detail/CVE-2026-155602) |  |  | Template::Plugin::Date versions before 3.107 for Perl do not restore the process locale when strftime() dies in format(… |
| 2026-12-28 22:19:24 | [CVE-2026-155603](https://nvd.nist.gov/vuln/detail/CVE-2026-155603) |  |  | Template::Plugins versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled when a chained plu… |
| 2026-12-28 22:19:24 | [CVE-2026-155605](https://nvd.nist.gov/vuln/detail/CVE-2026-155605) |  |  | Template::Provider versions before 3.107 for Perl serve a cached template from outside a per-request INCLUDE_PATH when… |
| 2026-12-28 22:19:25 | [CVE-2026-155606](https://nvd.nist.gov/vuln/detail/CVE-2026-155606) |  |  | Template::Directive versions before 3.107 for Perl leak one request's variables into later requests when LAST or NEXT i… |
| 2026-12-28 22:19:25 | [CVE-2026-155607](https://nvd.nist.gov/vuln/detail/CVE-2026-155607) |  |  | Template::Stash::XS versions before 3.107 for Perl store auto-vivified hashes under a mis-encoded UTF-8 key, so data wr… |
| 2026-12-28 22:19:25 | [CVE-2026-155608](https://nvd.nist.gov/vuln/detail/CVE-2026-155608) |  |  | Template::Directive versions before 3.107 for Perl let a list item with import or loop keys take over later items and t… |
| 2026-12-28 22:19:25 | [CVE-2026-155609](https://nvd.nist.gov/vuln/detail/CVE-2026-155609) |  |  | Template::Plugin::String versions before 3.107 for Perl allow regular expression denial of service via the pop() and sh… |
| 2026-12-28 22:19:25 | [CVE-2026-155610](https://nvd.nist.gov/vuln/detail/CVE-2026-155610) |  |  | Template::Parser versions before 3.107 for Perl allow a template file name containing a line feed to run Perl with EVAL… |
| 2026-12-28 22:19:25 | [CVE-2026-155611](https://nvd.nist.gov/vuln/detail/CVE-2026-155611) |  |  | Template::VMethods versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a use after f… |
| 2026-12-28 22:19:25 | [CVE-2026-155612](https://nvd.nist.gov/vuln/detail/CVE-2026-155612) |  |  | Template::Directive versions before 3.107 for Perl loop forever when NEXT inside TRY or CATCH skips the last FOREACH it… |
| 2026-12-28 22:19:25 | [CVE-2026-155613](https://nvd.nist.gov/vuln/detail/CVE-2026-155613) |  |  | Template::VMethods versions before 3.107 for Perl allow memory exhaustion via unbounded counts in the list first, last… |
| 2026-12-28 22:19:26 | [CVE-2026-155614](https://nvd.nist.gov/vuln/detail/CVE-2026-155614) |  |  | Template::Filters versions before 3.107 for Perl allow templates to write files outside OUTPUT_PATH via a redirect file… |
| 2026-12-28 22:19:26 | [CVE-2026-155615](https://nvd.nist.gov/vuln/detail/CVE-2026-155615) |  |  | Template::Stash versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a hash slice of… |
| 2026-12-28 22:19:26 | [CVE-2026-155616](https://nvd.nist.gov/vuln/detail/CVE-2026-155616) |  |  | Template::Exception versions before 3.107 for Perl allow CPU exhaustion via an exception type ending in many dots in se… |
| 2026-12-28 22:19:26 | [CVE-2026-155617](https://nvd.nist.gov/vuln/detail/CVE-2026-155617) |  |  | Template::Plugin::Dumper versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a Sortk… |
| 2026-12-28 22:19:26 | [CVE-2026-155618](https://nvd.nist.gov/vuln/detail/CVE-2026-155618) |  |  | Template::Stash::Context versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled by overwrit… |
| 2026-12-28 22:19:26 | [CVE-2026-155619](https://nvd.nist.gov/vuln/detail/CVE-2026-155619) |  |  | Template::Parser versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a quoted BLOCK… |
| 2026-12-28 22:19:26 | [CVE-2026-155621](https://nvd.nist.gov/vuln/detail/CVE-2026-155621) |  |  | Template::Stash::XS versions before 3.107 for Perl read freed memory when a macro called by the list join virtual metho… |
| 2026-12-28 22:19:26 | [CVE-2026-155623](https://nvd.nist.gov/vuln/detail/CVE-2026-155623) |  |  | Template::Directive versions before 3.107 for Perl allow templates to write private object members and run Perl with EV… |
| 2026-12-28 22:19:26 | [CVE-2026-155624](https://nvd.nist.gov/vuln/detail/CVE-2026-155624) |  |  | Template::Plugin::Filter versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via an obje… |
| 2026-12-28 22:19:26 | [CVE-2026-155684](https://nvd.nist.gov/vuln/detail/CVE-2026-155684) |  |  | Template::Provider versions before 3.107 for Perl allow memory exhaustion via an unbounded cache of missing template na… |
| 2026-12-28 22:19:27 | [CVE-2026-158185](https://nvd.nist.gov/vuln/detail/CVE-2026-158185) | High | 8.5 | A path traversal vulnerability exists in the ISP profile upgrade function of Deco X50-5G v1.0. An authenticated attacke… |
| 2026-12-28 22:19:27 | [CVE-2026-160777](https://nvd.nist.gov/vuln/detail/CVE-2026-160777) | Critical | 9.3 | HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains an authentication bypass vulnerability in the /a… |
| 2026-12-28 22:19:27 | [CVE-2026-160778](https://nvd.nist.gov/vuln/detail/CVE-2026-160778) | Critical | 9.2 | HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains a missing authorization vulnerability in the ano… |
| 2026-12-28 22:19:27 | [CVE-2026-160917](https://nvd.nist.gov/vuln/detail/CVE-2026-160917) |  |  | Net::SAML2 versions from 0.86 before 0.91 for Perl allow SAML authentication bypass via an IdP-signed element nested in… |
| 2026-12-28 22:19:27 | [CVE-2026-161185](https://nvd.nist.gov/vuln/detail/CVE-2026-161185) | High | 7.7 | Nginx UI is a web user interface for the Nginx web server. Prior to 2.9.0, the TestHealthCheck endpoint at POST /api/si… |
| 2026-12-28 22:19:27 | [CVE-2026-161211](https://nvd.nist.gov/vuln/detail/CVE-2026-161211) | Critical | 9.8 | The Nu Html Checker (vnu) checks HTML, CSS, and SVG documents for conformance. Prior to 26.12.22, web-service deploymen… |
| 2026-12-28 22:19:28 | [CVE-2026-161254](https://nvd.nist.gov/vuln/detail/CVE-2026-161254) | High | 7.1 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, DELETE /_db/<db>/_ap… |
| 2026-12-28 22:19:28 | [CVE-2026-161259](https://nvd.nist.gov/vuln/detail/CVE-2026-161259) | Medium | 6.5 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.14, x-arango-lz… |
| 2026-12-28 22:19:29 | [CVE-2026-161261](https://nvd.nist.gov/vuln/detail/CVE-2026-161261) | Low | 2.5 | ssh-keysign in OpenSSH before 10.7 can mishandle HostbasedAuthentication because of effects of environment variables an… |
| 2026-12-28 22:19:29 | [CVE-2026-161262](https://nvd.nist.gov/vuln/detail/CVE-2026-161262) | Critical | 9.9 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.10, requests un… |
| 2026-12-28 22:19:29 | [CVE-2026-161263](https://nvd.nist.gov/vuln/detail/CVE-2026-161263) | Medium | 4.3 | sshd in OpenSSH before 10.7 does not constrain (e.g., as a function of MaxAuthTries) the number of successful PK_OK res… |
| 2026-12-28 22:19:29 | [CVE-2026-161264](https://nvd.nist.gov/vuln/detail/CVE-2026-161264) | Medium | 6.5 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.4 until 3.12.13, when the no… |
| 2026-12-28 22:19:29 | [CVE-2026-161265](https://nvd.nist.gov/vuln/detail/CVE-2026-161265) | High | 8.1 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.13, encoding::l… |
| 2026-12-28 22:19:29 | [CVE-2026-161266](https://nvd.nist.gov/vuln/detail/CVE-2026-161266) | Medium | 5.3 | sshd in OpenSSH before 10.7, when comparing a count value to the MaxAuthTries setting, does not consider malformed GSSA… |
| 2026-12-28 22:19:30 | [CVE-2026-161267](https://nvd.nist.gov/vuln/detail/CVE-2026-161267) | Medium | 6.5 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.10.0 until 3.12.13, a SEARCH qu… |
| 2026-12-28 22:19:30 | [CVE-2026-161268](https://nvd.nist.gov/vuln/detail/CVE-2026-161268) | Critical | 9.9 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, Foxx management acti… |
| 2026-12-28 22:19:30 | [CVE-2026-161269](https://nvd.nist.gov/vuln/detail/CVE-2026-161269) | Critical | 9.8 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.8 until 3.12.11, ES256 JWT f… |
| 2026-12-28 22:19:30 | [CVE-2026-161270](https://nvd.nist.gov/vuln/detail/CVE-2026-161270) | Medium | 6.5 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.13, an MDI or MDI-prefix… |
| 2026-12-28 22:19:30 | [CVE-2026-161271](https://nvd.nist.gov/vuln/detail/CVE-2026-161271) | Low | 3.7 | sshd in OpenSSH before 10.7 does not properly set a rate limit for potentially unwanted (aka "spammy") log data. |
| 2026-12-28 22:19:30 | [CVE-2026-161273](https://nvd.nist.gov/vuln/detail/CVE-2026-161273) | Critical | 9.9 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.9, self-hosted deploymen… |
| 2026-12-28 22:19:31 | [CVE-2026-161274](https://nvd.nist.gov/vuln/detail/CVE-2026-161274) | Low | 3.7 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.13, validation of an una… |
| 2026-12-28 22:19:31 | [CVE-2026-161276](https://nvd.nist.gov/vuln/detail/CVE-2026-161276) | Medium | 6.5 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.13, POST /_api/dump/star… |
| 2026-12-28 22:19:31 | [CVE-2026-161277](https://nvd.nist.gov/vuln/detail/CVE-2026-161277) | High | 8.1 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, including affected 3… |
| 2026-12-28 22:19:31 | [CVE-2026-161278](https://nvd.nist.gov/vuln/detail/CVE-2026-161278) | High | 7.1 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.13, the default database… |
| 2026-12-28 22:19:31 | [CVE-2026-161279](https://nvd.nist.gov/vuln/detail/CVE-2026-161279) | High | 8.1 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.5 until 3.12.10.1, the acces… |
| 2026-12-28 22:19:32 | [CVE-2026-161280](https://nvd.nist.gov/vuln/detail/CVE-2026-161280) | High | 8.1 | ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.10, Foxx servic… |
| 2026-12-28 22:19:32 | [CVE-2026-161281](https://nvd.nist.gov/vuln/detail/CVE-2026-161281) | Critical | 9.9 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.11, POST /_api/tasks acc… |
| 2026-12-28 22:19:32 | [CVE-2026-161282](https://nvd.nist.gov/vuln/detail/CVE-2026-161282) | Medium | 5.3 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.13, POST and PUT request… |
| 2026-12-28 22:19:32 | [CVE-2026-161283](https://nvd.nist.gov/vuln/detail/CVE-2026-161283) | Medium | 4.8 | Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.6, a… |
| 2026-12-28 22:19:32 | [CVE-2026-161284](https://nvd.nist.gov/vuln/detail/CVE-2026-161284) | High | 7.4 | Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.6, a… |
| 2026-12-28 22:19:32 | [CVE-2026-161285](https://nvd.nist.gov/vuln/detail/CVE-2026-161285) | Medium | 5.9 | Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.6, no… |
| 2026-12-28 22:19:33 | [CVE-2026-161286](https://nvd.nist.gov/vuln/detail/CVE-2026-161286) | High | 7.4 | Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.6, fo… |
| 2026-12-28 22:19:33 | [CVE-2026-80070](https://nvd.nist.gov/vuln/detail/CVE-2026-80070) | Medium | 5.3 | MasterStudy LMS plugin for WordPress through 3.7.62 contains a missing authorization vulnerability in the wpcfto_upload… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
