# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 00:18 UTC

New CVEs published between 2026-12-21 23:18 UTC and 2026-12-22 00:18 UTC.

[Full CSV](data/new-cves-2026-12-22T00-18-46-411223Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-21 23:18:57 | [CVE-2026-102336](https://nvd.nist.gov/vuln/detail/CVE-2026-102336) | Medium | 5.9 | Skilleton is a deterministic AI skill dependency management system for teams. In versions before 0.3.2, Skilleton prese… |
| 2026-12-21 23:18:57 | [CVE-2026-109078](https://nvd.nist.gov/vuln/detail/CVE-2026-109078) | Medium | 4.7 | The canva-recording custom protocol handler in the Canva for Mac and Canva for Windows desktop apps before 1.127.0 did… |
| 2026-12-21 23:19:02 | [CVE-2026-156522](https://nvd.nist.gov/vuln/detail/CVE-2026-156522) | Low | 1.9 | A flaw has been found in NousResearch hermes-agent up to 0.23.1. Impacted is the function fs_write_text of the file her… |
| 2026-12-21 23:19:02 | [CVE-2026-156922](https://nvd.nist.gov/vuln/detail/CVE-2026-156922) | High | 8.5 | Continue CLI through 1.5.47 contains an OS command injection vulnerability in the Search tool that allows attackers to… |
| 2026-12-21 23:19:03 | [CVE-2026-156923](https://nvd.nist.gov/vuln/detail/CVE-2026-156923) | High | 7.1 | Krayin CRM before 2.2.7 contains an insecure direct object reference vulnerability in the HandlesActivityTimeline index… |
| 2026-12-21 23:19:03 | [CVE-2026-156924](https://nvd.nist.gov/vuln/detail/CVE-2026-156924) | Medium | 5.3 | GlitchTip through 7.0.2 contains an information disclosure vulnerability that allows low-privileged members to read ale… |
| 2026-12-21 23:19:03 | [CVE-2026-156925](https://nvd.nist.gov/vuln/detail/CVE-2026-156925) | Critical | 9.3 | Ikaros 0.11.0 before 1.2.7 contains a missing authentication vulnerability that allows unauthenticated attackers to acc… |
| 2026-12-21 23:19:03 | [CVE-2026-156926](https://nvd.nist.gov/vuln/detail/CVE-2026-156926) | High | 8.7 | Ikaros 0.13.0 before 1.2.7 contains an incorrect authorization vulnerability in RequestAuthorizationManager.authTarget(… |
| 2026-12-21 23:19:03 | [CVE-2026-156927](https://nvd.nist.gov/vuln/detail/CVE-2026-156927) | High | 8.7 | Xastir through 2.2.6 contains a stack-based buffer overflow in doHash() in src/util.c that allows unauthenticated remot… |
| 2026-12-21 23:19:03 | [CVE-2026-156928](https://nvd.nist.gov/vuln/detail/CVE-2026-156928) | High | 8.7 | Xastir through 2.2.6 contains a NULL pointer dereference vulnerability in UDP_Server() in src/x_spider.c that allows re… |
| 2026-12-21 23:19:04 | [CVE-2026-156929](https://nvd.nist.gov/vuln/detail/CVE-2026-156929) | Medium | 6.9 | libLAS 1.7.0 through 1.8.1, when built with GDAL, contains a stack-based buffer overflow in CheckUTM() in src/gt_citati… |
| 2026-12-21 23:19:04 | [CVE-2026-156930](https://nvd.nist.gov/vuln/detail/CVE-2026-156930) | Medium | 6.9 | libLAS 1.7.0 through 1.8.1, when built with GDAL, contains a stack-based buffer overflow in CheckCitationKeyForStatePla… |
| 2026-12-21 23:19:04 | [CVE-2026-156931](https://nvd.nist.gov/vuln/detail/CVE-2026-156931) | Medium | 6.9 | libLAS 1.7.0 through 1.8.1, when built with GDAL, contains a stack-based buffer overflow in ImagineCitationTranslation(… |
| 2026-12-21 23:19:04 | [CVE-2026-156932](https://nvd.nist.gov/vuln/detail/CVE-2026-156932) | High | 8.5 | pywatershed through 3.0.0 contains an unsafe deserialization vulnerability in Control.from_yaml() and Model.model_dict_… |
| 2026-12-21 23:19:04 | [CVE-2026-156933](https://nvd.nist.gov/vuln/detail/CVE-2026-156933) | High | 8.5 | cif2ice before 0.4.2 contains an eval injection vulnerability in read_and_process() in cif2ice/read_cif.py that passes… |
| 2026-12-21 23:19:05 | [CVE-2026-156934](https://nvd.nist.gov/vuln/detail/CVE-2026-156934) | High | 8.5 | Crystals through 1.7.0 contains an eval injection vulnerability in CIFParser.sym_ops_from_equiv() in crystals/parsers.p… |
| 2026-12-21 23:19:05 | [CVE-2026-156935](https://nvd.nist.gov/vuln/detail/CVE-2026-156935) | Critical | 9.3 | SModelS before 3.3.0 contains an eval injection vulnerability in DatabaseServer.lookUpResult() that allows unauthentica… |
| 2026-12-21 23:19:05 | [CVE-2026-156936](https://nvd.nist.gov/vuln/detail/CVE-2026-156936) | High | 8.7 | liquidpy 0.10.0 before 0.10.4 contains a sandbox escape vulnerability in _get_prop() that allows template authors to by… |
| 2026-12-21 23:19:05 | [CVE-2026-156937](https://nvd.nist.gov/vuln/detail/CVE-2026-156937) | High | 8.5 | cmaqsatproc before 0.5.3 contains an eval injection vulnerability in griddesc() in cmaq.py that allows attackers to exe… |
| 2026-12-21 23:19:05 | [CVE-2026-156938](https://nvd.nist.gov/vuln/detail/CVE-2026-156938) | High | 8.5 | FinalCif through 182 contains an eval injection vulnerability in SymmetryElement._float() in finalcif/report/symm.py th… |
| 2026-12-21 23:19:06 | [CVE-2026-156939](https://nvd.nist.gov/vuln/detail/CVE-2026-156939) | High | 8.5 | Cogent3 through 2026.12.11 contains an unsafe deserialization vulnerability in FeatureMap.from_rich_dict() and deserial… |
| 2026-12-21 23:19:06 | [CVE-2026-156940](https://nvd.nist.gov/vuln/detail/CVE-2026-156940) | Medium | 5.3 | Frappe ERPNext before 15.124.2 and 16.x before 16.53.0 contains a missing authorization vulnerability in the whiteliste… |
| 2026-12-21 23:19:06 | [CVE-2026-156941](https://nvd.nist.gov/vuln/detail/CVE-2026-156941) | Medium | 5.3 | Frappe ERPNext 15.12.0 before 15.124.2 and 16.x before 16.53.0 contains a missing authorization vulnerability in the wh… |
| 2026-12-21 23:19:06 | [CVE-2026-156942](https://nvd.nist.gov/vuln/detail/CVE-2026-156942) | Medium | 5.1 | Frappe ERPNext before 15.124.2 and 16.x before 16.53.0 contains a stored cross-site scripting vulnerability in the task… |
| 2026-12-21 23:19:06 | [CVE-2026-156943](https://nvd.nist.gov/vuln/detail/CVE-2026-156943) | Medium | 5.1 | Frappe ERPNext before 15.124.2 and 16.53.0 contains a stored cross-site scripting vulnerability in the gantt_custom_pop… |
| 2026-12-21 23:19:07 | [CVE-2026-156944](https://nvd.nist.gov/vuln/detail/CVE-2026-156944) | Medium | 5.3 | Frappe ERPNext 16.18.0 before 16.53.0 contains a missing authorization vulnerability in the whitelisted PurchaseOrder.u… |
| 2026-12-21 23:19:07 | [CVE-2026-156945](https://nvd.nist.gov/vuln/detail/CVE-2026-156945) | Medium | 5.3 | Frappe ERPNext 16.x before 16.54.0 contains a missing authorization vulnerability in the SalesOrder.create_delivery_sch… |
| 2026-12-21 23:19:07 | [CVE-2026-156946](https://nvd.nist.gov/vuln/detail/CVE-2026-156946) | Medium | 5.1 | Frappe HRMS 16.8.0 before 16.61.0 contains a stored cross-site scripting vulnerability in get_employee_profile_card(),… |
| 2026-12-21 23:19:07 | [CVE-2026-156947](https://nvd.nist.gov/vuln/detail/CVE-2026-156947) | Medium | 5.1 | Frappe HRMS through 15.64.13 and 16.x before 16.61.0 contains a stored cross-site scripting vulnerability in the hrms/w… |
| 2026-12-21 23:19:08 | [CVE-2026-156948](https://nvd.nist.gov/vuln/detail/CVE-2026-156948) | Medium | 5.1 | Frappe ERPNext before 15.124.2 and 16.x before 16.53.0 contains a stored cross-site scripting vulnerability in the BOM… |
| 2026-12-21 23:19:08 | [CVE-2026-156949](https://nvd.nist.gov/vuln/detail/CVE-2026-156949) | Medium | 5.1 | Frappe ERPNext through 15.129.3 and 16.x through 16.64.0 contains a stored cross-site scripting vulnerability that allo… |
| 2026-12-21 23:19:08 | [CVE-2026-156950](https://nvd.nist.gov/vuln/detail/CVE-2026-156950) | Medium | 5.3 | Frappe ERPNext before 15.125.0 and 16.x before 16.52.0 contains a missing authorization vulnerability in the whiteliste… |
| 2026-12-21 23:19:08 | [CVE-2026-156951](https://nvd.nist.gov/vuln/detail/CVE-2026-156951) | Medium | 5.1 | Semantic MediaWiki 2.1.0 before 7.5.0 contains a stored cross-site scripting vulnerability in RecordValue and Reference… |
| 2026-12-21 23:19:08 | [CVE-2026-156952](https://nvd.nist.gov/vuln/detail/CVE-2026-156952) | High | 8.7 | Semantic MediaWiki 2.5.0 before 7.5.0 contains an inefficient algorithmic complexity vulnerability in the legacy #ask q… |
| 2026-12-21 23:19:09 | [CVE-2026-156953](https://nvd.nist.gov/vuln/detail/CVE-2026-156953) | Medium | 5.1 | Semantic MediaWiki 3.1.0 before 7.5.0 contains a stored cross-site scripting vulnerability in PropertyPage::getHtml() t… |
| 2026-12-21 23:19:09 | [CVE-2026-156954](https://nvd.nist.gov/vuln/detail/CVE-2026-156954) | Medium | 5.1 | Semantic MediaWiki 2.5.0 before 7.5.0 contains a stored cross-site scripting vulnerability in ReferenceValueFormatter t… |
| 2026-12-21 23:19:09 | [CVE-2026-156955](https://nvd.nist.gov/vuln/detail/CVE-2026-156955) | Medium | 5.1 | Semantic MediaWiki 3.0.0 before 7.5.0 contains a stored cross-site scripting vulnerability in the ext.smw.deferred modu… |
| 2026-12-21 23:19:09 | [CVE-2026-156956](https://nvd.nist.gov/vuln/detail/CVE-2026-156956) | High | 8.7 | Bowser 2.8.0 before 2.15.0 contains an inefficient regular expression complexity vulnerability in the Firefox on iPad r… |
| 2026-12-21 23:19:09 | [CVE-2026-156957](https://nvd.nist.gov/vuln/detail/CVE-2026-156957) | Medium | 5.1 | Forgejo through 15.0.14, 16.0.7, and 17.0.4 contains an incorrect authorization vulnerability in CalculateTrustStatus()… |
| 2026-12-21 23:19:10 | [CVE-2026-156958](https://nvd.nist.gov/vuln/detail/CVE-2026-156958) | Medium | 6.9 | Novu before 3.20.0 contains an insufficient verification of data authenticity vulnerability in the webhook service that… |
| 2026-12-21 23:19:10 | [CVE-2026-156959](https://nvd.nist.gov/vuln/detail/CVE-2026-156959) | Medium | 6.8 | Yalqen before 0.5.21 contains an origin validation error that allows local HTML documents to access other local files b… |
| 2026-12-21 23:19:10 | [CVE-2026-156960](https://nvd.nist.gov/vuln/detail/CVE-2026-156960) | High | 7.1 | Sharp before 9.24.4 contains a path traversal vulnerability in ApiFormUploadThumbnailController::show() that lets authe… |
| 2026-12-21 23:19:10 | [CVE-2026-156961](https://nvd.nist.gov/vuln/detail/CVE-2026-156961) | Medium | 5.3 | Code16 Sharp 9.21.0 before 9.24.3 contains an authorization bypass vulnerability in UpdatePasskeyNameCommand that allow… |
| 2026-12-21 23:19:10 | [CVE-2026-156962](https://nvd.nist.gov/vuln/detail/CVE-2026-156962) | High | 7.1 | Code16 Sharp before 10.0.0 contains a path traversal vulnerability in UploadFormatter::fromFront() that allows authenti… |
| 2026-12-21 23:19:11 | [CVE-2026-156963](https://nvd.nist.gov/vuln/detail/CVE-2026-156963) | High | 8.4 | WebToApp before 2.8.2 contains an incorrect authorization vulnerability in the WtaExtBridge JavaScript interface that a… |
| 2026-12-21 23:19:11 | [CVE-2026-156964](https://nvd.nist.gov/vuln/detail/CVE-2026-156964) | Critical | 9.3 | Khoj 1.42.0 before 2.0.0 contains an insecure default configuration that exposes the computer service's VNC port 5900 o… |
| 2026-12-21 23:19:11 | [CVE-2026-156965](https://nvd.nist.gov/vuln/detail/CVE-2026-156965) | High | 7.1 | Wallabag before 2.6.18 and 2.7.0-alpha.2 contains an externally controlled reference vulnerability in EntriesExport::pr… |
| 2026-12-21 23:19:11 | [CVE-2026-156966](https://nvd.nist.gov/vuln/detail/CVE-2026-156966) | Medium | 5.1 | DeskcommCRM before 1.146.0 contains a server-side request forgery vulnerability that allows organization administrators… |
| 2026-12-21 23:19:12 | [CVE-2026-67441](https://nvd.nist.gov/vuln/detail/CVE-2026-67441) | High | 8.7 | FUXA is a web-based Process Visualization (SCADA/HMI/Dashboard) software. In versions before 1.3.2, FUXA registers stat… |
| 2026-12-21 23:19:12 | [CVE-2026-77434](https://nvd.nist.gov/vuln/detail/CVE-2026-77434) | Medium | 4.6 | Kiwi TCMS is an open source test management system. In versions 16.1 and earlier, Kiwi TCMS validates large, disk-backe… |
| 2026-12-21 23:19:12 | [CVE-2026-77435](https://nvd.nist.gov/vuln/detail/CVE-2026-77435) | High | 7.7 | Kiwi TCMS is an open source test management system. In versions 16.1 and earlier, Kiwi TCMS's Bug.details API checks a… |
| 2026-12-21 23:19:13 | [CVE-2026-77437](https://nvd.nist.gov/vuln/detail/CVE-2026-77437) | High | 8.5 | Kiwi TCMS is an open source test management system. In versions 16.1 and earlier, Kiwi TCMS API filters pass caller-sup… |
| 2026-12-21 23:19:13 | [CVE-2026-92858](https://nvd.nist.gov/vuln/detail/CVE-2026-92858) | High | 7.7 | Cavalry for Mac and Windows before 2.8.0 checked the full asset path for an allowed file extension but opened only the… |
| 2026-12-21 23:19:13 | [CVE-2026-94557](https://nvd.nist.gov/vuln/detail/CVE-2026-94557) | Medium | 5.5 | nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network device… |
| 2026-12-21 23:19:13 | [CVE-2026-97391](https://nvd.nist.gov/vuln/detail/CVE-2026-97391) | High | 8.8 | Pheditor is a single-file editor and file manager written in PHP. In versions 2.0.6 and earlier, Pheditor's terminal au… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
