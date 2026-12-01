# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 12:22 UTC

New CVEs published between 2026-12-01 11:19 UTC and 2026-12-01 12:22 UTC.

[Full CSV](data/new-cves-2026-12-01T12-22-03-714862Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 12:17:27 | [CVE-2026-107132](https://nvd.nist.gov/vuln/detail/CVE-2026-107132) | High | 7.2 | A command injection vulnerability exists in the device's SFTP functionality. Under certain conditions, a user with Serv… |
| 2026-12-01 12:17:27 | [CVE-2026-107133](https://nvd.nist.gov/vuln/detail/CVE-2026-107133) | High | 7.2 | A command injection vulnerability exists in the device's firmware update upload handler where commands embedded into th… |
| 2026-12-01 12:17:27 | [CVE-2026-107135](https://nvd.nist.gov/vuln/detail/CVE-2026-107135) | Medium | 5.3 | An unauthenticated endpoint exposes different responses based on the validity and status of specified user levels. This… |
| 2026-12-01 12:17:27 | [CVE-2026-107136](https://nvd.nist.gov/vuln/detail/CVE-2026-107136) | Medium | 5.9 | The product's firmware can be downloaded and inspected without authentication or device-specific protection mechanisms.… |
| 2026-12-01 12:17:27 | [CVE-2026-107138](https://nvd.nist.gov/vuln/detail/CVE-2026-107138) | Medium | 5.3 | The password change mechanism does not require verification of the current password before a new password is set. As a… |
| 2026-12-01 12:17:27 | [CVE-2026-107139](https://nvd.nist.gov/vuln/detail/CVE-2026-107139) | Medium | 6.5 | Authentication-related information is stored within the browser's local storage, potentially exposing credential-equiva… |
| 2026-12-01 12:17:27 | [CVE-2026-107140](https://nvd.nist.gov/vuln/detail/CVE-2026-107140) | Medium | 5.3 | Insufficient access control within the REST API allows unauthenticated users to access information through certain API… |
| 2026-12-01 12:17:27 | [CVE-2026-107141](https://nvd.nist.gov/vuln/detail/CVE-2026-107141) | Medium | 4.9 | Sensitive FTP and SFTP credentials stored within exported configuration files are insufficiently protected. An attacker… |
| 2026-12-01 12:17:28 | [CVE-2026-107142](https://nvd.nist.gov/vuln/detail/CVE-2026-107142) | Low | 3.5 | Insufficient validation of SFTP server authenticity could allow a man-in-the-middle attacker knowing the configured cre… |
| 2026-12-01 12:17:28 | [CVE-2026-107143](https://nvd.nist.gov/vuln/detail/CVE-2026-107143) | Low | 3.7 | Insufficient input validation within the TCP/IP snapshot trigger functionality could allow an authenticated attacker to… |
| 2026-12-01 12:17:28 | [CVE-2026-118788](https://nvd.nist.gov/vuln/detail/CVE-2026-118788) |  |  | Improper input validation in the virtqueue handling of NXP rpmsg-lite before v5.6.0 may allow a compromised peer core t… |
| 2026-12-01 12:17:29 | [CVE-2026-133348](https://nvd.nist.gov/vuln/detail/CVE-2026-133348) | High | 8.7 | Joomla Extension - joomdonation.com - Unauthenticated SQL injection in mass download in EDocman < 4.3 - Document IDs pa… |
| 2026-12-01 12:17:30 | [CVE-2026-133349](https://nvd.nist.gov/vuln/detail/CVE-2026-133349) | High | 8.7 | Joomla Extension - joomdonation.com - Unauthenticated document creation and overwrite in EDocman < 4.3 - The frontend d… |
| 2026-12-01 12:17:30 | [CVE-2026-133351](https://nvd.nist.gov/vuln/detail/CVE-2026-133351) | High | 8.7 | Joomla Extension - joomdonation.com - Access control bypass in document download in EDocman < 4.2 - A user-supplied req… |
| 2026-12-01 12:17:30 | [CVE-2026-133735](https://nvd.nist.gov/vuln/detail/CVE-2026-133735) | High | 7.1 | Joomla Extension - joomlacontenteditor.net - Stored XSS through forged editor placeholder attributes in Joomla Content… |
| 2026-12-01 12:17:31 | [CVE-2026-136330](https://nvd.nist.gov/vuln/detail/CVE-2026-136330) | High | 7.5 | Joomla Extension - joomlacontenteditor.net - XSS through forged editor placeholder attributes in inserted content in Jo… |
| 2026-12-01 12:17:31 | [CVE-2026-136337](https://nvd.nist.gov/vuln/detail/CVE-2026-136337) | High | 8.2 | Joomla Extension - joomdonation.com - Unauthenticated SQL injection in Title Slider module in EDocman < 4.3 - The helpe… |
| 2026-12-01 12:17:32 | [CVE-2026-136341](https://nvd.nist.gov/vuln/detail/CVE-2026-136341) | Medium | 6.3 | Joomla Extension - joomdonation.com - Exposure of bulk download archives in temporary folder in EDocman < 4.3 - ZIP arc… |
| 2026-12-01 12:17:32 | [CVE-2026-136342](https://nvd.nist.gov/vuln/detail/CVE-2026-136342) | High | 8.6 | Joomla Extension - joomdonation.com - Privilege escalation through database import in EDocman < 4.3 - The backend datab… |
| 2026-12-01 12:17:32 | [CVE-2026-136346](https://nvd.nist.gov/vuln/detail/CVE-2026-136346) | Medium | 6.9 | Joomla Extension - joomdonation.com - Exposure of AI service API key in public log file in EDocman < 4.3 - The AI summa… |
| 2026-12-01 12:17:32 | [CVE-2026-140577](https://nvd.nist.gov/vuln/detail/CVE-2026-140577) | Medium | 5.5 | A vulnerability was identified in Anurag-cod4fun Voting-System up to 40d49f5728c5936dd5bef9c91ba76a0c67b395f6. This vul… |
| 2026-12-01 12:17:32 | [CVE-2026-140578](https://nvd.nist.gov/vuln/detail/CVE-2026-140578) | Medium | 5.5 | A security flaw has been discovered in Anurag-cod4fun Voting-System up to 40d49f5728c5936dd5bef9c91ba76a0c67b395f6. Thi… |
| 2026-12-01 12:17:33 | [CVE-2026-140880](https://nvd.nist.gov/vuln/detail/CVE-2026-140880) |  |  | The fix for CVE-2026-91012, released in Apache Karaf 4.4.12, restricts the file a new configuration is written to so th… |
| 2026-12-01 12:17:33 | [CVE-2026-141173](https://nvd.nist.gov/vuln/detail/CVE-2026-141173) | High | 8.1 | A command injection vulnerability exists in the device's snapshot processing mechanism. Under specific runtime conditio… |
| 2026-12-01 12:17:33 | [CVE-2026-141180](https://nvd.nist.gov/vuln/detail/CVE-2026-141180) | Medium | 5.9 | A flaw was found in libmodulemd. When parsing a module metadata document containing a malformed build options entry, an… |
| 2026-12-01 12:17:34 | [CVE-2026-59110](https://nvd.nist.gov/vuln/detail/CVE-2026-59110) | High | 8.6 | The built-in FTP auto-update feature in WinLats 3.04 (winlats.exe) by SIA Assako Smart retrieves a replacement archive… |
| 2026-12-01 12:17:34 | [CVE-2026-81072](https://nvd.nist.gov/vuln/detail/CVE-2026-81072) | Low | 3.3 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Certificate Validatio… |
| 2026-12-01 12:17:34 | [CVE-2026-81073](https://nvd.nist.gov/vuln/detail/CVE-2026-81073) | Low | 3.3 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of For… |
| 2026-12-01 12:17:34 | [CVE-2026-81074](https://nvd.nist.gov/vuln/detail/CVE-2026-81074) | Low | 2.5 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Use After Free vulnerability. A… |
| 2026-12-01 12:17:35 | [CVE-2026-81075](https://nvd.nist.gov/vuln/detail/CVE-2026-81075) | High | 7.1 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Server-Side Request Forgery (SS… |
| 2026-12-01 12:17:35 | [CVE-2026-81076](https://nvd.nist.gov/vuln/detail/CVE-2026-81076) | Medium | 6.8 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Crit… |
| 2026-12-01 12:17:35 | [CVE-2026-81077](https://nvd.nist.gov/vuln/detail/CVE-2026-81077) | High | 7.7 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Incorrect Authorization vulner… |
| 2026-12-01 12:17:35 | [CVE-2026-81078](https://nvd.nist.gov/vuln/detail/CVE-2026-81078) | Medium | 6.2 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Crit… |
| 2026-12-01 12:17:35 | [CVE-2026-81079](https://nvd.nist.gov/vuln/detail/CVE-2026-81079) | High | 8.4 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of CRL… |
| 2026-12-01 12:17:35 | [CVE-2026-90468](https://nvd.nist.gov/vuln/detail/CVE-2026-90468) | Medium | 6.5 | The Quiz Cat – WordPress Quiz Plugin plugin for WordPress is vulnerable to generic SQL Injection via the 'meta_key' par… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
