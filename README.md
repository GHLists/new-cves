# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-13 15:18 UTC

New CVEs published between 2026-12-13 14:18 UTC and 2026-12-13 15:18 UTC.

[Full CSV](data/new-cves-2026-12-13T15-18-31-351104Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-13 15:17:41 | [CVE-2026-150717](https://nvd.nist.gov/vuln/detail/CVE-2026-150717) | High | 7.1 | A security flaw has been discovered in PureVPN up to 7.2.1 on macOS. The impacted element is the function connectWithPa… |
| 2026-12-13 15:17:42 | [CVE-2026-150718](https://nvd.nist.gov/vuln/detail/CVE-2026-150718) | Low | 2.1 | A weakness has been identified in LibRaw up to 0.22.3. This affects the function selectCRXFrame of the file src/metadat… |
| 2026-12-13 15:17:43 | [CVE-2026-150719](https://nvd.nist.gov/vuln/detail/CVE-2026-150719) | Medium | 5.5 | A security vulnerability has been detected in chenfan0 fideo-live-record 1.1.0/2.0.0/2.1.0. This impacts the function s… |
| 2026-12-13 15:17:43 | [CVE-2026-150720](https://nvd.nist.gov/vuln/detail/CVE-2026-150720) | Medium | 5.5 | A vulnerability was detected in BlueBubblesApp bluebubbles-server 1.9.9. Affected is an unknown function of the compone… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
