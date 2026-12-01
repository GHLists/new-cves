# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 17:20 UTC

New CVEs published between 2026-12-01 16:20 UTC and 2026-12-01 17:20 UTC.

[Full CSV](data/new-cves-2026-12-01T17-20-03-300787Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 17:17:20 | [CVE-2026-120665](https://nvd.nist.gov/vuln/detail/CVE-2026-120665) |  |  | Issue summary: A TLS client using Encrypted Client Hello (ECH) can be made to accept a certificate for a domain chosen… |
| 2026-12-01 17:17:20 | [CVE-2026-120666](https://nvd.nist.gov/vuln/detail/CVE-2026-120666) |  |  | Issue summary: An application that passes additional authenticated data to EVP_EncryptUpdate() or EVP_DecryptUpdate() a… |
| 2026-12-01 17:17:20 | [CVE-2026-120667](https://nvd.nist.gov/vuln/detail/CVE-2026-120667) | High | 7.5 | Issue summary: An application that parses a maliciously crafted DER CRL, certificate or CSR from a buffer larger than 4… |
| 2026-12-01 17:17:22 | [CVE-2026-123780](https://nvd.nist.gov/vuln/detail/CVE-2026-123780) | High | 7.5 | Issue summary: A peer that can make an OpenSSL TLS or DTLS server process repeated ClientHellos on the same connection,… |
| 2026-12-01 17:17:23 | [CVE-2026-124953](https://nvd.nist.gov/vuln/detail/CVE-2026-124953) | Medium | 6.0 | Logitech Rally Bar/Rally Bar Mini/RoomMate/Rally Bar Huddle and Tap IP contain a vulnerability in mutual-TLS (mTLS) cer… |
| 2026-12-01 17:17:23 | [CVE-2026-124954](https://nvd.nist.gov/vuln/detail/CVE-2026-124954) | Medium | 5.2 | Logitech Rally Bar/Rally Bar Mini/RoomMate/Rally Bar Huddle and Tap IP allow the web configuration password to be chang… |
| 2026-12-01 17:17:23 | [CVE-2026-124955](https://nvd.nist.gov/vuln/detail/CVE-2026-124955) | Medium | 5.2 | Logitech Rally Bar/Rally Bar Mini/RoomMate/Rally Bar Huddle and Tap IP use a predictable BLE pairing PIN derived from i… |
| 2026-12-01 17:17:23 | [CVE-2026-124956](https://nvd.nist.gov/vuln/detail/CVE-2026-124956) | Medium | 5.2 | Logitech Rally Bar/Rally Bar Mini/RoomMate/Rally Bar Huddle and Tap IP do not properly validate configuration settings… |
| 2026-12-01 17:17:26 | [CVE-2026-133347](https://nvd.nist.gov/vuln/detail/CVE-2026-133347) | Critical | 9.4 | Joomla! Core - [20261201] - Core - PHP object injection through file cache guard handling in Joomla 1.5.0-5.4.11, 6.0.0… |
| 2026-12-01 17:17:30 | [CVE-2026-135129](https://nvd.nist.gov/vuln/detail/CVE-2026-135129) | Medium | 6.0 | Exposure of sensitive information to an unauthorized actor in the apoc.vectordb.<vendor>.* procedures in Neo4j APOC Ext… |
| 2026-12-01 17:17:30 | [CVE-2026-135130](https://nvd.nist.gov/vuln/detail/CVE-2026-135130) | High | 7.1 | Insufficiently protected credentials in the apoc.ml.* procedures in Neo4j APOC Extended before 5.26.5 and 2026.01.0 bef… |
| 2026-12-01 17:17:30 | [CVE-2026-135495](https://nvd.nist.gov/vuln/detail/CVE-2026-135495) | Medium | 6.9 | Photo Gallery by Ays plugin for WordPress before 6.9.4 contains a missing authorization vulnerability in the ays_gpg_au… |
| 2026-12-01 17:17:34 | [CVE-2026-137944](https://nvd.nist.gov/vuln/detail/CVE-2026-137944) | Medium | 4.3 | A flaw was found in the Keycloak Operator. The operator copies proxy environment variables from its own environment int… |
| 2026-12-01 17:17:35 | [CVE-2026-140118](https://nvd.nist.gov/vuln/detail/CVE-2026-140118) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on POSIX hosts, asynchronous extraction of… |
| 2026-12-01 17:17:35 | [CVE-2026-140119](https://nvd.nist.gov/vuln/detail/CVE-2026-140119) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, asynchronous Unpack e… |
| 2026-12-01 17:17:35 | [CVE-2026-140229](https://nvd.nist.gov/vuln/detail/CVE-2026-140229) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, when node-tar processes compressed attacker… |
| 2026-12-01 17:17:35 | [CVE-2026-140230](https://nvd.nist.gov/vuln/detail/CVE-2026-140230) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, extraction of a crafted archive with a shal… |
| 2026-12-01 17:17:35 | [CVE-2026-140231](https://nvd.nist.gov/vuln/detail/CVE-2026-140231) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, decompression within the ratio limit is buf… |
| 2026-12-01 17:17:35 | [CVE-2026-140232](https://nvd.nist.gov/vuln/detail/CVE-2026-140232) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. From 7.5.17 until 8.0.0, during asynchronous extraction, st… |
| 2026-12-01 17:17:36 | [CVE-2026-140233](https://nvd.nist.gov/vuln/detail/CVE-2026-140233) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, an application that repacks attack… |
| 2026-12-01 17:17:38 | [CVE-2026-141362](https://nvd.nist.gov/vuln/detail/CVE-2026-141362) | Medium | 5.3 | Improperly Controlled Modification of Dynamically-Determined Object Attributes (CWE-915) in CourseWriteSerializer (back… |
| 2026-12-01 17:17:39 | [CVE-2026-141372](https://nvd.nist.gov/vuln/detail/CVE-2026-141372) | Medium | 5.3 | Improper Enforcement of a Single, Unique Action (CWE-837) in the leaderboard award paths of The Hackers Labs Academy al… |
| 2026-12-01 17:17:39 | [CVE-2026-15268](https://nvd.nist.gov/vuln/detail/CVE-2026-15268) | High | 7.8 | A flaw was found in libvirt. An unprivileged local user with access to a read-only socket can execute arbitrary command… |
| 2026-12-01 17:17:42 | [CVE-2026-67190](https://nvd.nist.gov/vuln/detail/CVE-2026-67190) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-01 17:17:42 | [CVE-2026-67280](https://nvd.nist.gov/vuln/detail/CVE-2026-67280) | Medium | 6.0 | The RouterOS outbound SSH client in "/system ssh" and "/system ssh-exec" accepts unrelated cryptographically valid serv… |
| 2026-12-01 17:17:42 | [CVE-2026-67603](https://nvd.nist.gov/vuln/detail/CVE-2026-67603) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-01 17:17:42 | [CVE-2026-67604](https://nvd.nist.gov/vuln/detail/CVE-2026-67604) | Medium | 5.3 | RISE Ultimate Project Manager & CRM before 4.2 contains an incorrect authorization vulnerability in client contact perm… |
| 2026-12-01 17:17:42 | [CVE-2026-67605](https://nvd.nist.gov/vuln/detail/CVE-2026-67605) | Medium | 4.8 | RISE Ultimate Project Manager & CRM before 4.2 contains a stored cross-site scripting vulnerability in the invoice item… |
| 2026-12-01 17:17:42 | [CVE-2026-67606](https://nvd.nist.gov/vuln/detail/CVE-2026-67606) | Medium | 4.8 | RISE Ultimate Project Manager & CRM before 4.2 contains a stored cross-site scripting vulnerability in the ticket autom… |
| 2026-12-01 17:17:44 | [CVE-2026-85464](https://nvd.nist.gov/vuln/detail/CVE-2026-85464) | High | 7.6 | A flaw was found in quay-operator. During an upgrade path, the Clair Postgres database is configured with hardcoded 'po… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
