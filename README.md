# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 11:19 UTC

New CVEs published between 2026-12-01 10:20 UTC and 2026-12-01 11:19 UTC.

[Full CSV](data/new-cves-2026-12-01T11-19-02-688012Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 11:18:49 | [CVE-2026-114224](https://nvd.nist.gov/vuln/detail/CVE-2026-114224) | High | 8.5 | Command injection in the Package Manager service in Teltonika Networks RUTOS 7.08.2 before 7.26.0 (RUT, RUTX, RUTM, RUT… |
| 2026-12-01 11:18:50 | [CVE-2026-118787](https://nvd.nist.gov/vuln/detail/CVE-2026-118787) |  |  | A time-of-check to time-of-use (TOCTOU) race condition in NXP rpmsg-lite before v5.6.0 may allow a compromised peer cor… |
| 2026-12-01 11:18:50 | [CVE-2026-123053](https://nvd.nist.gov/vuln/detail/CVE-2026-123053) | High | 8.1 | UfiTerm implements a proprietary protocol that allows a connected server to transfer files and invoke executable progra… |
| 2026-12-01 11:18:51 | [CVE-2026-123054](https://nvd.nist.gov/vuln/detail/CVE-2026-123054) | High | 8.1 | Multiple UFI components download and execute software updates without validating the authenticity of the publisher cryp… |
| 2026-12-01 11:18:51 | [CVE-2026-123055](https://nvd.nist.gov/vuln/detail/CVE-2026-123055) | Medium | 6.6 | The RLE.Uncompress routine of the UfiTerm/UfiExplorer component does not properly validate output boundaries when decom… |
| 2026-12-01 11:18:51 | [CVE-2026-123056](https://nvd.nist.gov/vuln/detail/CVE-2026-123056) | Medium | 5.1 | Multiple TCP services listen on all interfaces without authentication on SmartCardServer. Attackers on the local networ… |
| 2026-12-01 11:18:51 | [CVE-2026-123057](https://nvd.nist.gov/vuln/detail/CVE-2026-123057) | Medium | 4.7 | OAuth authentication material was exposed in publicly accessible configuration files and installation packages, allowin… |
| 2026-12-01 11:18:51 | [CVE-2026-125166](https://nvd.nist.gov/vuln/detail/CVE-2026-125166) | High | 7.1 | The extension renders documentation files in the TYPO3 backend. It did not verify that a requested file lies inside the… |
| 2026-12-01 11:18:51 | [CVE-2026-125167](https://nvd.nist.gov/vuln/detail/CVE-2026-125167) | High | 7.7 | The extension links an existing backend user to an OAuth account when the username or e-mail address reported by the id… |
| 2026-12-01 11:18:51 | [CVE-2026-125168](https://nvd.nist.gov/vuln/detail/CVE-2026-125168) | High | 7.7 | The Keycloak resource server grants administrator rights to every new user, and with "overrideUser" enabled also to exi… |
| 2026-12-01 11:18:52 | [CVE-2026-129715](https://nvd.nist.gov/vuln/detail/CVE-2026-129715) | Critical | 9.5 | Authentication bypass due to implicit type conversion in phpMiniAdmin, versions 1.9.150108 through 1.9.240801, both inc… |
| 2026-12-01 11:18:52 | [CVE-2026-129771](https://nvd.nist.gov/vuln/detail/CVE-2026-129771) | Critical | 9.2 | The extension replaces the token check of the multisite backend login from the extension multisite_belogin. That login… |
| 2026-12-01 11:18:52 | [CVE-2026-134135](https://nvd.nist.gov/vuln/detail/CVE-2026-134135) |  |  | Deserialization of untrusted data vulnerability in Apache TinkerPop: gremlin-server, creating the potential for authent… |
| 2026-12-01 11:18:52 | [CVE-2026-125169](https://nvd.nist.gov/vuln/detail/CVE-2026-125169) | High | 7.7 | Disabled resource servers are only hidden from the login screen. Logins started directly with the request parameter "re… |
| 2026-12-01 11:18:53 | [CVE-2026-138235](https://nvd.nist.gov/vuln/detail/CVE-2026-138235) | High | 8.2 | Embedded relations did not evaluate the access rules, storage folders and record types of the related resource. Anyone… |
| 2026-12-01 11:18:53 | [CVE-2026-138236](https://nvd.nist.gov/vuln/detail/CVE-2026-138236) | High | 8.2 | Create and update responses returned the written record to callers who were allowed to write but not to read it. An upd… |
| 2026-12-01 11:18:53 | [CVE-2026-138237](https://nvd.nist.gov/vuln/detail/CVE-2026-138237) | High | 8.2 | Records restricted to frontend user groups, such as content elements or pages with access settings, were served to ever… |
| 2026-12-01 11:18:53 | [CVE-2026-138238](https://nvd.nist.gov/vuln/detail/CVE-2026-138238) | Medium | 6.0 | For requests with a language, ownership checks for update and delete were evaluated on the translation, while the defau… |
| 2026-12-01 11:18:53 | [CVE-2026-138239](https://nvd.nist.gov/vuln/detail/CVE-2026-138239) | High | 8.2 | Records created through a relation accepted all columns of the related table, including password, user group and enable… |
| 2026-12-01 11:18:53 | [CVE-2026-138240](https://nvd.nist.gov/vuln/detail/CVE-2026-138240) | High | 8.3 | Relation writes could reference inline child records and file references of other records, which moved them to the atta… |
| 2026-12-01 11:18:53 | [CVE-2026-138241](https://nvd.nist.gov/vuln/detail/CVE-2026-138241) | High | 8.2 | Columns restricted to the create operation could also be changed by any update, including file references and uploads.… |
| 2026-12-01 11:18:54 | [CVE-2026-138242](https://nvd.nist.gov/vuln/detail/CVE-2026-138242) | High | 7.6 | Invalid security role configurations, such as an owner role with arguments, were evaluated as a frontend group check an… |
| 2026-12-01 11:18:54 | [CVE-2026-138243](https://nvd.nist.gov/vuln/detail/CVE-2026-138243) | High | 8.2 | Virtual properties restricted to the detail view were also returned in list responses when the resource did not use col… |
| 2026-12-01 11:18:54 | [CVE-2026-138244](https://nvd.nist.gov/vuln/detail/CVE-2026-138244) | Critical | 9.2 | The pre-processors GenerateFileResource and GenerateUploadFile copy a file named in a record field into a storage. The… |
| 2026-12-01 11:18:54 | [CVE-2026-138245](https://nvd.nist.gov/vuln/detail/CVE-2026-138245) | High | 8.2 | The pre-processors GenerateFileResource and GenerateUploadFile copy a file named in a record field into a storage. The… |
| 2026-12-01 11:18:54 | [CVE-2026-138246](https://nvd.nist.gov/vuln/detail/CVE-2026-138246) | Medium | 6.9 | The pre-processors GenerateFileResource and GenerateUploadFile copy a file named in a record field into a storage. Any… |
| 2026-12-01 11:18:54 | [CVE-2026-138247](https://nvd.nist.gov/vuln/detail/CVE-2026-138247) | Medium | 5.3 | The pre-processors GenerateFileResource and GenerateUploadFile copy a file named in a record field into a storage. File… |
| 2026-12-01 11:18:54 | [CVE-2026-138248](https://nvd.nist.gov/vuln/detail/CVE-2026-138248) | High | 8.6 | The CSV data target wrote to any path inside the project and accepted any file type. A backend administrator could writ… |
| 2026-12-01 11:18:54 | [CVE-2026-138249](https://nvd.nist.gov/vuln/detail/CVE-2026-138249) | High | 8.6 | The console command t3import-export:convert-typoscript was available in the scheduler and wrote its output to any path.… |
| 2026-12-01 11:18:55 | [CVE-2026-138250](https://nvd.nist.gov/vuln/detail/CVE-2026-138250) | Medium | 6.0 | The extension provides backend modules to manage addresses and to find duplicate addresses. Names of address properties… |
| 2026-12-01 11:18:55 | [CVE-2026-138251](https://nvd.nist.gov/vuln/detail/CVE-2026-138251) | High | 7.2 | The extension derives the temporary folder of an upload from an identifier supplied by the client and validated this id… |
| 2026-12-01 11:18:55 | [CVE-2026-138252](https://nvd.nist.gov/vuln/detail/CVE-2026-138252) | High | 7.7 | The check for forbidden file extensions could be bypassed by appending a Windows NTFS alternate data stream marker to t… |
| 2026-12-01 11:18:55 | [CVE-2026-138253](https://nvd.nist.gov/vuln/detail/CVE-2026-138253) | Medium | 5.3 | The extension stores values submitted through forms that use its logging finisher and shows them in the record view of… |
| 2026-12-01 11:18:55 | [CVE-2026-139819](https://nvd.nist.gov/vuln/detail/CVE-2026-139819) | Medium | 6.1 | In Eclipse Mojarra versions 2.3.0 to 4.0.30, 4.1.0 to 4.1.21 and 5.0.0-M1 to 5.0.0-M13, the JavaScript string literal w… |
| 2026-12-01 11:18:55 | [CVE-2026-140261](https://nvd.nist.gov/vuln/detail/CVE-2026-140261) | Low | 2.1 | A security flaw has been discovered in SourceCodester Drug Recommendation System 1.0. Affected by this vulnerability is… |
| 2026-12-01 11:18:56 | [CVE-2026-140262](https://nvd.nist.gov/vuln/detail/CVE-2026-140262) | Medium | 5.5 | A weakness has been identified in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e795… |
| 2026-12-01 11:18:56 | [CVE-2026-140263](https://nvd.nist.gov/vuln/detail/CVE-2026-140263) | Critical | 9.3 | A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1640_B20260528. This affects the function sub_415… |
| 2026-12-01 11:18:56 | [CVE-2026-140267](https://nvd.nist.gov/vuln/detail/CVE-2026-140267) | Low | 2.1 | A vulnerability has been found in itsourcecode Stock Management System 1.0. Impacted is an unknown function of the file… |
| 2026-12-01 11:18:56 | [CVE-2026-140268](https://nvd.nist.gov/vuln/detail/CVE-2026-140268) | Low | 2.1 | A vulnerability was found in itsourcecode Stock Management System 1.0. The affected element is an unknown function of t… |
| 2026-12-01 11:18:56 | [CVE-2026-140269](https://nvd.nist.gov/vuln/detail/CVE-2026-140269) | Low | 2.1 | A vulnerability was determined in itsourcecode Stock Management System 1.0. The impacted element is an unknown function… |
| 2026-12-01 11:18:57 | [CVE-2026-140270](https://nvd.nist.gov/vuln/detail/CVE-2026-140270) | Low | 2.1 | A vulnerability was identified in itsourcecode Stock Management System 1.0. This affects an unknown function of the fil… |
| 2026-12-01 11:18:57 | [CVE-2026-140271](https://nvd.nist.gov/vuln/detail/CVE-2026-140271) | Low | 2.1 | A security flaw has been discovered in itsourcecode Stock Management System 1.0. This impacts an unknown function of th… |
| 2026-12-01 11:18:57 | [CVE-2026-140272](https://nvd.nist.gov/vuln/detail/CVE-2026-140272) | Low | 2.1 | A weakness has been identified in itsourcecode Stock Management System 1.0. Affected is an unknown function of the file… |
| 2026-12-01 11:18:57 | [CVE-2026-140884](https://nvd.nist.gov/vuln/detail/CVE-2026-140884) | Medium | 6.4 | A flaw was found in the first broker login flow of Keycloak, an identity and access management solution. The issue occu… |
| 2026-12-01 11:18:57 | [CVE-2026-141091](https://nvd.nist.gov/vuln/detail/CVE-2026-141091) | Critical | 9.3 | Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in GiveWP Seamless D… |
| 2026-12-01 11:18:57 | [CVE-2026-74249](https://nvd.nist.gov/vuln/detail/CVE-2026-74249) |  |  | Allocation of resources without limits or throttling vulnerability in Apache TinkerPop, which could be utilized in a Do… |
| 2026-12-01 11:18:58 | [CVE-2026-81070](https://nvd.nist.gov/vuln/detail/CVE-2026-81070) | Medium | 6.8 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Authentication vulner… |
| 2026-12-01 11:18:58 | [CVE-2026-81071](https://nvd.nist.gov/vuln/detail/CVE-2026-81071) | Low | 3.3 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authorization vulnerabi… |
| 2026-12-01 11:18:58 | [CVE-2026-90640](https://nvd.nist.gov/vuln/detail/CVE-2026-90640) |  |  | The SVG import filter in Apache OpenOffice versions through 4.1.16 allows a crafted document to read any local file wit… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
