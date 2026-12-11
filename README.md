# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 20:19 UTC

New CVEs published between 2026-12-11 19:18 UTC and 2026-12-11 20:19 UTC.

[Full CSV](data/new-cves-2026-12-11T20-19-06-879901Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 20:17:59 | [CVE-2026-129527](https://nvd.nist.gov/vuln/detail/CVE-2026-129527) | Medium | 6.3 | Observable discrepancy vulnerability in elixir-mint hpax lets an attacker who can get chosen header values stored in an… |
| 2026-12-11 20:18:01 | [CVE-2026-139970](https://nvd.nist.gov/vuln/detail/CVE-2026-139970) | Medium | 6.9 | Inefficient algorithmic complexity vulnerability in elixir-mint hpax lets a remote HTTP/2 peer make the other side's HP… |
| 2026-12-11 20:18:01 | [CVE-2026-144493](https://nvd.nist.gov/vuln/detail/CVE-2026-144493) | Medium | 6.9 | Allocation of resources without limits vulnerability in elixir-mint hpax allows a remote HTTP/2 peer to make the other… |
| 2026-12-11 20:18:02 | [CVE-2026-146489](https://nvd.nist.gov/vuln/detail/CVE-2026-146489) | Medium | 6.9 | This vulnerability exists in the Tenda A9 N300 Wireless Universal Range Extender due to the use of an open wireless net… |
| 2026-12-11 20:18:09 | [CVE-2026-149519](https://nvd.nist.gov/vuln/detail/CVE-2026-149519) | High | 8.4 | This vulnerability exists in the UNext Labs due to the coding-lab preview functionality executing untrusted JavaScript… |
| 2026-12-11 20:18:11 | [CVE-2026-150294](https://nvd.nist.gov/vuln/detail/CVE-2026-150294) | Medium | 5.3 | WWBN AVideo before 29.10.0 contains an authorization bypass vulnerability in the CustomizeUser plugin that fails to req… |
| 2026-12-11 20:18:11 | [CVE-2026-150295](https://nvd.nist.gov/vuln/detail/CVE-2026-150295) | Medium | 5.3 | WWBN AVideo before 29.10.0 contains a cross-site request forgery vulnerability in CSRF-exempted encoder endpoints becau… |
| 2026-12-11 20:18:12 | [CVE-2026-150296](https://nvd.nist.gov/vuln/detail/CVE-2026-150296) | Medium | 5.1 | SiYuan before 3.9.0 contains a cross-site scripting vulnerability that allows attackers to inject unsafe markup by supp… |
| 2026-12-11 20:18:12 | [CVE-2026-150297](https://nvd.nist.gov/vuln/detail/CVE-2026-150297) | High | 7.3 | SiYuan before 3.9.0 contains a cross-site scripting vulnerability that allows attackers to execute scripts by embedding… |
| 2026-12-11 20:18:13 | [CVE-2026-150298](https://nvd.nist.gov/vuln/detail/CVE-2026-150298) | Medium | 5.3 | SiYuan before 3.9.0 contains an information disclosure vulnerability that allows publish-service readers to view privat… |
| 2026-12-11 20:18:13 | [CVE-2026-150299](https://nvd.nist.gov/vuln/detail/CVE-2026-150299) | Medium | 6.9 | NocoDB before 2026.10.2 contains an information disclosure vulnerability in shared view nested-link routes that allows… |
| 2026-12-11 20:18:14 | [CVE-2026-150300](https://nvd.nist.gov/vuln/detail/CVE-2026-150300) | Medium | 6.9 | Hono 4.5.0 before 4.13.23 and 5.0.0-rc.0 through 5.0.0-rc.1 has a TrieRouter flaw that anchors constrained path paramet… |
| 2026-12-11 20:18:14 | [CVE-2026-150301](https://nvd.nist.gov/vuln/detail/CVE-2026-150301) | High | 8.2 | Hono 3.11.7 before 4.1.2, 4.8.0 before 4.13.23, and 5.0.0-rc.0 through 5.0.0-rc.1 contain a prototype pollution vulnera… |
| 2026-12-11 20:18:15 | [CVE-2026-150302](https://nvd.nist.gov/vuln/detail/CVE-2026-150302) | Medium | 6.9 | Hono before 4.13.23 and 5.0.0-rc.0 through 5.0.0-rc.1, when running on Bun, contains a path confusion vulnerability in… |
| 2026-12-11 20:18:15 | [CVE-2026-150303](https://nvd.nist.gov/vuln/detail/CVE-2026-150303) | Medium | 6.3 | Actix-http before 3.21.1 contains an HTTP request smuggling vulnerability in the read_trailer function of chunked.rs th… |
| 2026-12-11 20:18:16 | [CVE-2026-150304](https://nvd.nist.gov/vuln/detail/CVE-2026-150304) | High | 8.7 | AzuraCast through 0.24.1 contains a command injection vulnerability where a media file name with a line break is writte… |
| 2026-12-11 20:18:16 | [CVE-2026-150305](https://nvd.nist.gov/vuln/detail/CVE-2026-150305) | Medium | 5.3 | AzuraCast through 0.24.1 contains a path traversal vulnerability that allows users with Manage Station Streamers permis… |
| 2026-12-11 20:18:17 | [CVE-2026-150306](https://nvd.nist.gov/vuln/detail/CVE-2026-150306) | Low | 2.3 | Nezha before 2.8.0 contains a TOCTOU authorization bypass in batch-delete handlers that check ownership against a snaps… |
| 2026-12-11 20:18:17 | [CVE-2026-150307](https://nvd.nist.gov/vuln/detail/CVE-2026-150307) | Medium | 5.3 | Nezha before 2.8.0 contains an observable response discrepancy vulnerability that allows authenticated RoleMember users… |
| 2026-12-11 20:18:18 | [CVE-2026-150308](https://nvd.nist.gov/vuln/detail/CVE-2026-150308) | Medium | 6.0 | Nezha before 2.8.0 contains an insufficient session expiration vulnerability that allows attackers holding a stolen API… |
| 2026-12-11 20:18:19 | [CVE-2026-150309](https://nvd.nist.gov/vuln/detail/CVE-2026-150309) | Medium | 5.3 | Trigger.dev before 4.8.4 contains an information disclosure vulnerability that allows callers with a development enviro… |
| 2026-12-11 20:18:19 | [CVE-2026-150310](https://nvd.nist.gov/vuln/detail/CVE-2026-150310) | High | 8.7 | pypdf before 7.2.0 does not limit the size of lookup tables built for images using the /Indexed color space, leading to… |
| 2026-12-11 20:18:20 | [CVE-2026-150311](https://nvd.nist.gov/vuln/detail/CVE-2026-150311) | High | 8.7 | pypdf before 7.2.0 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large mem… |
| 2026-12-11 20:18:20 | [CVE-2026-150312](https://nvd.nist.gov/vuln/detail/CVE-2026-150312) | High | 8.7 | pypdf before 7.2.0 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large mem… |
| 2026-12-11 20:18:21 | [CVE-2026-150313](https://nvd.nist.gov/vuln/detail/CVE-2026-150313) | High | 7.1 | Incus before 7.7.0 contains an authorization flaw in the guest API that allows a caller inside an instance to be answer… |
| 2026-12-11 20:18:21 | [CVE-2026-150314](https://nvd.nist.gov/vuln/detail/CVE-2026-150314) | Critical | 9.4 | Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted clients, incus-user local users… |
| 2026-12-11 20:18:22 | [CVE-2026-150315](https://nvd.nist.gov/vuln/detail/CVE-2026-150315) | Critical | 9.4 | Incus from 6.0.0 before 6.0.8 contains a configuration injection vulnerability that allows restricted clients to inject… |
| 2026-12-11 20:18:22 | [CVE-2026-150316](https://nvd.nist.gov/vuln/detail/CVE-2026-150316) | High | 8.3 | Incus from 6.0.0 before 6.0.8 contains an argument injection vulnerability that allows restricted clients to read arbit… |
| 2026-12-11 20:18:23 | [CVE-2026-150317](https://nvd.nist.gov/vuln/detail/CVE-2026-150317) | High | 7.1 | Incus before 7.7.0 contains an authorization flaw that discloses default-project bucket S3 keys to clients of projects… |
| 2026-12-11 20:18:23 | [CVE-2026-150318](https://nvd.nist.gov/vuln/detail/CVE-2026-150318) | High | 8.3 | Incus before 7.7.0 contains a MAC filtering bypass because the host bridge records a spoofed source MAC against the sen… |
| 2026-12-11 20:18:24 | [CVE-2026-150319](https://nvd.nist.gov/vuln/detail/CVE-2026-150319) | Critical | 9.4 | Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to mount attacker… |
| 2026-12-11 20:18:24 | [CVE-2026-150320](https://nvd.nist.gov/vuln/detail/CVE-2026-150320) | Critical | 9.4 | Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to read and write… |
| 2026-12-11 20:18:25 | [CVE-2026-150321](https://nvd.nist.gov/vuln/detail/CVE-2026-150321) | High | 7.2 | Incus before 7.7.0 contains a path traversal vulnerability that allows project-confined users to delete other projects'… |
| 2026-12-11 20:18:25 | [CVE-2026-150322](https://nvd.nist.gov/vuln/detail/CVE-2026-150322) | High | 7.2 | Incus before 7.7.0 contains a path traversal vulnerability that allows restricted project users to write outside their… |
| 2026-12-11 20:18:26 | [CVE-2026-150323](https://nvd.nist.gov/vuln/detail/CVE-2026-150323) | High | 8.4 | Incus from 7.0.0 before 7.7.0 contains a missing authentication vulnerability in the incus storage volume nbd and incus… |
| 2026-12-11 20:18:26 | [CVE-2026-150324](https://nvd.nist.gov/vuln/detail/CVE-2026-150324) | High | 7.3 | Incus before 7.7.0 contains an information exposure vulnerability in incus webui that allows local users to read the pr… |
| 2026-12-11 20:18:27 | [CVE-2026-150325](https://nvd.nist.gov/vuln/detail/CVE-2026-150325) | High | 8.7 | Incus before 7.7.0 allows arbitrary file writes in incus file pull -r and incus storage volume file pull -r on case-ins… |
| 2026-12-11 20:18:27 | [CVE-2026-150326](https://nvd.nist.gov/vuln/detail/CVE-2026-150326) | High | 7.1 | Incus before 7.7.0 contains an uncontrolled resource consumption vulnerability that allows authenticated clients to exh… |
| 2026-12-11 20:18:28 | [CVE-2026-150327](https://nvd.nist.gov/vuln/detail/CVE-2026-150327) | High | 8.2 | Incus before 7.7.0 contains a resource exhaustion vulnerability that allows instance users or project clients to exhaus… |
| 2026-12-11 20:18:28 | [CVE-2026-150328](https://nvd.nist.gov/vuln/detail/CVE-2026-150328) | High | 7.1 | Incus before 7.7.0 contains multiple denial of service vulnerabilities that allow clients restricted to a single projec… |
| 2026-12-11 20:18:29 | [CVE-2026-150329](https://nvd.nist.gov/vuln/detail/CVE-2026-150329) | High | 7.1 | Incus before 7.7.0 contains a resource limit bypass vulnerability that allows project-restricted clients to exceed limi… |
| 2026-12-11 20:18:29 | [CVE-2026-150330](https://nvd.nist.gov/vuln/detail/CVE-2026-150330) | High | 8.5 | Incus before 7.7.0 contains improper restriction checks on NICs, networks, zones and ACLs that allow restricted project… |
| 2026-12-11 20:18:30 | [CVE-2026-150331](https://nvd.nist.gov/vuln/detail/CVE-2026-150331) | Critical | 9.0 | Incus before 7.7.0 contains an information disclosure vulnerability that allows lower-privileged clients to read creden… |
| 2026-12-11 20:18:30 | [CVE-2026-150332](https://nvd.nist.gov/vuln/detail/CVE-2026-150332) | High | 8.4 | Incus before 7.7.0 contains an improper authorization vulnerability that allows restricted project clients to read, rep… |
| 2026-12-11 20:18:31 | [CVE-2026-150333](https://nvd.nist.gov/vuln/detail/CVE-2026-150333) | Critical | 9.0 | Incus before 7.7.0 contains multiple authorization bypass vulnerabilities that allow restricted clients to perform inst… |
| 2026-12-11 20:18:31 | [CVE-2026-150334](https://nvd.nist.gov/vuln/detail/CVE-2026-150334) | Critical | 9.0 | Incus before 7.7.0 contains an authorization bypass vulnerability in storage volume, backup and bucket API paths that s… |
| 2026-12-11 20:18:32 | [CVE-2026-150335](https://nvd.nist.gov/vuln/detail/CVE-2026-150335) | High | 8.4 | Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted project clients to evade restr… |
| 2026-12-11 20:18:32 | [CVE-2026-150336](https://nvd.nist.gov/vuln/detail/CVE-2026-150336) | Critical | 9.4 | Incus before 7.7.0 contains a file API and SFTP helper that enters an instance's root filesystem before the C library f… |
| 2026-12-11 20:18:33 | [CVE-2026-150337](https://nvd.nist.gov/vuln/detail/CVE-2026-150337) | Critical | 9.3 | Incus before 7.7.0 contains multiple flaws in incusd where root-run code trusts user-controlled resources, including un… |
| 2026-12-11 20:18:33 | [CVE-2026-150338](https://nvd.nist.gov/vuln/detail/CVE-2026-150338) | Critical | 9.4 | Incus before 7.7.0 contains a configuration injection vulnerability that allows clients to bypass project restrictions… |
| 2026-12-11 20:18:33 | [CVE-2026-150339](https://nvd.nist.gov/vuln/detail/CVE-2026-150339) | Critical | 9.4 | Incus incusd before 7.7.0 lets users confined to restricted projects reach the host because disk, unix and TPM device p… |
| 2026-12-11 20:18:34 | [CVE-2026-150340](https://nvd.nist.gov/vuln/detail/CVE-2026-150340) | Critical | 9.4 | Incus before 7.7.0 contains a path traversal and symlink-following vulnerability that allows project-scoped clients to… |
| 2026-12-11 20:18:34 | [CVE-2026-150341](https://nvd.nist.gov/vuln/detail/CVE-2026-150341) | Critical | 9.2 | Incus before 7.7.0 contains an authentication bypass vulnerability that allows remote attackers to access the API by pr… |
| 2026-12-11 20:18:34 | [CVE-2026-150342](https://nvd.nist.gov/vuln/detail/CVE-2026-150342) | Critical | 9.4 | Incus before 7.7.0 contains multiple certificate trust handling flaws that allow restricted or revoked TLS clients to g… |
| 2026-12-11 20:18:34 | [CVE-2026-150343](https://nvd.nist.gov/vuln/detail/CVE-2026-150343) | Medium | 5.3 | Incus before 7.7.0 fails to check bridged NIC ipv4.routes, ipv6.routes and external route keys against project restrict… |
| 2026-12-11 20:18:34 | [CVE-2026-150344](https://nvd.nist.gov/vuln/detail/CVE-2026-150344) | High | 8.9 | Incus before 7.7.0 miscomputes device numbers for the container tpm resource manager node (pathrm), allowing containers… |
| 2026-12-11 20:18:35 | [CVE-2026-150345](https://nvd.nist.gov/vuln/detail/CVE-2026-150345) | High | 7.1 | LXC Incus before 7.7.0 contains an unbounded memory allocation vulnerability that allows authenticated migration client… |
| 2026-12-11 20:18:35 | [CVE-2026-150346](https://nvd.nist.gov/vuln/detail/CVE-2026-150346) | Critical | 9.4 | Incus before 7.7.0 fails to enforce the block.create_options restriction on instance root volumes, allowing restricted… |
| 2026-12-11 20:18:35 | [CVE-2026-150347](https://nvd.nist.gov/vuln/detail/CVE-2026-150347) | Medium | 5.3 | Incus before 7.7.0 contains a configuration injection vulnerability that allows restricted project users to add arbitra… |
| 2026-12-11 20:18:35 | [CVE-2026-150348](https://nvd.nist.gov/vuln/detail/CVE-2026-150348) | High | 7.1 | Incus before 7.7.0 contains a memory exhaustion vulnerability in its built-in S3 server that allows bucket key holders… |
| 2026-12-11 20:18:35 | [CVE-2026-150349](https://nvd.nist.gov/vuln/detail/CVE-2026-150349) | Medium | 5.3 | Incus before 7.7.0 contains a server-side request forgery vulnerability that allows clients in restricted projects to m… |
| 2026-12-11 20:18:36 | [CVE-2026-150350](https://nvd.nist.gov/vuln/detail/CVE-2026-150350) | Critical | 9.4 | Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted clients to create custom volum… |
| 2026-12-11 20:18:36 | [CVE-2026-150351](https://nvd.nist.gov/vuln/detail/CVE-2026-150351) | High | 7.1 | Incus before 7.7.0 contains an information disclosure vulnerability that exposes the live migration state connection se… |
| 2026-12-11 20:18:36 | [CVE-2026-150352](https://nvd.nist.gov/vuln/detail/CVE-2026-150352) | High | 7.1 | Incus before 7.7.0 contains a memory exhaustion vulnerability that allows restricted clients to crash incusd by sending… |
| 2026-12-11 20:18:36 | [CVE-2026-150353](https://nvd.nist.gov/vuln/detail/CVE-2026-150353) | Medium | 5.3 | Incus before 7.7.0 contains an improper authorization vulnerability that allows restricted clients to modify any trust… |
| 2026-12-11 20:18:37 | [CVE-2026-150354](https://nvd.nist.gov/vuln/detail/CVE-2026-150354) | High | 7.1 | Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted clients to read default projec… |
| 2026-12-11 20:18:37 | [CVE-2026-150355](https://nvd.nist.gov/vuln/detail/CVE-2026-150355) | High | 7.1 | pyLoad before 0.5.0b3.dev103 contains a newline injection vulnerability in /json/save_config that allows non-admin user… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
