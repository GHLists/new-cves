# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 22:18 UTC

New CVEs published between 2026-11-29 21:20 UTC and 2026-11-29 22:18 UTC.

[Full CSV](data/new-cves-2026-11-29T22-18-35-483871Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 22:18:15 | [CVE-2026-130488](https://nvd.nist.gov/vuln/detail/CVE-2026-130488) |  |  | PAGI::FastAPI versions from 1.0.0 before 1.4.0 for Perl serve requests without registered authentication or CSRF middle… |
| 2026-11-29 22:18:15 | [CVE-2026-138314](https://nvd.nist.gov/vuln/detail/CVE-2026-138314) | Low | 1.9 | A flaw has been found in RT-Thread up to 5.3.0. Affected by this issue is the function msix_table_remap of the file com… |
| 2026-11-29 22:18:15 | [CVE-2026-138315](https://nvd.nist.gov/vuln/detail/CVE-2026-138315) | Low | 2.1 | A vulnerability has been found in CodeAstro Student Management System 1.0.1. This affects an unknown part of the file s… |
| 2026-11-29 22:18:15 | [CVE-2026-138328](https://nvd.nist.gov/vuln/detail/CVE-2026-138328) | Low | 2.1 | A vulnerability was found in chenhg5 cc-connect up to 1.5.1-beta.3. This vulnerability affects the function handleUserM… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
