# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 19:18 UTC

New CVEs published between 2026-12-28 18:20 UTC and 2026-12-28 19:18 UTC.

[Full CSV](data/new-cves-2026-12-28T19-18-59-824665Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 19:18:42 | [CVE-2026-161188](https://nvd.nist.gov/vuln/detail/CVE-2026-161188) | High | 7.5 | Nginx UI is a web user interface for the Nginx web server. From 2.5.3 until 3.0.0, the authenticated /api/debug router… |
| 2026-12-28 19:18:42 | [CVE-2026-161190](https://nvd.nist.gov/vuln/detail/CVE-2026-161190) | High | 8.8 | python-arango is the official Python driver for ArangoDB. From 7.6.1 until 8.3.4, build_filter_conditions() in arango/u… |
| 2026-12-28 19:18:43 | [CVE-2026-161194](https://nvd.nist.gov/vuln/detail/CVE-2026-161194) | High | 7.7 | Cube is a semantic layer for building data applications. Prior to 1.4.4, 1.6.70, and 1.7.12 on their respective release… |
| 2026-12-28 19:18:43 | [CVE-2026-161195](https://nvd.nist.gov/vuln/detail/CVE-2026-161195) | Medium | 4.2 | sshd in OpenSSH before 10.7 uses LOCKED_PASSWD_PREFIX to conclude account locking only in /etc/shadow, not in /etc/pass… |
| 2026-12-28 19:18:43 | [CVE-2026-161196](https://nvd.nist.gov/vuln/detail/CVE-2026-161196) | High | 7.7 | Cube is a semantic layer for building data applications. Prior to 1.4.4, 1.6.70, and 1.7.12 on their respective release… |
| 2026-12-28 19:18:43 | [CVE-2026-161197](https://nvd.nist.gov/vuln/detail/CVE-2026-161197) | Medium | 4.2 | sshauthopt_merge in sshd in OpenSSH before 10.7 mishandles expiry in a configuration where only a secondary authorizati… |
| 2026-12-28 19:18:43 | [CVE-2026-161198](https://nvd.nist.gov/vuln/detail/CVE-2026-161198) | High | 7.7 | Cube is a semantic layer for building data applications. Prior to 1.4.4, 1.6.70, and 1.7.12 on their respective release… |
| 2026-12-28 19:18:44 | [CVE-2026-161199](https://nvd.nist.gov/vuln/detail/CVE-2026-161199) | Medium | 4.2 | sshd in OpenSSH before 10.7 may use stale state for a session because subsystem state can persist after subsystem execu… |
| 2026-12-28 19:18:44 | [CVE-2026-161200](https://nvd.nist.gov/vuln/detail/CVE-2026-161200) | Medium | 4.2 | sshd in OpenSSH before 10.7 does not drop privileges after a krb5_cc_destroy that destroys a forwarded Kerberos ticket… |
| 2026-12-28 19:18:44 | [CVE-2026-161201](https://nvd.nist.gov/vuln/detail/CVE-2026-161201) | High | 8.6 | SmallVec is a Rust vector optimization that stores a small number of items inline. In version 2.0.0-beta.5, From<Cow<'_… |
| 2026-12-28 19:18:44 | [CVE-2026-161202](https://nvd.nist.gov/vuln/detail/CVE-2026-161202) | Low | 3.7 | sshd in OpenSSH before 10.7 facilitates user enumeration because of mishandling of reverse DNS queries for a domain wit… |
| 2026-12-28 19:18:44 | [CVE-2026-161204](https://nvd.nist.gov/vuln/detail/CVE-2026-161204) | Medium | 4.2 | sshd in OpenSSH before 10.7, when host-based authentication is used, lacks a revocation check associated with known_hos… |
| 2026-12-28 19:18:44 | [CVE-2026-161206](https://nvd.nist.gov/vuln/detail/CVE-2026-161206) | Medium | 4.2 | sshd in OpenSSH before 10.7, when host-based authentication is used, lacks username/style consistency between the monit… |
| 2026-12-28 19:18:45 | [CVE-2026-161208](https://nvd.nist.gov/vuln/detail/CVE-2026-161208) | Low | 2.8 | sshd in OpenSSH before 10.7 can write bsdauth keyboard-interactive responses to a log file. A mitigating factor is that… |
| 2026-12-28 19:18:45 | [CVE-2026-161209](https://nvd.nist.gov/vuln/detail/CVE-2026-161209) | Low | 3.7 | sshd in OpenSSH before 10.7, when PAM is not used and the password database is bcrypt-only, offers a username timing or… |
| 2026-12-28 19:18:45 | [CVE-2026-161210](https://nvd.nist.gov/vuln/detail/CVE-2026-161210) | Low | 3.7 | sshd in OpenSSH before 10.7 offers a username-validity oracle via the PerSourcePenalties implementation. |
| 2026-12-28 19:18:45 | [CVE-2026-161212](https://nvd.nist.gov/vuln/detail/CVE-2026-161212) | Low | 3.1 | sshd in OpenSSH before 10.7 sets lower-than-expected penalties in a a certain situation where LoginGraceTime expires. |
| 2026-12-28 19:18:45 | [CVE-2026-161213](https://nvd.nist.gov/vuln/detail/CVE-2026-161213) | Low | 3.1 | sshd in OpenSSH before 10.7, when -i is used, mishandles the LoginGraceTime feature if the process is not a process gro… |
| 2026-12-28 19:18:45 | [CVE-2026-161214](https://nvd.nist.gov/vuln/detail/CVE-2026-161214) | Low | 3.1 | ssh in OpenSSH before 10.7 does not properly honor certain revocation and CheckHostIP directives in ssh_config. |
| 2026-12-28 19:18:46 | [CVE-2026-161215](https://nvd.nist.gov/vuln/detail/CVE-2026-161215) | Low | 3.1 | ssh in OpenSSH before 10.7 allows use of UpdateHostKeys to update a compound name,name known_hosts entry. |
| 2026-12-28 19:18:46 | [CVE-2026-161217](https://nvd.nist.gov/vuln/detail/CVE-2026-161217) | Low | 3.7 | ssh in OpenSSH before 10.7 mishandles SSHFP lookup when a key type lacks an SSHFP algorithm number. |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
