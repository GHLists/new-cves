# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 23:20 UTC

New CVEs published between 2026-12-26 22:18 UTC and 2026-12-26 23:20 UTC.

[Full CSV](data/new-cves-2026-12-26T23-20-06-427588Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 22:18:38 | [CVE-2026-160407](https://nvd.nist.gov/vuln/detail/CVE-2026-160407) | Medium | 5.1 | EMCP Tools before 3.23.5 and EMCP Lite before 1.0.20 contain an incorrect authorization vulnerability in the create-pos… |
| 2026-12-26 22:18:39 | [CVE-2026-160408](https://nvd.nist.gov/vuln/detail/CVE-2026-160408) | Medium | 6.9 | Maloja 3.2.5 before 3.2.13 contains a denial of service vulnerability in check_token() in maloja/apis/audioscrobbler_le… |
| 2026-12-26 22:18:39 | [CVE-2026-160409](https://nvd.nist.gov/vuln/detail/CVE-2026-160409) | Medium | 5.3 | railroad-diagrams 4.0.0 before 4.0.1 contains a cross-site scripting vulnerability in SvgElement.toString() that writes… |
| 2026-12-26 22:18:39 | [CVE-2026-160410](https://nvd.nist.gov/vuln/detail/CVE-2026-160410) | Medium | 5.3 | ReportGenerator before 5.6.4 contains a cross-site scripting vulnerability in HtmlRenderer.SummaryClass() and HtmlRende… |
| 2026-12-26 22:18:39 | [CVE-2026-160411](https://nvd.nist.gov/vuln/detail/CVE-2026-160411) | Medium | 5.1 | rumenx/php-sitemap before 1.2.0 contains an XML injection vulnerability in src/views/sitemapindex.php that outputs site… |
| 2026-12-26 22:18:40 | [CVE-2026-160412](https://nvd.nist.gov/vuln/detail/CVE-2026-160412) | High | 7.2 | Kan before 0.9.0 contains an authorization bypass vulnerability that allows workspace members to hijack other membershi… |
| 2026-12-26 22:18:40 | [CVE-2026-160413](https://nvd.nist.gov/vuln/detail/CVE-2026-160413) | High | 7.2 | Spug 4.0.0 through 4.1.2 contains a path traversal vulnerability in handle_data_upload() that allows authenticated user… |
| 2026-12-26 22:18:40 | [CVE-2026-160414](https://nvd.nist.gov/vuln/detail/CVE-2026-160414) | Critical | 9.3 | OpenSign through 3.3.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to log in… |
| 2026-12-26 22:18:40 | [CVE-2026-160415](https://nvd.nist.gov/vuln/detail/CVE-2026-160415) | Critical | 9.3 | Volumio before 4.264 contains an OS command injection vulnerability that allows unauthenticated attackers to invoke plu… |
| 2026-12-26 22:18:41 | [CVE-2026-160416](https://nvd.nist.gov/vuln/detail/CVE-2026-160416) | Medium | 6.3 | Bazarr 1.3.1 before 1.6.3-beta.11 contains a path traversal vulnerability in backup_download() that allows unauthentica… |
| 2026-12-26 22:18:41 | [CVE-2026-160417](https://nvd.nist.gov/vuln/detail/CVE-2026-160417) | Critical | 9.1 | xmlseclibs before 3.2.1 and 4.0.0 before 5.0.3 contains an improper signature verification vulnerability in XMLSecurity… |
| 2026-12-26 22:18:41 | [CVE-2026-160418](https://nvd.nist.gov/vuln/detail/CVE-2026-160418) | Medium | 5.3 | AIOStreams 2.37.0 before 2.38.0 contains an incorrect authorization vulnerability in join() in packages/server/src/part… |
| 2026-12-26 22:18:42 | [CVE-2026-160419](https://nvd.nist.gov/vuln/detail/CVE-2026-160419) | Medium | 6.9 | AIOStreams 2.34.0 before 2.39.0 contains an improper authentication vulnerability in the DELETE /api/v1/user/sessions r… |
| 2026-12-26 22:18:42 | [CVE-2026-160420](https://nvd.nist.gov/vuln/detail/CVE-2026-160420) | High | 8.7 | SoapyRemote before 0.5.5 contains an integer underflow vulnerability in the SoapyStreamEndpoint constructor that allows… |
| 2026-12-26 22:18:42 | [CVE-2026-160421](https://nvd.nist.gov/vuln/detail/CVE-2026-160421) | High | 8.7 | SoapyRemote before 0.5.5 contains a divide by zero vulnerability in the SoapyStreamEndpoint constructor that allows una… |
| 2026-12-26 23:17:58 | [CVE-2026-120363](https://nvd.nist.gov/vuln/detail/CVE-2026-120363) |  |  | Email::MIME versions from 1.943 before 1.955 for Perl return extra addresses from header_str for an encoded display nam… |
| 2026-12-26 23:17:59 | [CVE-2026-120603](https://nvd.nist.gov/vuln/detail/CVE-2026-120603) |  |  | Email::MIME versions before 1.955 for Perl collapse whitespace in folded Content-Type and Content-Disposition headers,… |
| 2026-12-26 23:17:59 | [CVE-2026-120604](https://nvd.nist.gov/vuln/detail/CVE-2026-120604) |  |  | Email::MIME versions before 1.955 for Perl do not return the content of message parts without headers, hiding it from f… |
| 2026-12-26 23:17:59 | [CVE-2026-120605](https://nvd.nist.gov/vuln/detail/CVE-2026-120605) |  |  | Email::MIME versions from 1.943 before 1.955 for Perl report malformed addresses as valid when the display name is enco… |
| 2026-12-26 23:17:59 | [CVE-2026-120606](https://nvd.nist.gov/vuln/detail/CVE-2026-120606) |  |  | Email::MIME versions before 1.955 for Perl allow CPU exhaustion via long runs of whitespace in header values. Email::MI… |
| 2026-12-26 23:17:59 | [CVE-2026-120607](https://nvd.nist.gov/vuln/detail/CVE-2026-120607) |  |  | Email::MIME versions before 1.955 for Perl return a file name invented for an earlier message part from the filename me… |
| 2026-12-26 23:17:59 | [CVE-2026-120608](https://nvd.nist.gov/vuln/detail/CVE-2026-120608) |  |  | Email::MIME versions before 1.955 for Perl decode RFC 2047 encoded words in Content-Type and Content-Transfer-Encoding… |
| 2026-12-26 23:17:59 | [CVE-2026-120609](https://nvd.nist.gov/vuln/detail/CVE-2026-120609) |  |  | Email::MIME versions before 1.955 for Perl accept any whitespace after a multipart boundary, hiding the content of mess… |
| 2026-12-26 23:18:00 | [CVE-2026-120610](https://nvd.nist.gov/vuln/detail/CVE-2026-120610) |  |  | Email::MIME versions before 1.955 for Perl allow memory exhaustion via large message parts in nested multipart messages… |
| 2026-12-26 23:18:00 | [CVE-2026-120614](https://nvd.nist.gov/vuln/detail/CVE-2026-120614) |  |  | Email::MIME::ContentType versions from 1.023 before 1.029 for Perl allow CPU exhaustion via long parameter values when… |
| 2026-12-26 23:18:00 | [CVE-2026-120615](https://nvd.nist.gov/vuln/detail/CVE-2026-120615) |  |  | Email::MIME versions before 1.955 for Perl do not recognise multipart delimiters after a bare carriage return, hiding m… |
| 2026-12-26 23:18:00 | [CVE-2026-120616](https://nvd.nist.gov/vuln/detail/CVE-2026-120616) |  |  | Email::MIME versions from 1.954 before 1.955 for Perl do not apply the MAX_PARTS limit to the whole message, allowing m… |
| 2026-12-26 23:18:00 | [CVE-2026-120617](https://nvd.nist.gov/vuln/detail/CVE-2026-120617) |  |  | Email::MIME::ContentType versions before 1.029 for Perl allow CPU exhaustion via headers with many parameters. Email::M… |
| 2026-12-26 23:18:00 | [CVE-2026-133554](https://nvd.nist.gov/vuln/detail/CVE-2026-133554) | High | 7.4 | Incorrect Authorization vulnerability in Ash.Policy.FilterCheck in ash-project ash allows an attacker who reaches an ac… |
| 2026-12-26 23:18:00 | [CVE-2026-140865](https://nvd.nist.gov/vuln/detail/CVE-2026-140865) | Medium | 5.9 | Incorrect Authorization vulnerability in the bulk create, update and destroy actions in ash-project ash allows an actor… |
| 2026-12-26 23:18:01 | [CVE-2026-147603](https://nvd.nist.gov/vuln/detail/CVE-2026-147603) | Medium | 5.9 | Improper Removal of Sensitive Information Before Storage or Transfer vulnerability in Ash.Actions.Read in ash-project a… |
| 2026-12-26 23:18:01 | [CVE-2026-147785](https://nvd.nist.gov/vuln/detail/CVE-2026-147785) | Medium | 5.9 | Incorrect Authorization vulnerability in Ash.Filter in ash-project ash allows an attacker who can pass a filter to Ash.… |
| 2026-12-26 23:18:01 | [CVE-2026-154051](https://nvd.nist.gov/vuln/detail/CVE-2026-154051) | Medium | 6.0 | Incorrect Authorization vulnerability in ash-project ash_json_api lets an API client filter the records of related and… |
| 2026-12-26 23:18:01 | [CVE-2026-154312](https://nvd.nist.gov/vuln/detail/CVE-2026-154312) | Low | 2.1 | Incorrect Authorization vulnerability in Ash.Type.Struct in ash-project ash allows an actor who runs a generic action,… |
| 2026-12-26 23:18:02 | [CVE-2026-155842](https://nvd.nist.gov/vuln/detail/CVE-2026-155842) | Medium | 5.9 | Incorrect Authorization vulnerability in Ash.Actions.Update.UpdateMany in ash-project ash allows an actor who may updat… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
