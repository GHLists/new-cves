# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 12:19 UTC

New CVEs published between 2026-12-23 11:19 UTC and 2026-12-23 12:19 UTC.

[Full CSV](data/new-cves-2026-12-23T12-19-36-505625Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 12:18:17 | [CVE-2026-123821](https://nvd.nist.gov/vuln/detail/CVE-2026-123821) | Critical | 9.2 | DRIMO CMS provides an alternative method of gaining access to the system. The functionality is executed every time a lo… |
| 2026-12-23 12:18:18 | [CVE-2026-123822](https://nvd.nist.gov/vuln/detail/CVE-2026-123822) | High | 8.7 | DRIMO CMS is vulnerable to SQL injection in the admin panel endpoint. Due to lack of proper input neutralization, the a… |
| 2026-12-23 12:18:18 | [CVE-2026-123823](https://nvd.nist.gov/vuln/detail/CVE-2026-123823) | Medium | 5.1 | DRIMO CMS allows unrestricted upload of PHP files through the photo upload feature in the page-content administration s… |
| 2026-12-23 12:18:18 | [CVE-2026-158532](https://nvd.nist.gov/vuln/detail/CVE-2026-158532) | Medium | 5.5 | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.3. This affects an unknown part of the file packages/db… |
| 2026-12-23 12:18:18 | [CVE-2026-158679](https://nvd.nist.gov/vuln/detail/CVE-2026-158679) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in BdThemes Pixel Gallery A… |
| 2026-12-23 12:18:19 | [CVE-2026-158711](https://nvd.nist.gov/vuln/detail/CVE-2026-158711) | Medium | 5.3 | Grimmory before 3.7.0 contains a path traversal vulnerability in the pattern-based library file move that allows users… |
| 2026-12-23 12:18:19 | [CVE-2026-158712](https://nvd.nist.gov/vuln/detail/CVE-2026-158712) | Medium | 5.3 | SeaweedFS through 4.59 contains a missing authorization vulnerability in the S3 API that allows authenticated users to… |
| 2026-12-23 12:18:19 | [CVE-2026-158713](https://nvd.nist.gov/vuln/detail/CVE-2026-158713) | High | 7.1 | SeaweedFS through 4.59 contains an incorrect authorization vulnerability in S3 object retention and legal hold that acc… |
| 2026-12-23 12:18:19 | [CVE-2026-158714](https://nvd.nist.gov/vuln/detail/CVE-2026-158714) | High | 8.7 | Magic before 24.5.15 contains an incorrect authorization vulnerability in the Hyperlambda sandbox whitelist that allows… |
| 2026-12-23 12:18:19 | [CVE-2026-158715](https://nvd.nist.gov/vuln/detail/CVE-2026-158715) | Medium | 6.9 | Dataverse before 6.13 contains a missing authorization vulnerability in the GET /api/access/fileCardImage/{fileId} endp… |
| 2026-12-23 12:18:20 | [CVE-2026-158717](https://nvd.nist.gov/vuln/detail/CVE-2026-158717) | Medium | 6.9 | Exment 4.1.0 through 6.2.23, 7.0.0 through 7.0.9, 7.1.0 through 7.1.6, 7.2.1 through 7.2.18, and 7.3.x before 7.3.16 co… |
| 2026-12-23 12:18:20 | [CVE-2026-158718](https://nvd.nist.gov/vuln/detail/CVE-2026-158718) | Medium | 5.3 | Harness (Gitness) 3.0.0-beta.9 through 3.3.0 contains a server-side request forgery vulnerability that allows authentic… |
| 2026-12-23 12:18:20 | [CVE-2026-158719](https://nvd.nist.gov/vuln/detail/CVE-2026-158719) | Medium | 5.3 | Scalar @scalar/api-reference before 1.76.0 contains a cross-site scripting vulnerability that allows attackers to injec… |
| 2026-12-23 12:18:20 | [CVE-2026-158720](https://nvd.nist.gov/vuln/detail/CVE-2026-158720) | High | 8.7 | valkey-search 1.1.0 through 1.3.0 contains an uncontrolled recursion vulnerability in src/expr/expr.cc that allows clie… |
| 2026-12-23 12:18:20 | [CVE-2026-158748](https://nvd.nist.gov/vuln/detail/CVE-2026-158748) | Medium | 4.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in BdThemes Pixel Gallery A… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
