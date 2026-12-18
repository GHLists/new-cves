# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 00:18 UTC

New CVEs published between 2026-12-17 23:19 UTC and 2026-12-18 00:18 UTC.

[Full CSV](data/new-cves-2026-12-18T00-18-46-058237Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-17 23:20:31 | [CVE-2026-136560](https://nvd.nist.gov/vuln/detail/CVE-2026-136560) | High | 7.4 | Improper neutralization of input during web page generation ('cross-site scripting') in Azure Synapse allows an unautho… |
| 2026-12-17 23:20:36 | [CVE-2026-138269](https://nvd.nist.gov/vuln/detail/CVE-2026-138269) | High | 7.1 | Improper validation of specified quantity in input in WHMCS 8.13.x before 8.13.9, 9.0.x before 9.0.11, and 9.1.x before… |
| 2026-12-17 23:20:38 | [CVE-2026-139928](https://nvd.nist.gov/vuln/detail/CVE-2026-139928) | High | 7.5 | Insufficient verification of data authenticity in Microsoft Exchange Online allows an unauthorized attacker to perform… |
| 2026-12-17 23:21:10 | [CVE-2026-155310](https://nvd.nist.gov/vuln/detail/CVE-2026-155310) | High | 8.4 | A security issue exists within Oxford Instruments Imaris Viewer due to an uninitialized pointer. An attacker could leve… |
| 2026-12-17 23:21:11 | [CVE-2026-155311](https://nvd.nist.gov/vuln/detail/CVE-2026-155311) | High | 8.4 | A security issue exists within Oxford Instruments Imaris Viewer due to a memory corruption vulnerability. The vulnerabi… |
| 2026-12-17 23:21:11 | [CVE-2026-155354](https://nvd.nist.gov/vuln/detail/CVE-2026-155354) | High | 8.6 | Stump before 0.1.15 contains an open redirect vulnerability in the OIDC login flow that allows unauthenticated attacker… |
| 2026-12-17 23:21:11 | [CVE-2026-155356](https://nvd.nist.gov/vuln/detail/CVE-2026-155356) | Medium | 5.1 | Stump before 0.1.15 contains a stored cross-site scripting vulnerability in the MarkdownPreview component that allows a… |
| 2026-12-17 23:21:11 | [CVE-2026-155357](https://nvd.nist.gov/vuln/detail/CVE-2026-155357) | High | 8.6 | Shelfmark 1.1.0 before 1.7.1 contains an insufficient session expiration vulnerability that allows demoted administrato… |
| 2026-12-17 23:21:11 | [CVE-2026-155358](https://nvd.nist.gov/vuln/detail/CVE-2026-155358) | Medium | 6.0 | OpenGist 1.6.0 before 1.16.0 contains an origin validation error in the /{owner}/{gist}.js embed route that allows atta… |
| 2026-12-17 23:21:12 | [CVE-2026-155359](https://nvd.nist.gov/vuln/detail/CVE-2026-155359) | High | 8.7 | OpenGist before 1.16.0 contains an incorrect authorization vulnerability in the GitHttp handler that allows unauthentic… |
| 2026-12-17 23:21:12 | [CVE-2026-155360](https://nvd.nist.gov/vuln/detail/CVE-2026-155360) | High | 7.1 | Floci 1.5.5 before 2.7.0 contains an authorization bypass vulnerability in disk-backed S3 storage that allows authentic… |
| 2026-12-17 23:21:12 | [CVE-2026-155361](https://nvd.nist.gov/vuln/detail/CVE-2026-155361) | Low | 2.0 | Slackdump 3.0.3 through 3.1.13 and 4.0.0 through 4.6.0 contains an improper link resolution vulnerability in the tools… |
| 2026-12-17 23:21:12 | [CVE-2026-155362](https://nvd.nist.gov/vuln/detail/CVE-2026-155362) | High | 8.5 | PyBioNetGen before 0.8.8 contains a code injection vulnerability in the SBML-to-BNGL atomizer that allows attackers to… |
| 2026-12-17 23:21:12 | [CVE-2026-155363](https://nvd.nist.gov/vuln/detail/CVE-2026-155363) | High | 8.5 | kafe2 through 2.11.0 contains an incomplete denylist vulnerability in _parse_function() in yaml_drepr.py that allows at… |
| 2026-12-17 23:21:13 | [CVE-2026-155364](https://nvd.nist.gov/vuln/detail/CVE-2026-155364) | High | 8.5 | Ethoscopy before 3.0.1 contains a code injection vulnerability in load_ethoscope_metadata() and load_ethoscope_light_sc… |
| 2026-12-17 23:21:13 | [CVE-2026-155365](https://nvd.nist.gov/vuln/detail/CVE-2026-155365) | High | 8.5 | ComfyUI-Apt_Preset before 9.2.11 contains an eval injection vulnerability in the math_calculate node, which passes the… |
| 2026-12-17 23:21:13 | [CVE-2026-155366](https://nvd.nist.gov/vuln/detail/CVE-2026-155366) | High | 8.7 | nonebot-plugin-calc24 before 1.3.15 contains an eval injection vulnerability in xj_calc24.calc_b_main() that allows cha… |
| 2026-12-17 23:21:13 | [CVE-2026-155367](https://nvd.nist.gov/vuln/detail/CVE-2026-155367) | High | 8.5 | EleutherAI lm-evaluation-harness 0.4.7 through 0.4.13 contains a code injection vulnerability in the SCORE math grader,… |
| 2026-12-17 23:21:13 | [CVE-2026-155368](https://nvd.nist.gov/vuln/detail/CVE-2026-155368) | High | 7.2 | Prowler 5.8.0 through 5.55.0 contains a missing authorization vulnerability in Lighthouse AI viewsets that declare no r… |
| 2026-12-17 23:21:14 | [CVE-2026-155369](https://nvd.nist.gov/vuln/detail/CVE-2026-155369) | High | 7.1 | Rocket.Chat before 9.0.0 contains a NoSQL injection vulnerability that allows authenticated users with manage-own integ… |
| 2026-12-17 23:21:14 | [CVE-2026-155370](https://nvd.nist.gov/vuln/detail/CVE-2026-155370) | High | 7.0 | Network UPS Tools (NUT) through 2.8.5 contains a heap out-of-bounds write vulnerability in HIDParse() in drivers/hidpar… |
| 2026-12-17 23:21:14 | [CVE-2026-155371](https://nvd.nist.gov/vuln/detail/CVE-2026-155371) | High | 7.1 | SuiteCRM before 7.15.3 and 8.x before 8.10.3 contains an SQL injection vulnerability in AOR_Report::build_report_query_… |
| 2026-12-17 23:21:14 | [CVE-2026-155372](https://nvd.nist.gov/vuln/detail/CVE-2026-155372) | High | 7.1 | SuiteCRM before 7.15.3 and 8.x before 8.10.3 contains an sql injection vulnerability in AOR_Report::build_report_query_… |
| 2026-12-18 00:17:46 | [CVE-2026-134905](https://nvd.nist.gov/vuln/detail/CVE-2026-134905) | Critical | 9.3 | Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT ships with hard-coded credentials for the administrative interface, including the… |
| 2026-12-18 00:17:46 | [CVE-2026-138271](https://nvd.nist.gov/vuln/detail/CVE-2026-138271) | Medium | 4.3 | In Revive Adserver through 6.1.0, the Ad Network VAST URL of Inline Network Video Ad banners is placed in a CDATA secti… |
| 2026-12-18 00:17:46 | [CVE-2026-138272](https://nvd.nist.gov/vuln/detail/CVE-2026-138272) | Medium | 5.4 | In Revive Adserver through 6.1.0, a legacy code path in tracker-edit.php loads a tracker using the advertiser ID suppli… |
| 2026-12-18 00:17:46 | [CVE-2026-142705](https://nvd.nist.gov/vuln/detail/CVE-2026-142705) | High | 8.7 | Release 0.77.4 added two gRPC methods for the remote filestore, FSWriteBuffer and FSDelete. Their permission check list… |
| 2026-12-18 00:17:46 | [CVE-2026-142765](https://nvd.nist.gov/vuln/detail/CVE-2026-142765) | High | 8.2 | Hinemos provided by NTT DATA INTELLILINK Corporation contains an improper authentication vulnerability, which may allow… |
| 2026-12-18 00:17:47 | [CVE-2026-144285](https://nvd.nist.gov/vuln/detail/CVE-2026-144285) | Critical | 9.3 | Netis Systems MW5360 Router contains a hidden, undocumented function in its web management interface, which could allow… |
| 2026-12-18 00:17:47 | [CVE-2026-146410](https://nvd.nist.gov/vuln/detail/CVE-2026-146410) | High | 7.1 | Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT contains an undocumented pre-authentication backdoor that allows an unauthenticat… |
| 2026-12-18 00:17:47 | [CVE-2026-149223](https://nvd.nist.gov/vuln/detail/CVE-2026-149223) | High | 7.2 | Exposure of Sensitive Information to an Unauthorized Actor (CWE-200) in QCOW2 cluster offset validation (QcowState::is_… |
| 2026-12-18 00:17:47 | [CVE-2026-155178](https://nvd.nist.gov/vuln/detail/CVE-2026-155178) | High | 8.6 | A vulnerability was found in DrayTek Vigor2960 1.5.1.6. This vulnerability affects the function app_guest_export of the… |
| 2026-12-18 00:17:47 | [CVE-2026-155180](https://nvd.nist.gov/vuln/detail/CVE-2026-155180) | Medium | 5.5 | A vulnerability was determined in DrayTek Vigor2960 1.5.1.6. This issue affects some unknown processing of the file mai… |
| 2026-12-18 00:17:48 | [CVE-2026-93702](https://nvd.nist.gov/vuln/detail/CVE-2026-93702) | Medium | 4.7 | In Revive Adserver through 6.1.0, the backcolor and bordercolor request parameters are reflected without escaping in th… |
| 2026-12-18 00:17:48 | [CVE-2026-93703](https://nvd.nist.gov/vuln/detail/CVE-2026-93703) | Low | 3.1 | In Revive Adserver through 6.1.0, the channels referenced in a banner's delivery rules are not validated when saved. An… |
| 2026-12-18 00:17:48 | [CVE-2026-93704](https://nvd.nist.gov/vuln/detail/CVE-2026-93704) | Medium | 4.3 | In Revive Adserver through 6.1.0, the website list of the report scope field is not filtered for advertiser users whose… |
| 2026-12-18 00:17:48 | [CVE-2026-93705](https://nvd.nist.gov/vuln/detail/CVE-2026-93705) | Medium | 4.3 | In Revive Adserver through 6.1.0, the API does not enforce some of the permissions that managers can grant or deny to a… |
| 2026-12-18 00:17:49 | [CVE-2026-93706](https://nvd.nist.gov/vuln/detail/CVE-2026-93706) | Medium | 4.2 | In Revive Adserver through 6.1.0, the access checks of a single request can be performed against different accounts, be… |
| 2026-12-18 00:17:49 | [CVE-2026-94551](https://nvd.nist.gov/vuln/detail/CVE-2026-94551) | High | 7.5 | nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network device… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
