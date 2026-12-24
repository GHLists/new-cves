# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 17:19 UTC

New CVEs published between 2026-12-24 16:18 UTC and 2026-12-24 17:19 UTC.

[Full CSV](data/new-cves-2026-12-24T17-19-08-313507Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 16:19:03 | [CVE-2026-158904](https://nvd.nist.gov/vuln/detail/CVE-2026-158904) | Medium | 5.9 | A flaw was found on rsyslog's TCP input modules. A malformed frames may lead to one or two error messages being generat… |
| 2026-12-24 16:19:03 | [CVE-2026-159266](https://nvd.nist.gov/vuln/detail/CVE-2026-159266) | Medium | 6.9 | A flaw has been found in grommunio grommunio-archive 1.4.9-lp160.5.14. This impacts the function parse_line of the file… |
| 2026-12-24 16:19:04 | [CVE-2026-159267](https://nvd.nist.gov/vuln/detail/CVE-2026-159267) | Medium | 5.3 | A vulnerability has been found in grommunio admin-api up to 1.20. Affected is the function resetPasswd of the file endp… |
| 2026-12-24 16:19:04 | [CVE-2026-159397](https://nvd.nist.gov/vuln/detail/CVE-2026-159397) | Medium | 4.3 | Missing Authorization vulnerability in RelyWP Simple Points and Rewards simple-points-and-rewards allows Exploiting Inc… |
| 2026-12-24 16:19:04 | [CVE-2026-159502](https://nvd.nist.gov/vuln/detail/CVE-2026-159502) | Medium | 6.8 | SQLite before 3.55.0 contains a stack exhaustion vulnerability in selectExpander() because FROM-clause subqueries withi… |
| 2026-12-24 16:19:05 | [CVE-2026-159503](https://nvd.nist.gov/vuln/detail/CVE-2026-159503) | Medium | 5.8 | SQLite 3.13.0 before 3.55.0 built with the session extension contains a heap buffer over-read in sqlite3changeset_final… |
| 2026-12-24 16:19:05 | [CVE-2026-159504](https://nvd.nist.gov/vuln/detail/CVE-2026-159504) | Medium | 6.8 | SQLite before 3.55.0 built with FTS5 contains an out-of-bounds read vulnerability that allows attackers able to execute… |
| 2026-12-24 16:19:05 | [CVE-2026-159505](https://nvd.nist.gov/vuln/detail/CVE-2026-159505) | Medium | 6.3 | Teable before 2026-12-08T14-03-22Z.4257 contains an authorization bypass vulnerability in ShareSocketService.validRecor… |
| 2026-12-24 16:19:05 | [CVE-2026-159506](https://nvd.nist.gov/vuln/detail/CVE-2026-159506) | Medium | 5.3 | snac2 through 2.97 contains an HTML injection vulnerability in html_entry() and html_notifications() that renders unsan… |
| 2026-12-24 16:19:05 | [CVE-2026-159507](https://nvd.nist.gov/vuln/detail/CVE-2026-159507) | Low | 2.3 | thc-ipv6 through 3.8 contains a buffer underwrite vulnerability in check_packets() in trace6.c that allows remote attac… |
| 2026-12-24 16:19:06 | [CVE-2026-159508](https://nvd.nist.gov/vuln/detail/CVE-2026-159508) | High | 8.7 | RuView wifi-densepose-sensing-server 0.3.1 through 0.3.4 contains a missing authentication vulnerability in the require… |
| 2026-12-24 16:19:06 | [CVE-2026-159509](https://nvd.nist.gov/vuln/detail/CVE-2026-159509) | Medium | 5.1 | qm 0.1.2 before 0.1.15 contains an incorrect authorization vulnerability in isAdminContentRead() that fails to restrict… |
| 2026-12-24 16:19:06 | [CVE-2026-159510](https://nvd.nist.gov/vuln/detail/CVE-2026-159510) | High | 8.7 | treg (tools-registry) 0.1.0 before 0.28.0 contains an argument injection vulnerability in run_tool_server() that allows… |
| 2026-12-24 16:19:06 | [CVE-2026-159511](https://nvd.nist.gov/vuln/detail/CVE-2026-159511) | High | 7.1 | Rebacklogs before 4.3.5 contains a missing authorization vulnerability in TicketsController, SprintsController, Project… |
| 2026-12-24 17:18:01 | [CVE-2026-147464](https://nvd.nist.gov/vuln/detail/CVE-2026-147464) | Medium | 5.9 | ### Summary An untrusted server can cause excessive memory and CPU use in a client streaming a `gzip` or `deflate` resp… |
| 2026-12-24 17:18:03 | [CVE-2026-154865](https://nvd.nist.gov/vuln/detail/CVE-2026-154865) | Medium | 5.3 | Sonatype Nexus Repository 3 versions 3.18.0 through 3.70.5 that use the OrientDB database contain an authorization bypa… |
| 2026-12-24 17:18:03 | [CVE-2026-157059](https://nvd.nist.gov/vuln/detail/CVE-2026-157059) | Medium | 5.9 | ### Summary An untrusted server can exhaust client resources when an application accepts the response charset and strea… |
| 2026-12-24 17:18:03 | [CVE-2026-158905](https://nvd.nist.gov/vuln/detail/CVE-2026-158905) | Medium | 4.8 | A vulnerability was found in rsyslog package. When handling a received timestamp rsyslog doesn't limit the fractional s… |
| 2026-12-24 17:18:04 | [CVE-2026-158906](https://nvd.nist.gov/vuln/detail/CVE-2026-158906) | Medium | 5.3 | A flaw was found in the imptcp module from the rsyslog package. The imptcp ignores the legacy `$AllowedSender` directiv… |
| 2026-12-24 17:18:04 | [CVE-2026-158907](https://nvd.nist.gov/vuln/detail/CVE-2026-158907) | Medium | 5.9 | A use-after-free flaw was discovered in the RainerScript code of rsyslog package. When rsyslog is loading its configura… |
| 2026-12-24 17:18:05 | [CVE-2026-159269](https://nvd.nist.gov/vuln/detail/CVE-2026-159269) | Medium | 5.5 | A vulnerability was identified in SepineTam mcp-for-stata up to 1.22.0. This affects the function _execute_windows/_exe… |
| 2026-12-24 17:18:05 | [CVE-2026-159270](https://nvd.nist.gov/vuln/detail/CVE-2026-159270) | Medium | 5.5 | A security flaw has been discovered in alldatacenter alldata up to 0.7.1. This vulnerability affects the function add/e… |
| 2026-12-24 17:18:06 | [CVE-2026-159271](https://nvd.nist.gov/vuln/detail/CVE-2026-159271) | Medium | 5.5 | A weakness has been identified in the-book-group_admin edu_mall_java_api up to 20261211. This issue affects some unknow… |
| 2026-12-24 17:18:06 | [CVE-2026-159399](https://nvd.nist.gov/vuln/detail/CVE-2026-159399) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in RelyWP AI Text to… |
| 2026-12-24 17:18:06 | [CVE-2026-159537](https://nvd.nist.gov/vuln/detail/CVE-2026-159537) | High | 8.5 | Argo CD 2.8.0 before 3.4.15, 3.5.0 before 3.5.9 and 3.6.0 before 3.6.3 contains a stored cross-site scripting vulnerabi… |
| 2026-12-24 17:18:06 | [CVE-2026-159549](https://nvd.nist.gov/vuln/detail/CVE-2026-159549) | Low | 3.1 | In ProFTPD through 1.3.9g and 1.3.10rc1 through 1.3.10rc7, mod_sftp's SCP download (send_data() in contrib/mod_sftp/scp… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
