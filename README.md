# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-27 21:18 UTC

New CVEs published between 2026-12-27 20:18 UTC and 2026-12-27 21:18 UTC.

[Full CSV](data/new-cves-2026-12-27T21-18-37-333827Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-27 20:19:35 | [CVE-2026-113878](https://nvd.nist.gov/vuln/detail/CVE-2026-113878) | High | 8.1 | Missing critical step in gssapi-with-mic SSH authentication in sshd-core in Apache MINA SSHD, versions 0.6.0 to 2.20.1… |
| 2026-12-27 20:19:36 | [CVE-2026-120321](https://nvd.nist.gov/vuln/detail/CVE-2026-120321) | Medium | 6.5 | File handle leak on an error path in component sshd-sftp in Apache MINA SSHD versions 1.0.0 to 2.20.1 and 3.0.0-M1 to 3… |
| 2026-12-27 20:19:36 | [CVE-2026-124322](https://nvd.nist.gov/vuln/detail/CVE-2026-124322) | Medium | 6.5 | Possible memory exhaustion in sshd-scp in Apache MINA SSHD, versions 2.5.0 to 2.20.1 and 3.0.0-M1 to 3.0.0-M7 with WinS… |
| 2026-12-27 20:19:36 | [CVE-2026-133125](https://nvd.nist.gov/vuln/detail/CVE-2026-133125) | High | 7.5 | An out-of-memory condition in component sshd-core of Apache MINA SSHD, versions < 2.21.0 and 3.0.0-M1 to 3.0.0-M7, may… |
| 2026-12-27 20:19:36 | [CVE-2026-142467](https://nvd.nist.gov/vuln/detail/CVE-2026-142467) |  |  | Improper validation of durable subscription identifiers in the KahaDB persistence store in Apache ActiveMQ Classic allo… |
| 2026-12-27 20:19:36 | [CVE-2026-145781](https://nvd.nist.gov/vuln/detail/CVE-2026-145781) | High | 8.1 | Improper workflow enforcement in component sshd-core in Apache MINA SSHD, versions <= 2.20.1 and 3.0.0-M1 to 3.0.0-M7 c… |
| 2026-12-27 20:19:37 | [CVE-2026-147401](https://nvd.nist.gov/vuln/detail/CVE-2026-147401) |  |  | Apache ActiveMQ's OpenWire decoder does not limit recursion when decoding nested exception causes (CWE-674). A remote p… |
| 2026-12-27 20:19:37 | [CVE-2026-147699](https://nvd.nist.gov/vuln/detail/CVE-2026-147699) | Medium | 5.9 | A bug in the client-side implementation in sshd-core in Apache MINA SSHD, versions < 2.21.0 and 3.0.0-M1 to 3.0.0-M7, c… |
| 2026-12-27 20:19:37 | [CVE-2026-148904](https://nvd.nist.gov/vuln/detail/CVE-2026-148904) |  |  | Apache ActiveMQ’s KahaDB persistence store uses an ambiguous encoding for durable subscription identities. An authentic… |
| 2026-12-27 20:19:37 | [CVE-2026-148953](https://nvd.nist.gov/vuln/detail/CVE-2026-148953) |  |  | A deserialization allowlist bypass in the activemq-client component of Apache ActiveMQ Classic allows an attacker able… |
| 2026-12-27 20:19:37 | [CVE-2026-148989](https://nvd.nist.gov/vuln/detail/CVE-2026-148989) |  |  | Apache ActiveMQ contains a startup-ordering and error-handling flaw in its blocking SSL transport. The transport can st… |
| 2026-12-27 20:19:37 | [CVE-2026-149112](https://nvd.nist.gov/vuln/detail/CVE-2026-149112) |  |  | Apache ActiveMQ may accept unauthenticated clients when a broker uses LDAPLoginModule or EncryptableLDAPLoginModule wit… |
| 2026-12-27 20:19:38 | [CVE-2026-149118](https://nvd.nist.gov/vuln/detail/CVE-2026-149118) |  |  | Apache ActiveMQ does not sufficiently restrict transport-factory selection during WebSocket subprotocol negotiation. A… |
| 2026-12-27 20:19:38 | [CVE-2026-149146](https://nvd.nist.gov/vuln/detail/CVE-2026-149146) |  |  | Apache ActiveMQ Classic can fail to enforce a topic’s read permissions when attaching a newly created topic to a wildca… |
| 2026-12-27 20:19:38 | [CVE-2026-151796](https://nvd.nist.gov/vuln/detail/CVE-2026-151796) |  |  | Memory exhaustion in activemq-broker in Apache ActiveMQ in versions before 6.4.1 and 5.19.13 on all platforms allows au… |
| 2026-12-27 20:19:38 | [CVE-2026-151800](https://nvd.nist.gov/vuln/detail/CVE-2026-151800) |  |  | Insufficient securing of transient resources in activemq-broker in Apache ActiveMQ on all platforms allows authenticate… |
| 2026-12-27 20:19:38 | [CVE-2026-151882](https://nvd.nist.gov/vuln/detail/CVE-2026-151882) |  |  | Insufficient prevention of cross-user access to resources in activemq-broker in Apache ActiveMQ before 6.4.1 or 5.19.13… |
| 2026-12-27 20:19:38 | [CVE-2026-153094](https://nvd.nist.gov/vuln/detail/CVE-2026-153094) |  |  | Incorrect authorization in Apache ActiveMQ Classic allows an authenticated client with limited write permissions to pub… |
| 2026-12-27 20:19:38 | [CVE-2026-154290](https://nvd.nist.gov/vuln/detail/CVE-2026-154290) |  |  | A stronger security context may be inadvertently lost in Apache ActiveMQ server in Apache ActiveMQ 6.4.0 on all platfor… |
| 2026-12-27 20:19:39 | [CVE-2026-154292](https://nvd.nist.gov/vuln/detail/CVE-2026-154292) |  |  | Incorrect configuration of blocking transports (ie configured via ssl://, mqtt+ssl://, etc) in ActiveMQ server transpor… |
| 2026-12-27 20:19:39 | [CVE-2026-154346](https://nvd.nist.gov/vuln/detail/CVE-2026-154346) |  |  | Incorrect Authorization (CWE-863) in Apache ActiveMQ Classic allows an authenticated user to publish messages to destin… |
| 2026-12-27 20:19:39 | [CVE-2026-155805](https://nvd.nist.gov/vuln/detail/CVE-2026-155805) |  |  | Incorrect Authorization vulnerability in Apache ActiveMQ Broker. For a producer that is registered with a destination,… |
| 2026-12-27 20:19:39 | [CVE-2026-158212](https://nvd.nist.gov/vuln/detail/CVE-2026-158212) |  |  | Connection take over by connectionId in ActiveMQ Broker in Apache ActiveMQ versions before 6.4.1 and 5.19.13 on all all… |
| 2026-12-27 20:19:39 | [CVE-2026-160248](https://nvd.nist.gov/vuln/detail/CVE-2026-160248) | Low | 2.9 | A security vulnerability has been detected in WPEverest User Registration & Membership Plugin 3764980/3765481 on WordPr… |
| 2026-12-27 20:19:39 | [CVE-2026-160249](https://nvd.nist.gov/vuln/detail/CVE-2026-160249) | Low | 2.1 | A vulnerability was detected in Bellard QuickJS up to 1febd3c32a91a246a452428b33020a4a5ebc2c21. This impacts the functi… |
| 2026-12-27 20:19:40 | [CVE-2026-160307](https://nvd.nist.gov/vuln/detail/CVE-2026-160307) | High | 8.6 | A flaw has been found in Easypanel up to 2.30.0. This affects an unknown part of the file /ws/containerShell of the com… |
| 2026-12-27 20:19:40 | [CVE-2026-160308](https://nvd.nist.gov/vuln/detail/CVE-2026-160308) | High | 8.6 | A vulnerability has been found in Easypanel up to 2.32.0. This vulnerability affects the function projects.getDockerCon… |
| 2026-12-27 20:19:40 | [CVE-2026-160591](https://nvd.nist.gov/vuln/detail/CVE-2026-160591) | High | 8.5 | Vim is an open source, command line text editor. Prior to 9.2.1608, a key code (t_xx or a <key> name) can be set from a… |
| 2026-12-27 21:18:00 | [CVE-2026-157016](https://nvd.nist.gov/vuln/detail/CVE-2026-157016) |  |  | Improper Removal of Sensitive Information Before Storage or Transfer vulnerability in Apache SkyWalking Python Agent. T… |
| 2026-12-27 21:18:00 | [CVE-2026-159765](https://nvd.nist.gov/vuln/detail/CVE-2026-159765) | Medium | 6.5 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Very Good Plugins WP Fus… |
| 2026-12-27 21:18:00 | [CVE-2026-159767](https://nvd.nist.gov/vuln/detail/CVE-2026-159767) | Medium | 5.3 | Missing Authorization vulnerability in Very Good Plugins WP Fusion Lite wp-fusion-lite allows Exploiting Incorrectly Co… |
| 2026-12-27 21:18:01 | [CVE-2026-159768](https://nvd.nist.gov/vuln/detail/CVE-2026-159768) | Medium | 5.4 | Missing Authorization vulnerability in Very Good Plugins WP Fusion Lite wp-fusion-lite allows Exploiting Incorrectly Co… |
| 2026-12-27 21:18:01 | [CVE-2026-159769](https://nvd.nist.gov/vuln/detail/CVE-2026-159769) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Very Good Plugins… |
| 2026-12-27 21:18:01 | [CVE-2026-160309](https://nvd.nist.gov/vuln/detail/CVE-2026-160309) | High | 8.6 | A vulnerability was found in Easypanel up to 2.32.0. This issue affects some unknown processing of the file /ws/service… |
| 2026-12-27 21:18:01 | [CVE-2026-160310](https://nvd.nist.gov/vuln/detail/CVE-2026-160310) | High | 8.6 | A vulnerability was determined in Easypanel up to 2.32.0. Impacted is an unknown function of the file /api/upload-code… |
| 2026-12-27 21:18:02 | [CVE-2026-160313](https://nvd.nist.gov/vuln/detail/CVE-2026-160313) | Medium | 5.5 | A vulnerability was identified in SourceCodester Internet Cafe Management System 1.0. The affected element is an unknow… |
| 2026-12-27 21:18:02 | [CVE-2026-160314](https://nvd.nist.gov/vuln/detail/CVE-2026-160314) | Medium | 5.5 | A security flaw has been discovered in SourceCodester Internet Cafe Management System 1.0. The impacted element is the… |
| 2026-12-27 21:18:02 | [CVE-2026-160592](https://nvd.nist.gov/vuln/detail/CVE-2026-160592) | Medium | 5.7 | Vim is an open source, command line text editor. Prior to 9.2.1609, vim_findfile() passes directory names to the shell… |
| 2026-12-27 21:18:02 | [CVE-2026-35678](https://nvd.nist.gov/vuln/detail/CVE-2026-35678) | Medium | 5.3 | EduplusCampus EduplusCollege through 2026-04-06 allows Insecure Direct Object Reference (IDOR) via the ExamForm/viewSub… |
| 2026-12-27 21:18:03 | [CVE-2026-90644](https://nvd.nist.gov/vuln/detail/CVE-2026-90644) | Medium | 6.3 | In PowerSyncPro before 3.3.26251.1, the admin portal is allowing access to a subset of URLs without proper authenticati… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
