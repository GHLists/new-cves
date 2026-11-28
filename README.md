# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-28 14:18 UTC

New CVEs published between 2026-11-28 13:21 UTC and 2026-11-28 14:18 UTC.

[Full CSV](data/new-cves-2026-11-28T14-18-59-469241Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-28 14:17:49 | [CVE-2026-138050](https://nvd.nist.gov/vuln/detail/CVE-2026-138050) | Medium | 5.5 | A weakness has been identified in OpenAirInterface oai-cn5g-udr up to 2.2.2. This vulnerability affects unknown code of… |
| 2026-11-28 14:17:50 | [CVE-2026-138051](https://nvd.nist.gov/vuln/detail/CVE-2026-138051) | Medium | 5.5 | A security vulnerability has been detected in OpenAirInterface oai-cn5g-upf up to 2.2.2. This issue affects the functio… |
| 2026-11-28 14:17:50 | [CVE-2026-138052](https://nvd.nist.gov/vuln/detail/CVE-2026-138052) | Medium | 5.5 | A vulnerability was detected in OpenAirInterface oai-cn5g-amf up to 2.2.2. Impacted is the function amf_sbi::discover_s… |
| 2026-11-28 14:17:50 | [CVE-2026-138255](https://nvd.nist.gov/vuln/detail/CVE-2026-138255) | Medium | 5.1 | ELADMIN through 2.7 contains an authorization bypass vulnerability in the user export endpoint that allows department-s… |
| 2026-11-28 14:17:51 | [CVE-2026-138256](https://nvd.nist.gov/vuln/detail/CVE-2026-138256) | High | 8.3 | Apprise before 1.12.0 contains an improper certificate validation vulnerability in NotifyEmail.send that ignores verify… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
