# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 03:18 UTC

New CVEs published between 2026-12-29 02:18 UTC and 2026-12-29 03:18 UTC.

[Full CSV](data/new-cves-2026-12-29T03-18-55-894391Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 02:25:28 | [CVE-2026-161331](https://nvd.nist.gov/vuln/detail/CVE-2026-161331) | High | 8.7 | Slidev through 53.5.2 contains a cross-site request forgery vulnerability that allows remote attackers to overwrite sli… |
| 2026-12-29 02:25:29 | [CVE-2026-161332](https://nvd.nist.gov/vuln/detail/CVE-2026-161332) | Low | 2.3 | Pingvin Share through 1.13.0 contains an insufficient session expiration vulnerability in AuthService.resetPassword() t… |
| 2026-12-29 02:25:29 | [CVE-2026-161333](https://nvd.nist.gov/vuln/detail/CVE-2026-161333) | High | 7.7 | MCPHub Desktop through 26.11.25 contains a hard-coded cryptographic key vulnerability because the Tauri updater private… |
| 2026-12-29 02:25:29 | [CVE-2026-161334](https://nvd.nist.gov/vuln/detail/CVE-2026-161334) | Medium | 6.9 | Sharkey through 2025.4.8 contains a server-side request forgery vulnerability in UrlPreviewService.fetchSummary() that… |
| 2026-12-29 02:25:29 | [CVE-2026-161335](https://nvd.nist.gov/vuln/detail/CVE-2026-161335) | Medium | 6.9 | protoc-gen-validate before 1.3.4 contains an improper null byte neutralization vulnerability in the C++ runtime helpers… |
| 2026-12-29 02:25:30 | [CVE-2026-161336](https://nvd.nist.gov/vuln/detail/CVE-2026-161336) | Medium | 6.9 | MLflow before 3.18.1 contains a server-side request forgery vulnerability that allows attackers to redirect judge reque… |
| 2026-12-29 02:25:30 | [CVE-2026-161337](https://nvd.nist.gov/vuln/detail/CVE-2026-161337) | Medium | 6.9 | OSGeo libgeotiff through 1.7.4 contains a heap-based out-of-bounds write in GTIFKeySet() that appends TYPE_DOUBLE GeoKe… |
| 2026-12-29 02:25:30 | [CVE-2026-161338](https://nvd.nist.gov/vuln/detail/CVE-2026-161338) | Medium | 6.9 | SQLite through 3.55.0 contains a use-after-free and heap buffer overflow vulnerability in the FTS5 extension because th… |
| 2026-12-29 02:25:30 | [CVE-2026-161339](https://nvd.nist.gov/vuln/detail/CVE-2026-161339) | Medium | 4.8 | SQLite through 3.55.0 contains a use-after-free vulnerability in the FTS5 extension because fts5TripCursors() skips res… |
| 2026-12-29 02:25:30 | [CVE-2026-161340](https://nvd.nist.gov/vuln/detail/CVE-2026-161340) | High | 8.7 | Twenty before 2.38.0 contains a privilege escalation vulnerability in ApiKeyResolver that allows workspace members to b… |
| 2026-12-29 02:25:31 | [CVE-2026-161341](https://nvd.nist.gov/vuln/detail/CVE-2026-161341) | Medium | 5.3 | Leantime before 3.10.0 contains an authorization bypass vulnerability that allows authenticated API users to modify oth… |
| 2026-12-29 02:25:31 | [CVE-2026-161342](https://nvd.nist.gov/vuln/detail/CVE-2026-161342) | Medium | 5.3 | Leantime before 3.10.0 contains an authorization bypass vulnerability that allows authenticated API users to read logge… |
| 2026-12-29 02:25:31 | [CVE-2026-161343](https://nvd.nist.gov/vuln/detail/CVE-2026-161343) | Medium | 5.1 | Citadel 0.5.0 before 0.9.2 contains a stored cross-site scripting vulnerability in the RichTextEditor component that as… |
| 2026-12-29 02:25:31 | [CVE-2026-161344](https://nvd.nist.gov/vuln/detail/CVE-2026-161344) | High | 7.1 | CloudTAK 13.71.0 before 14.20.1 contains an inefficient regular expression complexity vulnerability in FormControl.ensu… |
| 2026-12-29 02:25:32 | [CVE-2026-161345](https://nvd.nist.gov/vuln/detail/CVE-2026-161345) | Medium | 6.1 | Backuparr before 3.0.6 contains an origin validation error in webui/auth.py that serves unauthenticated /api/reset, /ap… |
| 2026-12-29 02:25:32 | [CVE-2026-161346](https://nvd.nist.gov/vuln/detail/CVE-2026-161346) | High | 8.7 | Namingo Registrar before 1.2.12 contains a missing release of resource vulnerability in whois/start_whois.php that allo… |
| 2026-12-29 02:25:32 | [CVE-2026-161347](https://nvd.nist.gov/vuln/detail/CVE-2026-161347) | Critical | 9.3 | Unmark before 2026.2 contains an SQL injection vulnerability in Plain_Controller::getUserInfo() that allows unauthentic… |
| 2026-12-29 02:25:32 | [CVE-2026-161348](https://nvd.nist.gov/vuln/detail/CVE-2026-161348) | High | 7.1 | Unmark 2020.1 before 2026.2 contains an authorization bypass vulnerability in Marks::edit() that allows authenticated u… |
| 2026-12-29 02:25:32 | [CVE-2026-161349](https://nvd.nist.gov/vuln/detail/CVE-2026-161349) | High | 8.7 | Cua before 0.36.3 contains a command injection vulnerability in rootfs::build_ext4() that allows attackers to inject de… |
| 2026-12-29 02:25:33 | [CVE-2026-161350](https://nvd.nist.gov/vuln/detail/CVE-2026-161350) | High | 8.3 | Cua before 0.36.5 contains a path traversal vulnerability in Vfs::rename() of the cua-volume crate that allows guest pr… |
| 2026-12-29 02:25:33 | [CVE-2026-161351](https://nvd.nist.gov/vuln/detail/CVE-2026-161351) | Medium | 4.8 | Cua before 0.36.8 contains an authorization bypass vulnerability in child_env_passthrough() of the cua-daemon crate tha… |
| 2026-12-29 02:25:33 | [CVE-2026-161352](https://nvd.nist.gov/vuln/detail/CVE-2026-161352) | Medium | 5.1 | Writebook before 1.2.0 contains a stored cross-site scripting vulnerability that allows authenticated book editors to i… |
| 2026-12-29 02:25:33 | [CVE-2026-161353](https://nvd.nist.gov/vuln/detail/CVE-2026-161353) | High | 8.4 | langchain4j-aideepin before 3.34.0 contains a server-side request forgery vulnerability in HttpRequestNode.onProcess()… |
| 2026-12-29 02:25:33 | [CVE-2026-161354](https://nvd.nist.gov/vuln/detail/CVE-2026-161354) | High | 8.7 | NewsBlur before commit d11247aad9bdb1c5cf07ce0ddf1ed76863e66537 contains an authorization bypass vulnerability in starr… |
| 2026-12-29 02:25:34 | [CVE-2026-161355](https://nvd.nist.gov/vuln/detail/CVE-2026-161355) | Critical | 9.2 | Tunarr before 2026.12.1 contains an insufficiently protected credentials vulnerability that allows unauthenticated atta… |
| 2026-12-29 02:25:34 | [CVE-2026-161356](https://nvd.nist.gov/vuln/detail/CVE-2026-161356) | Critical | 9.3 | DRYTRIX TimeTracker 5.20.0 before 5.23.0 contains an authentication bypass vulnerability in the login() view of app/rou… |
| 2026-12-29 02:25:34 | [CVE-2026-161357](https://nvd.nist.gov/vuln/detail/CVE-2026-161357) | High | 7.1 | DRYTRIX TimeTracker 5.11.1 before 5.23.0 contains an authorization bypass vulnerability in update_client_api() that all… |
| 2026-12-29 02:25:34 | [CVE-2026-161358](https://nvd.nist.gov/vuln/detail/CVE-2026-161358) | Medium | 5.3 | DRYTRIX TimeTracker 4.21.0 before 5.23.0 contains an authorization bypass vulnerability in GPSTrackingService that load… |
| 2026-12-29 02:25:35 | [CVE-2026-161359](https://nvd.nist.gov/vuln/detail/CVE-2026-161359) | High | 8.7 | Papercut SMTP 8.0.0 before 8.1.2 contains an information disclosure vulnerability that allows unauthenticated attackers… |
| 2026-12-29 02:25:35 | [CVE-2026-161360](https://nvd.nist.gov/vuln/detail/CVE-2026-161360) | High | 8.6 | 2FAuth 9.0.1 before 9.0.2 contains an incorrect authorization vulnerability that allows holders of refused personal acc… |
| 2026-12-29 02:25:35 | [CVE-2026-161361](https://nvd.nist.gov/vuln/detail/CVE-2026-161361) | High | 8.7 | getID3 before 1.9.29 contains an allocation of resources without limits vulnerability in its ASF parser and FLV AMFRead… |
| 2026-12-29 02:25:35 | [CVE-2026-161362](https://nvd.nist.gov/vuln/detail/CVE-2026-161362) | High | 8.6 | Langroid 0.65.7 before 0.70.6 contains an incorrect authorization vulnerability in TaskTool._set_up_task() that enables… |
| 2026-12-29 02:25:35 | [CVE-2026-161363](https://nvd.nist.gov/vuln/detail/CVE-2026-161363) | Medium | 6.1 | Padloc before 4.4.0 contains an authorization bypass vulnerability in Controller.createOrg() and Controller.deleteOrg()… |
| 2026-12-29 03:18:00 | [CVE-2026-118873](https://nvd.nist.gov/vuln/detail/CVE-2026-118873) | Low | 2.0 | An improper access control vulnerability exists in the Market Service Module of the ZTE Z80 Ultra App Center. Successfu… |
| 2026-12-29 03:18:01 | [CVE-2026-118874](https://nvd.nist.gov/vuln/detail/CVE-2026-118874) | Medium | 4.2 | ZTE Z80 Ultra has an improper access control vulnerability in the card information acquisition interface. Successful ex… |
| 2026-12-29 03:18:01 | [CVE-2026-118875](https://nvd.nist.gov/vuln/detail/CVE-2026-118875) | Medium | 4.2 | The ZTE Z80 Ultra App Center Download Service Module contains an improper access control vulnerability. Successful expl… |
| 2026-12-29 03:18:04 | [CVE-2026-118876](https://nvd.nist.gov/vuln/detail/CVE-2026-118876) | Medium | 4.2 | ZTE Z80 Ultra has an improper access control vulnerability in the application center's app recommendation feature. Succ… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
