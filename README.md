# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 12:22 UTC

New CVEs published between 2026-11-30 11:18 UTC and 2026-11-30 12:22 UTC.

[Full CSV](data/new-cves-2026-11-30T12-22-24-503923Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 12:18:00 | [CVE-2025-59850](https://nvd.nist.gov/vuln/detail/CVE-2025-59850) | Low | 1.6 | HCL CAMWorks is affected by an Insecure Binary Compilation vulnerability where an attacker could potentially reverse en… |
| 2026-11-30 12:18:02 | [CVE-2026-133637](https://nvd.nist.gov/vuln/detail/CVE-2026-133637) |  |  | Improper neutralization of special elements used in an expression language statement ('Expression Language Injection')… |
| 2026-11-30 12:18:02 | [CVE-2026-133638](https://nvd.nist.gov/vuln/detail/CVE-2026-133638) |  |  | Cross-site request forgery (CSRF) vulnerability in Apache Struts. If the application uses the Execute and Wait Intercep… |
| 2026-11-30 12:18:02 | [CVE-2026-133639](https://nvd.nist.gov/vuln/detail/CVE-2026-133639) |  |  | Improper neutralization of input during web page generation ('Cross-site Scripting') vulnerability in Apache Struts. If… |
| 2026-11-30 12:18:02 | [CVE-2026-133640](https://nvd.nist.gov/vuln/detail/CVE-2026-133640) |  |  | Asymmetric resource consumption (amplification) vulnerability in Apache Struts. The fix released for CVE-2026-104712 in… |
| 2026-11-30 12:18:02 | [CVE-2026-133641](https://nvd.nist.gov/vuln/detail/CVE-2026-133641) |  |  | Asymmetric resource consumption (amplification) vulnerability in Apache Struts. When a request parameter is bound to an… |
| 2026-11-30 12:18:02 | [CVE-2026-133642](https://nvd.nist.gov/vuln/detail/CVE-2026-133642) |  |  | Interpretation conflict vulnerability in Apache Struts. When deciding which action a request invokes, Struts derived th… |
| 2026-11-30 12:18:02 | [CVE-2026-133643](https://nvd.nist.gov/vuln/detail/CVE-2026-133643) |  |  | Improper neutralization of input during web page generation ('Cross-site Scripting') vulnerability in Apache Struts. If… |
| 2026-11-30 12:18:02 | [CVE-2026-133644](https://nvd.nist.gov/vuln/detail/CVE-2026-133644) |  |  | Incorrect authorization vulnerability in Apache Struts. An action can restrict which HTTP methods it accepts with the H… |
| 2026-11-30 12:18:03 | [CVE-2026-138418](https://nvd.nist.gov/vuln/detail/CVE-2026-138418) | Low | 2.1 | A vulnerability was identified in youseries UReport up to 2.2.9. Impacted is the function service of the file ureport2-… |
| 2026-11-30 12:18:03 | [CVE-2026-138419](https://nvd.nist.gov/vuln/detail/CVE-2026-138419) | Low | 2.0 | A security flaw has been discovered in youseries UReport up to 2.2.9. The affected element is the function buildTitle o… |
| 2026-11-30 12:18:03 | [CVE-2026-138420](https://nvd.nist.gov/vuln/detail/CVE-2026-138420) | Low | 2.0 | A weakness has been identified in youseries UReport up to 2.2.9. The impacted element is the function buildExceptionMes… |
| 2026-11-30 12:18:04 | [CVE-2026-138421](https://nvd.nist.gov/vuln/detail/CVE-2026-138421) | Low | 2.0 | A security vulnerability has been detected in youseries UReport up to 2.2.9. This affects the function saveReportFile o… |
| 2026-11-30 12:18:04 | [CVE-2026-66991](https://nvd.nist.gov/vuln/detail/CVE-2026-66991) | Low | 3.1 | Cookie Missing HttpOnly and SameSite Attributes vulnerability affects HCL ZIE for Web as the the application sets sensi… |
| 2026-11-30 12:18:04 | [CVE-2026-67090](https://nvd.nist.gov/vuln/detail/CVE-2026-67090) | Low | 3.7 | HCL ZIE for Web is affected by an Inadequate Session Timeout vulnerability, as user sessions remain active after more t… |
| 2026-11-30 12:18:04 | [CVE-2026-67094](https://nvd.nist.gov/vuln/detail/CVE-2026-67094) | Low | 3.7 | HCL ZIE for Web is affected by an Autocomplete Enabled vulnerability. This could allow sensitive information, such as u… |
| 2026-11-30 12:18:05 | [CVE-2026-81069](https://nvd.nist.gov/vuln/detail/CVE-2026-81069) | Low | 2.5 | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Use of Insufficiently Random Va… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
