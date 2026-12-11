# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 04:21 UTC

New CVEs published between 2026-12-11 03:19 UTC and 2026-12-11 04:21 UTC.

[Full CSV](data/new-cves-2026-12-11T04-21-45-197852Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 03:20:19 | [CVE-2026-103959](https://nvd.nist.gov/vuln/detail/CVE-2026-103959) | Medium | 6.4 | The WCFM Marketplace – Multivendor Marketplace for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site… |
| 2026-12-11 03:20:20 | [CVE-2026-120992](https://nvd.nist.gov/vuln/detail/CVE-2026-120992) | High | 8.2 | An unrestricted file upload vulnerability exists that could allow an authenticated user to upload arbitrary files to th… |
| 2026-12-11 03:20:20 | [CVE-2026-123004](https://nvd.nist.gov/vuln/detail/CVE-2026-123004) | Critical | 9.4 | A path traversal vulnerability exists in the profile import functionality that could allow an authenticated administrat… |
| 2026-12-11 03:20:20 | [CVE-2026-123885](https://nvd.nist.gov/vuln/detail/CVE-2026-123885) | High | 7.8 | Starting Spring Boot applications in Spring Tools with live information mode enabled makes the running application vuln… |
| 2026-12-11 03:20:21 | [CVE-2026-129747](https://nvd.nist.gov/vuln/detail/CVE-2026-129747) | Critical | 9.3 | The database account is an administrator account with an empty password. An attacker who can reach the port can connect… |
| 2026-12-11 03:20:21 | [CVE-2026-134908](https://nvd.nist.gov/vuln/detail/CVE-2026-134908) | High | 8.7 | The database server has a management password built into the software, the same on every install. An attacker who can r… |
| 2026-12-11 03:20:22 | [CVE-2026-142466](https://nvd.nist.gov/vuln/detail/CVE-2026-142466) | Medium | 6.9 | When S2OPC runs as a Discovery Server, RegisterServer2 is accepted on SecurityPolicy None channels, and the ServerUri i… |
| 2026-12-11 03:20:23 | [CVE-2026-149757](https://nvd.nist.gov/vuln/detail/CVE-2026-149757) | Medium | 5.5 | An out-of-bounds read flaw was found in sssd. A local user can send a PAM request containing a zero-length string item… |
| 2026-12-11 03:20:23 | [CVE-2026-149758](https://nvd.nist.gov/vuln/detail/CVE-2026-149758) | Low | 3.3 | An unbounded memory growth flaw was found in sssd. A local user can trigger permanent allocation of enumeration-context… |
| 2026-12-11 03:20:23 | [CVE-2026-149759](https://nvd.nist.gov/vuln/detail/CVE-2026-149759) | High | 7.0 | A flaw was found in the DVI backend of Evince. When decoding packed glyphs from a PK font, attacker-controlled run coun… |
| 2026-12-11 03:20:25 | [CVE-2026-150016](https://nvd.nist.gov/vuln/detail/CVE-2026-150016) | High | 7.1 | Teleport 17.2.0 before 19.0.0 buffers git push data without a size limit when auditing git commands sent through its Gi… |
| 2026-12-11 03:20:25 | [CVE-2026-150017](https://nvd.nist.gov/vuln/detail/CVE-2026-150017) | Medium | 5.9 | Teleport 15.0.0 before 19.0.0 does not enforce admin action MFA when GitHub, OIDC and SAML auth connectors are read wit… |
| 2026-12-11 03:20:25 | [CVE-2026-150024](https://nvd.nist.gov/vuln/detail/CVE-2026-150024) | Low | 2.4 | Teleport 17.5.0 and later, including 19.0.2 and 18.11.14, keeps the hardware key agent's Unix socket and certificate in… |
| 2026-12-11 03:20:25 | [CVE-2026-150025](https://nvd.nist.gov/vuln/detail/CVE-2026-150025) | High | 7.1 | Teleport 15.0.0 and later, including 19.0.2 and 18.11.14, does not bound the size of Teleport Desktop Protocol (TDP) me… |
| 2026-12-11 03:20:26 | [CVE-2026-150026](https://nvd.nist.gov/vuln/detail/CVE-2026-150026) | High | 7.1 | Teleport 9.0.0 and later, including 19.0.2 and 18.11.14, reads WebSocket messages without a size limit when a user join… |
| 2026-12-11 03:20:26 | [CVE-2026-150030](https://nvd.nist.gov/vuln/detail/CVE-2026-150030) | High | 7.6 | Postiz lets members approve OAuth applications, such as automation tools and MCP clients, which then act on the organiz… |
| 2026-12-11 03:20:26 | [CVE-2026-150031](https://nvd.nist.gov/vuln/detail/CVE-2026-150031) | Medium | 5.4 | Postiz checks the content of directly uploaded media to make sure it is an image or a video. Media that Postiz download… |
| 2026-12-11 03:20:26 | [CVE-2026-150032](https://nvd.nist.gov/vuln/detail/CVE-2026-150032) | Medium | 4.3 | Postiz can import media from connected third-party services into the media library. The service answers with the addres… |
| 2026-12-11 03:20:26 | [CVE-2026-150033](https://nvd.nist.gov/vuln/detail/CVE-2026-150033) | Medium | 4.3 | Postiz offers Auto Post, which publishes new items of an RSS feed automatically, on some subscription plans only. The w… |
| 2026-12-11 03:20:27 | [CVE-2026-18913](https://nvd.nist.gov/vuln/detail/CVE-2026-18913) |  |  | Software installed and run as a non-privileged user may conduct improper GPU system calls through the kernel module int… |
| 2026-12-11 03:20:27 | [CVE-2026-57591](https://nvd.nist.gov/vuln/detail/CVE-2026-57591) | Critical | 9.1 | There is a Command Injection Vulnerability in the ISAPI protocol of some HikCentral Professional versions. Due to insuf… |
| 2026-12-11 03:20:27 | [CVE-2026-57592](https://nvd.nist.gov/vuln/detail/CVE-2026-57592) | Critical | 9.1 | There is an Access Control Vulnerability in some HikCentral Professional versions. An unauthenticated user could exploi… |
| 2026-12-11 03:20:27 | [CVE-2026-57593](https://nvd.nist.gov/vuln/detail/CVE-2026-57593) | Critical | 9.0 | There is a Command Injection Vulnerability in the backup function of some HikCentral Professional versions. Due to insu… |
| 2026-12-11 03:20:27 | [CVE-2026-57594](https://nvd.nist.gov/vuln/detail/CVE-2026-57594) | Medium | 6.4 | There is a Local Privilege Escalation Vulnerability in some HikCentral Professional versions. An attacker who logs into… |
| 2026-12-11 03:20:27 | [CVE-2026-78700](https://nvd.nist.gov/vuln/detail/CVE-2026-78700) | Medium | 6.5 | The eSCL interface in affected Toshiba e-STUDIO multifunction printers does not require authentication when the product… |
| 2026-12-11 04:17:46 | [CVE-2026-104481](https://nvd.nist.gov/vuln/detail/CVE-2026-104481) |  |  | A web page that contains unusual GPU shader code is loaded into the GPU compiler process and can trigger an write on us… |
| 2026-12-11 04:17:46 | [CVE-2026-115945](https://nvd.nist.gov/vuln/detail/CVE-2026-115945) | High | 8.5 | An OS command injection vulnerability in the Archer AX73 speed-test functionality allows an adjacent authenticated atta… |
| 2026-12-11 04:17:46 | [CVE-2026-84102](https://nvd.nist.gov/vuln/detail/CVE-2026-84102) |  |  | Software installed and run as a non-privileged user may conduct improper GPU system calls to cause GPU page table memor… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
