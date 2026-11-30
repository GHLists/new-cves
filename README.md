# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 00:21 UTC

New CVEs published between 2026-11-29 23:20 UTC and 2026-11-30 00:21 UTC.

[Full CSV](data/new-cves-2026-11-30T00-21-10-065143Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 00:17:57 | [CVE-2026-124290](https://nvd.nist.gov/vuln/detail/CVE-2026-124290) |  |  | Net::Server versions through 2.018 for Perl allow CPU exhaustion via a read_until loop that keeps reading after the cli… |
| 2026-11-30 00:17:57 | [CVE-2026-124291](https://nvd.nist.gov/vuln/detail/CVE-2026-124291) |  |  | Net::Server::Proto::SSL versions through 2.018 for Perl allow clients to hold server processes indefinitely via a TLS h… |
| 2026-11-30 00:17:57 | [CVE-2026-124292](https://nvd.nist.gov/vuln/detail/CVE-2026-124292) |  |  | Net::Server versions through 2.018 for Perl allow the run-as account to take ownership of any file via a symlink at the… |
| 2026-11-30 00:17:57 | [CVE-2026-124293](https://nvd.nist.gov/vuln/detail/CVE-2026-124293) |  |  | Net::Server::Thread versions through 2.018 for Perl start a handler thread for every connection regardless of max_serve… |
| 2026-11-30 00:17:58 | [CVE-2026-124295](https://nvd.nist.gov/vuln/detail/CVE-2026-124295) |  |  | Net::Server::PSGI versions through 2.018 for Perl allow one malformed request to kill a worker or stop a single-process… |
| 2026-11-30 00:17:58 | [CVE-2026-124296](https://nvd.nist.gov/vuln/detail/CVE-2026-124296) |  |  | Net::Server::HTTP versions through 2.018 for Perl allow a single request to abort a worker with out-of-memory via the c… |
| 2026-11-30 00:17:58 | [CVE-2026-124297](https://nvd.nist.gov/vuln/detail/CVE-2026-124297) |  |  | Net::Server::Proto::SSLEAY versions through 2.018 for Perl skip client certificate verification by silently ignoring th… |
| 2026-11-30 00:17:58 | [CVE-2026-124298](https://nvd.nist.gov/vuln/detail/CVE-2026-124298) |  |  | Net::Server versions through 2.018 for Perl keep root's group privileges after the privilege drop when user is set with… |
| 2026-11-30 00:17:58 | [CVE-2026-124299](https://nvd.nist.gov/vuln/detail/CVE-2026-124299) |  |  | Net::Server versions through 2.018 for Perl allow file access outside the chroot jail via relative paths when post_bind… |
| 2026-11-30 00:17:58 | [CVE-2026-124300](https://nvd.nist.gov/vuln/detail/CVE-2026-124300) |  |  | Net::Server::Thread versions through 2.018 for Perl terminate the whole server when a request timeout alarm fires in a… |
| 2026-11-30 00:17:58 | [CVE-2026-124301](https://nvd.nist.gov/vuln/detail/CVE-2026-124301) |  |  | Net::Server::HTTP versions through 2.018 for Perl allow process exhaustion via a forked child that returns to the accep… |
| 2026-11-30 00:17:58 | [CVE-2026-124302](https://nvd.nist.gov/vuln/detail/CVE-2026-124302) |  |  | Net::Server::Proto::SSLEAY versions through 2.018 for Perl free the TLS session twice when a client socket is closed a… |
| 2026-11-30 00:17:58 | [CVE-2026-124294](https://nvd.nist.gov/vuln/detail/CVE-2026-124294) |  |  | Net::Server versions through 2.018 for Perl admit unlisted clients when an allow rule contains top-level alternation, a… |
| 2026-11-30 00:17:59 | [CVE-2026-124303](https://nvd.nist.gov/vuln/detail/CVE-2026-124303) |  |  | Net::Server::Proto::SSLEAY versions through 2.018 for Perl allow a remote client to kill the server process by ending a… |
| 2026-11-30 00:17:59 | [CVE-2026-124304](https://nvd.nist.gov/vuln/detail/CVE-2026-124304) |  |  | Net::Server::Proto::SSLEAY versions through 2.018 for Perl allow a remote client to hold a server process at full CPU b… |
| 2026-11-30 00:17:59 | [CVE-2026-124305](https://nvd.nist.gov/vuln/detail/CVE-2026-124305) |  |  | Net::Server::PreFork versions through 2.018 for Perl let local users stop the server accepting connections by locking a… |
| 2026-11-30 00:17:59 | [CVE-2026-124306](https://nvd.nist.gov/vuln/detail/CVE-2026-124306) |  |  | Net::Server::HTTP versions through 2.018 for Perl allow a remote client to reach an app handler that a reverse proxy bl… |
| 2026-11-30 00:17:59 | [CVE-2026-132784](https://nvd.nist.gov/vuln/detail/CVE-2026-132784) | High | 7.6 | Improper Certificate Validation (CWE-295) and Improper Authentication (CWE-287) in server TLS session resumption (Serve… |
| 2026-11-30 00:17:59 | [CVE-2026-135843](https://nvd.nist.gov/vuln/detail/CVE-2026-135843) |  |  | Net::Server::PSGI versions through 2.018 for Perl allow a client that stops reading a response to hold a server process… |
| 2026-11-30 00:17:59 | [CVE-2026-138333](https://nvd.nist.gov/vuln/detail/CVE-2026-138333) | Low | 2.1 | A security vulnerability has been detected in dailydotdev daily up to d8fc89d978eb4a454992349adafa283700c52e31. This af… |
| 2026-11-30 00:17:59 | [CVE-2026-138334](https://nvd.nist.gov/vuln/detail/CVE-2026-138334) | Low | 2.1 | A vulnerability was detected in zellij-org zellij up to 0.45.1. This impacts the function delete_dead_session/delete_de… |
| 2026-11-30 00:18:00 | [CVE-2026-138335](https://nvd.nist.gov/vuln/detail/CVE-2026-138335) | Medium | 5.5 | A flaw has been found in cshum imagor up to 1.9.12. Affected is the function Path of the file storage/filestorage/files… |
| 2026-11-30 00:18:00 | [CVE-2026-138336](https://nvd.nist.gov/vuln/detail/CVE-2026-138336) | Medium | 5.5 | A vulnerability has been found in xxyopen/201206030 novel up to 3.5.0. Affected by this vulnerability is the function u… |
| 2026-11-30 00:18:00 | [CVE-2026-138546](https://nvd.nist.gov/vuln/detail/CVE-2026-138546) | High | 7.0 | In NTFS-3G before 2026.11.23, a heap-based buffer over-read exists in ntfs_ea_check_wsldev() in libntfs-3g/ea.c. A craf… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
