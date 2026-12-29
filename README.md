# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 14:21 UTC

New CVEs published between 2026-12-29 13:19 UTC and 2026-12-29 14:21 UTC.

[Full CSV](data/new-cves-2026-12-29T14-21-46-854877Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 14:19:51 | [CVE-2026-144985](https://nvd.nist.gov/vuln/detail/CVE-2026-144985) |  |  | Tie::RangeHash versions through 1.05 for Perl return the value of an arbitrary range when a numeric range hash is given… |
| 2026-12-29 14:19:51 | [CVE-2026-160365](https://nvd.nist.gov/vuln/detail/CVE-2026-160365) | Medium | 5.1 | Joomla Extension - phoca.cz - Reflected XSS in the comment view in Phoca Gallery extension 2.7.0-6.1.9 - The catid requ… |
| 2026-12-29 14:19:52 | [CVE-2026-160366](https://nvd.nist.gov/vuln/detail/CVE-2026-160366) | High | 8.6 | Joomla Extension - phoca.cz - SQL injection in the Multiple Edit screen in Phoca Restaurant Menu extension 1.1.1-6.1.0… |
| 2026-12-29 14:19:52 | [CVE-2026-160787](https://nvd.nist.gov/vuln/detail/CVE-2026-160787) | Medium | 5.3 | three.js (npm package three) prior to 0.188.0 contains a prototype pollution vulnerability in its model file loaders, i… |
| 2026-12-29 14:19:52 | [CVE-2026-160788](https://nvd.nist.gov/vuln/detail/CVE-2026-160788) | Medium | 6.9 | WP Hide Post prior to 2.0.5 contains a missing authorization vulnerability that allows unauthenticated attackers to rea… |
| 2026-12-29 14:19:52 | [CVE-2026-160914](https://nvd.nist.gov/vuln/detail/CVE-2026-160914) | Medium | 4.3 | Allocation of resources without limits or throttling in SshForm and authorizedkeys.check_publickey() in rdiffweb/contro… |
| 2026-12-29 14:19:54 | [CVE-2026-161870](https://nvd.nist.gov/vuln/detail/CVE-2026-161870) | Medium | 5.5 | A flaw was found in accountsservice. The SetIconFile D-Bus method, which any local user may call on their own account w… |
| 2026-12-29 14:19:54 | [CVE-2026-161872](https://nvd.nist.gov/vuln/detail/CVE-2026-161872) | High | 7.7 | PhoneBox before 0.13.3 contains a UI misrepresentation vulnerability in phone permission cards for AI coding-agent requ… |
| 2026-12-29 14:19:55 | [CVE-2026-161873](https://nvd.nist.gov/vuln/detail/CVE-2026-161873) | Medium | 5.3 | PhoneBox 0.11.8 before 0.13.4 contains an authentication bypass vulnerability in UsbTrust.IsTrusted() that treats any c… |
| 2026-12-29 14:19:55 | [CVE-2026-161874](https://nvd.nist.gov/vuln/detail/CVE-2026-161874) | High | 7.3 | PhoneBox 0.11.8 before 0.13.4 contains a fail-open owner check in LocalPeer.DecideAsync() that allows local attackers t… |
| 2026-12-29 14:19:55 | [CVE-2026-161875](https://nvd.nist.gov/vuln/detail/CVE-2026-161875) | High | 7.7 | Skyphone before 0.3.5 contains an OS command injection vulnerability in launch_app() that allows attackers to run shell… |
| 2026-12-29 14:19:55 | [CVE-2026-161876](https://nvd.nist.gov/vuln/detail/CVE-2026-161876) | Medium | 5.3 | Semantica 0.2.4 before 0.8.0 contains a server-side request forgery vulnerability in _safe_parse_rdf() that allows auth… |
| 2026-12-29 14:19:55 | [CVE-2026-161877](https://nvd.nist.gov/vuln/detail/CVE-2026-161877) | Medium | 6.9 | HolyArrs before 1.3.19 contains a blind server-side request forgery vulnerability that allows malicious indexers or sub… |
| 2026-12-29 14:19:56 | [CVE-2026-161878](https://nvd.nist.gov/vuln/detail/CVE-2026-161878) | Medium | 6.9 | HeyGen HyperFrames before 0.9.38 contains a path traversal vulnerability in the @hyperframes/producer render pipeline t… |
| 2026-12-29 14:19:56 | [CVE-2026-161879](https://nvd.nist.gov/vuln/detail/CVE-2026-161879) | Medium | 6.9 | HolyArrs before 1.3.32 contains an improper input validation vulnerability that allows unauthenticated attackers to bre… |
| 2026-12-29 14:19:56 | [CVE-2026-161880](https://nvd.nist.gov/vuln/detail/CVE-2026-161880) | Medium | 5.1 | Paperclip @paperclipai/server through 2026.1221.0 contains an authorization bypass vulnerability that allows authentica… |
| 2026-12-29 14:19:56 | [CVE-2026-161881](https://nvd.nist.gov/vuln/detail/CVE-2026-161881) | Medium | 6.3 | Arkeep server before 0.14.1 contains a time-of-check time-of-use race condition in PasswordResetHandler.Confirm() and t… |
| 2026-12-29 14:19:56 | [CVE-2026-161882](https://nvd.nist.gov/vuln/detail/CVE-2026-161882) | High | 7.5 | MailFlow before 4.8.1 contains an improper authentication vulnerability that allows invited users to hijack SSO identit… |
| 2026-12-29 14:19:57 | [CVE-2026-161883](https://nvd.nist.gov/vuln/detail/CVE-2026-161883) | High | 7.4 | Mikochi 1.12.0 before 1.14.2 contains an insufficient session expiration vulnerability that allows authenticated attack… |
| 2026-12-29 14:19:57 | [CVE-2026-161884](https://nvd.nist.gov/vuln/detail/CVE-2026-161884) | Critical | 9.1 | vutuv 7.76.0 before commit e85a67df contains an authentication bypass vulnerability that allows unauthenticated attacke… |
| 2026-12-29 14:19:57 | [CVE-2026-161885](https://nvd.nist.gov/vuln/detail/CVE-2026-161885) | Medium | 6.0 | vutuv 7.94.0 before commit e85a67df contains an incorrect authorization vulnerability that allows removed or demoted or… |
| 2026-12-29 14:19:57 | [CVE-2026-161886](https://nvd.nist.gov/vuln/detail/CVE-2026-161886) | High | 8.7 | Jimp before 2.4.0 contains an allocation of resources without limits vulnerability in the @jimp/js-png and @jimp/js-ico… |
| 2026-12-29 14:19:57 | [CVE-2026-161902](https://nvd.nist.gov/vuln/detail/CVE-2026-161902) | Medium | 6.1 | XWiki Platform is a generic wiki platform. A vulnerability exists allowing a guest attacker to randomly access asynchro… |
| 2026-12-29 14:19:58 | [CVE-2026-161903](https://nvd.nist.gov/vuln/detail/CVE-2026-161903) | Critical | 9.3 | XWiki Platform is a generic wiki platform. The XWiki dashboard template injects the title of an XWiki document in a tra… |
| 2026-12-29 14:19:58 | [CVE-2026-161905](https://nvd.nist.gov/vuln/detail/CVE-2026-161905) | High | 8.6 | XWiki Platform is a generic wiki platform. The objectsync action, which removes deprecated properties from the objects… |
| 2026-12-29 14:19:58 | [CVE-2026-161908](https://nvd.nist.gov/vuln/detail/CVE-2026-161908) | Critical | 9.3 | XWiki Platform is a generic wiki platform. It's possible for an attacker to exploit XWikiUserNotificationsSheet to inje… |
| 2026-12-29 14:19:58 | [CVE-2026-19400](https://nvd.nist.gov/vuln/detail/CVE-2026-19400) | Medium | 6.5 | Improperly controlled modification of Dynamically-Determined object attributes vulnerability in Rihef Yazılım ve Danışm… |
| 2026-12-29 14:19:58 | [CVE-2026-19427](https://nvd.nist.gov/vuln/detail/CVE-2026-19427) | Medium | 5.3 | Observable response discrepancy vulnerability in Rihef Yazılım ve Danışmanlık Ltd. Şti. OxyMenu allows Connection Reset… |
| 2026-12-29 14:19:58 | [CVE-2026-82515](https://nvd.nist.gov/vuln/detail/CVE-2026-82515) | Critical | 9.3 | Pulumi MCP Server (@pulumi/mcp-server) from 0.1.6 and prior to 0.3.0 contains a missing authentication vulnerability in… |
| 2026-12-29 14:19:59 | [CVE-2026-82516](https://nvd.nist.gov/vuln/detail/CVE-2026-82516) | Medium | 6.9 | Pulumi MCP Server (@pulumi/mcp-server) prior to 0.3.0 contains an argument injection vulnerability in its registry tool… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
