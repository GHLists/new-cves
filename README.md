# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-10 01:18 UTC

New CVEs published between 2026-12-10 00:19 UTC and 2026-12-10 01:18 UTC.

[Full CSV](data/new-cves-2026-12-10T01-18-35-480961Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-10 01:17:36 | [CVE-2026-138608](https://nvd.nist.gov/vuln/detail/CVE-2026-138608) | High | 8.6 | Missing authorization in the RemoteUserService.getReadOnlyPluginConfig method in openEQUELLA allows any authenticated n… |
| 2026-12-10 01:17:36 | [CVE-2026-138609](https://nvd.nist.gov/vuln/detail/CVE-2026-138609) | High | 8.7 | Missing authorization in the RemoteTLEUserService.searchUsers method in openEQUELLA before 2026.1 allows any authentica… |
| 2026-12-10 01:17:36 | [CVE-2026-138612](https://nvd.nist.gov/vuln/detail/CVE-2026-138612) | High | 7.1 | A path traversal vulnerability in the IMS/SCORM package processing of openEQUELLA before 2026.1.1 allows authenticated… |
| 2026-12-10 01:17:36 | [CVE-2026-138613](https://nvd.nist.gov/vuln/detail/CVE-2026-138613) | High | 8.7 | Improper authorization in the REST entity-list API in openEQUELLA allows authenticated users to bypass entity-level acc… |
| 2026-12-10 01:17:37 | [CVE-2026-142369](https://nvd.nist.gov/vuln/detail/CVE-2026-142369) | Critical | 9.2 | Deserialization of Untrusted Data vulnerability in ChromicPDF.Plug in bitcrowd chromic_pdf allows an unauthenticated re… |
| 2026-12-10 01:17:37 | [CVE-2026-148954](https://nvd.nist.gov/vuln/detail/CVE-2026-148954) | High | 8.5 | A vulnerability was identified in D-Link DIR-816 1.01CNB04. The impacted element is the function check of the file /cgi… |
| 2026-12-10 01:17:37 | [CVE-2026-148955](https://nvd.nist.gov/vuln/detail/CVE-2026-148955) | Critical | 9.3 | A security flaw has been discovered in D-Link DIR-2150 1.06B01. This affects the function wfaStaCliCommand of the file… |
| 2026-12-10 01:17:37 | [CVE-2026-149043](https://nvd.nist.gov/vuln/detail/CVE-2026-149043) | Low | 1.9 | A vulnerability was determined in maoxiaoke mcp-media-processor up to 1.0.8. Affected is an unknown function of the fil… |
| 2026-12-10 01:17:38 | [CVE-2026-149044](https://nvd.nist.gov/vuln/detail/CVE-2026-149044) | Low | 1.9 | A security flaw has been discovered in ckvv mcp-server-music up to 0.0.2. Affected by this issue is the function osascr… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
