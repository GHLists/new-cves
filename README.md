# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 23:18 UTC

New CVEs published between 2026-12-27 22:18 UTC and 2026-12-27 23:18 UTC.

[Full CSV](data/new-cves-2026-12-27T23-18-45-029206Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 22:18:58 | [CVE-2026-160315](https://nvd.nist.gov/vuln/detail/CVE-2026-160315) | Low | 2.1 | A weakness has been identified in SourceCodester Internet Cafe Management System 1.0. This affects the function post_fl… |
| 2026-12-27 22:19:00 | [CVE-2026-160316](https://nvd.nist.gov/vuln/detail/CVE-2026-160316) | Low | 2.1 | A security vulnerability has been detected in seerr-team seerr up to 3.5.2. This impacts an unknown function of the fil… |
| 2026-12-27 22:19:00 | [CVE-2026-160317](https://nvd.nist.gov/vuln/detail/CVE-2026-160317) | Critical | 10.0 | A vulnerability was detected in Tektronix Series DPO up to 2.24.4/2.26.13/2.28.19. Affected is an unknown function of t… |
| 2026-12-27 22:19:00 | [CVE-2026-160320](https://nvd.nist.gov/vuln/detail/CVE-2026-160320) | Critical | 9.3 | A flaw has been found in QiYou iYouInstaller 7.2.0.187. Affected by this vulnerability is the function sub_140001754 in… |
| 2026-12-27 22:19:01 | [CVE-2026-160593](https://nvd.nist.gov/vuln/detail/CVE-2026-160593) | Medium | 5.7 | Vim is an open source, command line text editor. Prior to 9.2.1610, the netrw plugin builds ftp/sftp/dav client scripts… |
| 2026-12-27 23:18:01 | [CVE-2026-144710](https://nvd.nist.gov/vuln/detail/CVE-2026-144710) | Medium | 6.0 | In OpenStack Glance before 5.8.1, glance_store's single-tenant Swift store driver mishandles the determination of endpo… |
| 2026-12-27 23:18:01 | [CVE-2026-145734](https://nvd.nist.gov/vuln/detail/CVE-2026-145734) | High | 7.5 | In HAProxy before 3.4.9, a reachable assertion in the HTTP/3 implementation of allows a remote, unauthenticated attacke… |
| 2026-12-27 23:18:01 | [CVE-2026-145740](https://nvd.nist.gov/vuln/detail/CVE-2026-145740) | Medium | 5.3 | In OpenStack Glance before 33.0.1, the image update API mishandles transfers. The JSON-PATCH "add" operation does not e… |
| 2026-12-27 23:18:01 | [CVE-2026-145756](https://nvd.nist.gov/vuln/detail/CVE-2026-145756) | High | 7.5 | HAProxy before 3.4.8, when a QUIC listener is configured, allows a remote unauthenticated attacker to cause a denial of… |
| 2026-12-27 23:18:02 | [CVE-2026-145758](https://nvd.nist.gov/vuln/detail/CVE-2026-145758) | High | 7.5 | HAProxy before 3.4.8 allows a remote unauthenticated attacker to cause a denial of service (process crash) by sending a… |
| 2026-12-27 23:18:02 | [CVE-2026-145759](https://nvd.nist.gov/vuln/detail/CVE-2026-145759) | High | 7.5 | HAProxy before 3.4.8 allows a remote unauthenticated attacker to cause a denial of service (process crash) by sending c… |
| 2026-12-27 23:18:02 | [CVE-2026-160321](https://nvd.nist.gov/vuln/detail/CVE-2026-160321) | Low | 2.1 | A vulnerability has been found in Easypanel up to 2.32.1. Affected by this issue is some unknown functionality of the f… |
| 2026-12-27 23:18:02 | [CVE-2026-160323](https://nvd.nist.gov/vuln/detail/CVE-2026-160323) | Low | 2.1 | A vulnerability was found in Easypanel up to 2.32.1. This affects an unknown part of the file backend.js of the compone… |
| 2026-12-27 23:18:03 | [CVE-2026-160324](https://nvd.nist.gov/vuln/detail/CVE-2026-160324) | Low | 2.1 | A vulnerability was determined in Easypanel up to 2.32.1. This vulnerability affects unknown code of the file backend.j… |
| 2026-12-27 23:18:03 | [CVE-2026-160325](https://nvd.nist.gov/vuln/detail/CVE-2026-160325) | High | 8.6 | A vulnerability was identified in Easypanel up to 2.32.0. This issue affects the function services.wordpress.activatePl… |
| 2026-12-27 23:18:03 | [CVE-2026-160641](https://nvd.nist.gov/vuln/detail/CVE-2026-160641) | Medium | 5.7 | Vim is an open source, command line text editor. Prior to 9.2.1611, the vimgoto plugin passes the import path from an :… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
