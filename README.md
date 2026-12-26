# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 16:22 UTC

New CVEs published between 2026-12-26 15:18 UTC and 2026-12-26 16:22 UTC.

[Full CSV](data/new-cves-2026-12-26T16-22-43-375636Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 16:19:26 | [CVE-2026-118506](https://nvd.nist.gov/vuln/detail/CVE-2026-118506) |  |  | MIME::Lite versions before 3.039 for Perl allow text in a message part to add MIME parts via a predictable multipart bo… |
| 2026-12-26 16:19:26 | [CVE-2026-118507](https://nvd.nist.gov/vuln/detail/CVE-2026-118507) |  |  | MIME::Lite versions before 3.039 for Perl allow header injection via line breaks in MIME attributes such as Filename an… |
| 2026-12-26 16:19:26 | [CVE-2026-118508](https://nvd.nist.gov/vuln/detail/CVE-2026-118508) |  |  | MIME::Lite versions before 3.039 for Perl allow CPU exhaustion via a Type without a slash matched as a regular expressi… |
| 2026-12-26 16:19:26 | [CVE-2026-118509](https://nvd.nist.gov/vuln/detail/CVE-2026-118509) |  |  | MIME::Lite versions before 3.039 for Perl send mail to an address hidden in a quoted display name when Mail::Address is… |
| 2026-12-26 16:19:26 | [CVE-2026-156693](https://nvd.nist.gov/vuln/detail/CVE-2026-156693) | Medium | 5.1 | Joomla Extension - hunyadi.info.hu - Path traversal in gallery folder handling in sigplus extension 1.0.0-1.5.0.309 - T… |
| 2026-12-26 16:19:26 | [CVE-2026-160078](https://nvd.nist.gov/vuln/detail/CVE-2026-160078) | Medium | 5.5 | A vulnerability was found in Lautaro Angelico WebEngine CMS up to 1.2.7. This vulnerability affects the function change… |
| 2026-12-26 16:19:27 | [CVE-2026-160301](https://nvd.nist.gov/vuln/detail/CVE-2026-160301) |  |  | Catalyst::Plugin::CSRFToken versions from 1.001 before 1.100 for Perl expose a stable CSRF token to a BREACH compressio… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
