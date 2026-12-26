# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 04:18 UTC

New CVEs published between 2026-12-26 03:20 UTC and 2026-12-26 04:18 UTC.

[Full CSV](data/new-cves-2026-12-26T04-18-48-16992Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 04:18:12 | [CVE-2026-131919](https://nvd.nist.gov/vuln/detail/CVE-2026-131919) | High | 7.5 | OpenStack Networking-Generic-Switch through 10.2.0 does not sanitize all inputs. By setting crafted network metadata, a… |
| 2026-12-26 04:18:13 | [CVE-2026-160127](https://nvd.nist.gov/vuln/detail/CVE-2026-160127) | High | 8.7 | wvp-GB28181-pro through v2.7.4-20260107 contains a missing authorization vulnerability in UserApiKeyController that all… |
| 2026-12-26 04:18:13 | [CVE-2026-160128](https://nvd.nist.gov/vuln/detail/CVE-2026-160128) | High | 8.7 | llm-d-router 0.4.0 through 1.1.0 contains an allocation of resources without limits vulnerability in pd-sidecar that al… |
| 2026-12-26 04:18:14 | [CVE-2026-160130](https://nvd.nist.gov/vuln/detail/CVE-2026-160130) | Medium | 5.3 | COROS Sport Watch and Bike Computer Firmware before 3.2108.0 contains a hard-coded credentials vulnerability in the Blu… |
| 2026-12-26 04:18:14 | [CVE-2026-160131](https://nvd.nist.gov/vuln/detail/CVE-2026-160131) | Critical | 9.3 | @smenikdov/libreoffice-convert before 1.0.6 contains an OS command injection vulnerability in convertWordFiles() that a… |
| 2026-12-26 04:18:14 | [CVE-2026-160132](https://nvd.nist.gov/vuln/detail/CVE-2026-160132) | High | 8.7 | css-select through 7.0.0 contains an inefficient algorithmic complexity vulnerability in the sibling() matcher in src/g… |
| 2026-12-26 04:18:14 | [CVE-2026-90666](https://nvd.nist.gov/vuln/detail/CVE-2026-90666) | Medium | 5.5 | Incorrect permission assignment for a critical resource in the Stellar Cyber Agent Sensor for Windows before 6.5.0 allo… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
