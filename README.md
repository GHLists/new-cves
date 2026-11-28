# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-28 17:20 UTC

New CVEs published between 2026-11-28 16:21 UTC and 2026-11-28 17:20 UTC.

[Full CSV](data/new-cves-2026-11-28T17-20-53-497378Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-28 17:16:43 | [CVE-2026-138074](https://nvd.nist.gov/vuln/detail/CVE-2026-138074) | Medium | 5.5 | A vulnerability was found in go-dev-frame sponge up to 1.16.1. The affected element is an unknown function of the file… |
| 2026-11-28 17:16:43 | [CVE-2026-138075](https://nvd.nist.gov/vuln/detail/CVE-2026-138075) | Medium | 5.5 | A vulnerability was determined in shopizer-ecommerce shopizer up to 3.2.5. The impacted element is an unknown function… |
| 2026-11-28 17:16:44 | [CVE-2026-138293](https://nvd.nist.gov/vuln/detail/CVE-2026-138293) | High | 8.3 | emailjs 3.2.0 before 5.0.4 contains an address parsing vulnerability in addressparser that allows attackers to inject h… |
| 2026-11-28 17:16:44 | [CVE-2026-138294](https://nvd.nist.gov/vuln/detail/CVE-2026-138294) | High | 8.7 | GPAC before 26.07.0 contains a path traversal vulnerability in the httpout filter that allows unauthenticated remote at… |
| 2026-11-28 17:16:44 | [CVE-2026-138295](https://nvd.nist.gov/vuln/detail/CVE-2026-138295) | Medium | 6.9 | Net-SNMP snmpd through 5.9.5.2 and 5.10.pre1 before 5.10.pre3 contains a heap out-of-bounds write vulnerability in view… |
| 2026-11-28 17:16:44 | [CVE-2026-138299](https://nvd.nist.gov/vuln/detail/CVE-2026-138299) | Medium | 5.7 | CherryTree through 1.7.3 contains a LaTeX rendering filter bypass vulnerability in _is_latex_text_safe() that allows at… |
| 2026-11-28 17:16:44 | [CVE-2026-138300](https://nvd.nist.gov/vuln/detail/CVE-2026-138300) | Medium | 4.8 | CherryTree through 1.7.3 contains a denial of service vulnerability that allows attackers to crash the application thro… |
| 2026-11-28 17:16:44 | [CVE-2026-138301](https://nvd.nist.gov/vuln/detail/CVE-2026-138301) | Medium | 6.8 | Assimp through 6.0.6 contains an integer overflow vulnerability in OgreBinarySerializer::ReadGeometryVertexBuffer that… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
