# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 19:21 UTC

New CVEs published between 2026-12-03 18:19 UTC and 2026-12-03 19:21 UTC.

[Full CSV](data/new-cves-2026-12-03T19-21-25-51008Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 19:17:12 | [CVE-2026-101128](https://nvd.nist.gov/vuln/detail/CVE-2026-101128) | Medium | 6.5 | IBM Financial Transaction Manager for SWIFT Services 3.2.4.0 through 3.2.4.17 may allow an authenticated user to bypass… |
| 2026-12-03 19:17:13 | [CVE-2026-105479](https://nvd.nist.gov/vuln/detail/CVE-2026-105479) | Critical | 9.3 | A vulnerability in the Veeam Updater component of Veeam Backup & Replication on Linux-based backup servers and the Veea… |
| 2026-12-03 19:17:14 | [CVE-2026-107664](https://nvd.nist.gov/vuln/detail/CVE-2026-107664) | High | 8.5 | A vulnerability allowing a low-privileged local user to read arbitrary files accessible to the Veeam ONE Agent Service… |
| 2026-12-03 19:17:14 | [CVE-2026-107665](https://nvd.nist.gov/vuln/detail/CVE-2026-107665) | High | 8.5 | A vulnerability allowing a low-privileged local user to delete and replace protected Veeam ONE configuration files, whi… |
| 2026-12-03 19:17:14 | [CVE-2026-107666](https://nvd.nist.gov/vuln/detail/CVE-2026-107666) | High | 8.5 | A vulnerability allowing a low-privileged local user to write arbitrary files with the privileges of the Veeam ONE serv… |
| 2026-12-03 19:17:14 | [CVE-2026-107667](https://nvd.nist.gov/vuln/detail/CVE-2026-107667) | High | 8.5 | A vulnerability allowing a low-privileged local user to execute arbitrary code with the privileges of the Veeam ONE Ana… |
| 2026-12-03 19:17:15 | [CVE-2026-107668](https://nvd.nist.gov/vuln/detail/CVE-2026-107668) | Critical | 9.3 | A vulnerability allowing a low-privileged local user to write arbitrary files on the Veeam ONE server with the privileg… |
| 2026-12-03 19:17:15 | [CVE-2026-107669](https://nvd.nist.gov/vuln/detail/CVE-2026-107669) | High | 8.5 | A vulnerability allowing a low-privileged local user to execute arbitrary code with the privileges of the Veeam ONE ser… |
| 2026-12-03 19:17:15 | [CVE-2026-107670](https://nvd.nist.gov/vuln/detail/CVE-2026-107670) | Critical | 9.3 | A vulnerability allowing a low-privileged local user to execute arbitrary commands with the privileges of the Veeam ONE… |
| 2026-12-03 19:17:15 | [CVE-2026-108137](https://nvd.nist.gov/vuln/detail/CVE-2026-108137) | High | 8.5 | A vulnerability allowing a low-privileged local user to execute arbitrary code with the privileges of the Veeam ONE Ana… |
| 2026-12-03 19:17:15 | [CVE-2026-108138](https://nvd.nist.gov/vuln/detail/CVE-2026-108138) | Medium | 5.1 | A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Administrator role to determ… |
| 2026-12-03 19:17:15 | [CVE-2026-108139](https://nvd.nist.gov/vuln/detail/CVE-2026-108139) | Medium | 6.9 | A vulnerability in Veeam Backup & Replication allows an unauthenticated remote attacker to have untrusted data deserial… |
| 2026-12-03 19:17:15 | [CVE-2026-108143](https://nvd.nist.gov/vuln/detail/CVE-2026-108143) | High | 7.7 | A vulnerability in the identity service of Veeam Backup & Replication allows an attacker who controls a managed backup… |
| 2026-12-03 19:17:15 | [CVE-2026-108144](https://nvd.nist.gov/vuln/detail/CVE-2026-108144) | Critical | 9.5 | A vulnerability in Veeam Backup & Replication allows an unauthenticated remote attacker to obtain Backup Administrator… |
| 2026-12-03 19:17:16 | [CVE-2026-108145](https://nvd.nist.gov/vuln/detail/CVE-2026-108145) | Critical | 9.4 | A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Operator role to execute arb… |
| 2026-12-03 19:17:16 | [CVE-2026-108146](https://nvd.nist.gov/vuln/detail/CVE-2026-108146) | High | 8.5 | A vulnerability in Veeam Backup & Replication allows an authenticated user with a low-privileged role, such as Backup O… |
| 2026-12-03 19:17:16 | [CVE-2026-108556](https://nvd.nist.gov/vuln/detail/CVE-2026-108556) | High | 7.1 | A vulnerability in the Veeam Software Appliance allows a local attacker who can execute code as the Veeam Backup & Repl… |
| 2026-12-03 19:17:16 | [CVE-2026-108557](https://nvd.nist.gov/vuln/detail/CVE-2026-108557) | High | 8.6 | A vulnerability in the Mount Service of Veeam Backup & Replication allows an authenticated user with any role, includin… |
| 2026-12-03 19:17:16 | [CVE-2026-115842](https://nvd.nist.gov/vuln/detail/CVE-2026-115842) | Medium | 5.3 | Missing authorization in the push-mode instance migration functionality of Canonical LXD 5.0 through 6.10.2 allows an a… |
| 2026-12-03 19:17:17 | [CVE-2026-124158](https://nvd.nist.gov/vuln/detail/CVE-2026-124158) | High | 8.8 | IBM i 7.3, 7.4, 7.5, and 7.6 could allow an authenticated user to gain elevated privileges due to an unqualified librar… |
| 2026-12-03 19:17:18 | [CVE-2026-126832](https://nvd.nist.gov/vuln/detail/CVE-2026-126832) | Low | 1.2 | Improper Access Control vulnerability in LIFENET Care app. LIFENET Care app for Android allows Accessing Functionality… |
| 2026-12-03 19:17:18 | [CVE-2026-126833](https://nvd.nist.gov/vuln/detail/CVE-2026-126833) | Low | 1.2 | Improper Access Control vulnerability in LIFENET Care app for Android allows Accessing Functionality Not Properly Const… |
| 2026-12-03 19:17:18 | [CVE-2026-126834](https://nvd.nist.gov/vuln/detail/CVE-2026-126834) | Low | 1.2 | Incorrect default permissions vulnerability in LIFENET Care app. LIFENET Care app for Android allows Accessing Function… |
| 2026-12-03 19:17:20 | [CVE-2026-132634](https://nvd.nist.gov/vuln/detail/CVE-2026-132634) | Medium | 6.0 | Sysbox-fs remount authorization could be bypassed by spoofing the mount(2) filesystem-type argument, incorrectly exempt… |
| 2026-12-03 19:17:23 | [CVE-2026-135363](https://nvd.nist.gov/vuln/detail/CVE-2026-135363) | Medium | 6.1 | Missing authorization in the instance creation API of Canonical LXD before 5.21.11 and 6.10.3 allows an authenticated a… |
| 2026-12-03 19:17:25 | [CVE-2026-138002](https://nvd.nist.gov/vuln/detail/CVE-2026-138002) | High | 7.1 | Sysbox special-volume synchronization did not sufficiently confine image-controlled paths or resolve symlinks within th… |
| 2026-12-03 19:17:26 | [CVE-2026-141355](https://nvd.nist.gov/vuln/detail/CVE-2026-141355) | Medium | 5.6 | Incorrect calculation in the TPM device handling of Canonical LXD before 5.0.13, 5.21.11, and 6.10.3 allows an attacker… |
| 2026-12-03 19:17:29 | [CVE-2026-143861](https://nvd.nist.gov/vuln/detail/CVE-2026-143861) | Medium | 5.5 | A vulnerability has been found in Deloitte Digital-T-Suite Enterprise Tax Platform up to 20261025. Affected by this vul… |
| 2026-12-03 19:17:29 | [CVE-2026-143862](https://nvd.nist.gov/vuln/detail/CVE-2026-143862) | Medium | 5.5 | A vulnerability was found in ProFTPD up to 1.3.10rc5. Affected by this issue is the function auth_user of the file modu… |
| 2026-12-03 19:17:30 | [CVE-2026-143864](https://nvd.nist.gov/vuln/detail/CVE-2026-143864) | Low | 2.1 | A vulnerability was identified in InfiniFlow RAGFlow up to 1.0.0. This vulnerability affects the function ResolveTempla… |
| 2026-12-03 19:17:30 | [CVE-2026-143865](https://nvd.nist.gov/vuln/detail/CVE-2026-143865) | Medium | 5.5 | A security flaw has been discovered in YangZxi RBAC-Admin up to 220b319356d7b2accd2a7ee3bf7b6c01db2788fc. This issue af… |
| 2026-12-03 19:17:31 | [CVE-2026-144333](https://nvd.nist.gov/vuln/detail/CVE-2026-144333) | Low | 3.3 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, if another local account can write to a Strict… |
| 2026-12-03 19:17:31 | [CVE-2026-144334](https://nvd.nist.gov/vuln/detail/CVE-2026-144334) | Medium | 4.7 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on Windows, a local account allowed to create… |
| 2026-12-03 19:17:31 | [CVE-2026-144335](https://nvd.nist.gov/vuln/detail/CVE-2026-144335) | Medium | 4.7 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on POSIX, an AsyncReadWriteLock constructor fa… |
| 2026-12-03 19:17:31 | [CVE-2026-144336](https://nvd.nist.gov/vuln/detail/CVE-2026-144336) | Low | 3.3 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, if another local account can create or modify… |
| 2026-12-03 19:17:31 | [CVE-2026-144338](https://nvd.nist.gov/vuln/detail/CVE-2026-144338) | Low | 3.3 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on POSIX, another account with write access to… |
| 2026-12-03 19:17:31 | [CVE-2026-144339](https://nvd.nist.gov/vuln/detail/CVE-2026-144339) | Low | 2.5 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on Windows, a local account with read access t… |
| 2026-12-03 19:17:32 | [CVE-2026-144340](https://nvd.nist.gov/vuln/detail/CVE-2026-144340) | Medium | 4.7 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, concurrent AsyncSoftReadWriteLock waits could… |
| 2026-12-03 19:17:32 | [CVE-2026-144341](https://nvd.nist.gov/vuln/detail/CVE-2026-144341) | Low | 2.5 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on Windows, another local account with read ac… |
| 2026-12-03 19:17:32 | [CVE-2026-144342](https://nvd.nist.gov/vuln/detail/CVE-2026-144342) | Low | 2.5 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on Windows, a local account with read access t… |
| 2026-12-03 19:17:32 | [CVE-2026-144349](https://nvd.nist.gov/vuln/detail/CVE-2026-144349) | Medium | 4.4 | filelock is a platform-independent file lock for Python. From 4.2.1 until 4.3.0, on POSIX, ReadWriteLock can remove emp… |
| 2026-12-03 19:17:32 | [CVE-2026-144350](https://nvd.nist.gov/vuln/detail/CVE-2026-144350) | Low | 3.6 | filelock is a platform-independent file lock for Python. From 4.2.1 until 4.3.0, on POSIX filesystems with atomic name… |
| 2026-12-03 19:17:32 | [CVE-2026-144351](https://nvd.nist.gov/vuln/detail/CVE-2026-144351) | Low | 3.6 | filelock is a platform-independent file lock for Python. From 4.2.1 until 4.3.0, during stale-marker recovery, SoftFile… |
| 2026-12-03 19:17:33 | [CVE-2026-144352](https://nvd.nist.gov/vuln/detail/CVE-2026-144352) | Low | 3.6 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, two ReadWriteLock callers can both acquire a w… |
| 2026-12-03 19:17:33 | [CVE-2026-144353](https://nvd.nist.gov/vuln/detail/CVE-2026-144353) | Low | 3.3 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, a ReadWriteLock database can retain an untrust… |
| 2026-12-03 19:17:33 | [CVE-2026-144381](https://nvd.nist.gov/vuln/detail/CVE-2026-144381) | Low | 3.6 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, in a group-writable directory without the stic… |
| 2026-12-03 19:17:33 | [CVE-2026-144382](https://nvd.nist.gov/vuln/detail/CVE-2026-144382) | Low | 3.6 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, a Linux user namespace can report the same ove… |
| 2026-12-03 19:17:33 | [CVE-2026-144383](https://nvd.nist.gov/vuln/detail/CVE-2026-144383) | Low | 3.6 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, an async lock can lose mutual exclusion after… |
| 2026-12-03 19:17:34 | [CVE-2026-144384](https://nvd.nist.gov/vuln/detail/CVE-2026-144384) | Low | 2.5 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on Linux, a soft lock can mistake a live holde… |
| 2026-12-03 19:17:34 | [CVE-2026-144385](https://nvd.nist.gov/vuln/detail/CVE-2026-144385) | Low | 3.6 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, two ReadWriteLock callers can both enter write… |
| 2026-12-03 19:17:34 | [CVE-2026-144386](https://nvd.nist.gov/vuln/detail/CVE-2026-144386) | Low | 2.5 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, a SoftReadWriteLock heartbeat can overwrite th… |
| 2026-12-03 19:17:34 | [CVE-2026-144387](https://nvd.nist.gov/vuln/detail/CVE-2026-144387) | Low | 3.3 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, an account with write access to a SoftReadWrit… |
| 2026-12-03 19:17:34 | [CVE-2026-144388](https://nvd.nist.gov/vuln/detail/CVE-2026-144388) | Low | 2.5 | filelock is a platform-independent file lock for Python. Prior to 4.3.0, on Unix, temporary-directory exhaustion during… |
| 2026-12-03 19:17:35 | [CVE-2026-87903](https://nvd.nist.gov/vuln/detail/CVE-2026-87903) | High | 7.5 | A vulnerability in Veeam Backup & Replication allows an authenticated user with the Restore Operator role to execute ar… |
| 2026-12-03 19:17:35 | [CVE-2026-87904](https://nvd.nist.gov/vuln/detail/CVE-2026-87904) | Critical | 9.4 | A missing authorization check in the SSH file transfer interface of Veeam Backup & Replication allows an authenticated… |
| 2026-12-03 19:17:35 | [CVE-2026-87905](https://nvd.nist.gov/vuln/detail/CVE-2026-87905) | High | 8.5 | A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to coerce the ba… |
| 2026-12-03 19:17:36 | [CVE-2026-87906](https://nvd.nist.gov/vuln/detail/CVE-2026-87906) | Medium | 5.3 | A vulnerability in Veeam Agent for Mac allows a local non-root user who is a member of the veeam group to read and modi… |
| 2026-12-03 19:17:36 | [CVE-2026-93020](https://nvd.nist.gov/vuln/detail/CVE-2026-93020) | Medium | 5.1 | A vulnerability in the SMTP settings validation feature of Veeam Backup Enterprise Manager allows an authenticated Ente… |
| 2026-12-03 19:17:36 | [CVE-2026-93021](https://nvd.nist.gov/vuln/detail/CVE-2026-93021) | Medium | 5.3 | A vulnerability in Veeam Agent for Linux allows a local non-root user who is a member of the veeam group to read and mo… |
| 2026-12-03 19:17:36 | [CVE-2026-93022](https://nvd.nist.gov/vuln/detail/CVE-2026-93022) | High | 7.1 | A vulnerability in Veeam Backup & Replication allows an authenticated low-privileged user, such as a user with the Back… |
| 2026-12-03 19:17:36 | [CVE-2026-93023](https://nvd.nist.gov/vuln/detail/CVE-2026-93023) | High | 8.2 | A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Operator role to make the ba… |
| 2026-12-03 19:17:38 | [CVE-2026-93025](https://nvd.nist.gov/vuln/detail/CVE-2026-93025) | Critical | 9.4 | A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to enumerate sto… |
| 2026-12-03 19:17:38 | [CVE-2026-93027](https://nvd.nist.gov/vuln/detail/CVE-2026-93027) | Critical | 9.4 | A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to cause a store… |
| 2026-12-03 19:17:38 | [CVE-2026-93028](https://nvd.nist.gov/vuln/detail/CVE-2026-93028) | High | 7.1 | A vulnerability in Veeam Backup Enterprise Manager allows an authenticated low-privileged Enterprise Manager user to do… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
