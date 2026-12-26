# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 00:20 UTC

New CVEs published between 2026-12-25 23:22 UTC and 2026-12-26 00:20 UTC.

[Full CSV](data/new-cves-2026-12-26T00-20-49-872979Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 00:18:26 | [CVE-2026-110355](https://nvd.nist.gov/vuln/detail/CVE-2026-110355) | Critical | 9.2 | In imperia CMS before 11.8.0, the unauthenticated cgi-bin/site_active.pl endpoint passes request parameters directly in… |
| 2026-12-26 00:18:27 | [CVE-2026-112890](https://nvd.nist.gov/vuln/detail/CVE-2026-112890) | Critical | 9.3 | InfoScale License Management Service (LMS) 9 before 9.2.0 allows OS command injection. |
| 2026-12-26 00:18:27 | [CVE-2026-124454](https://nvd.nist.gov/vuln/detail/CVE-2026-124454) | High | 8.1 | KDE Okular before 26.08.2 allows JavaScript code execution via a crafted PDF document because of a use-after-free. |
| 2026-12-26 00:18:27 | [CVE-2026-150061](https://nvd.nist.gov/vuln/detail/CVE-2026-150061) | Critical | 9.1 | Haivision (Aviwest) Streamhub before 4.4.9 allows remote command execution. Poor neutralization/sanitization of an inpu… |
| 2026-12-26 00:18:27 | [CVE-2026-150062](https://nvd.nist.gov/vuln/detail/CVE-2026-150062) | Critical | 9.8 | Aviwest (Haivision) Streamhub before 4.0.0 allows authentication bypass . A hardcoded value can be used to forge a JWT,… |
| 2026-12-26 00:18:28 | [CVE-2026-90649](https://nvd.nist.gov/vuln/detail/CVE-2026-90649) | Medium | 5.3 | YoSmart Raedius 2.0.6 through 2.2.x before 2.2.5.4 mishandles authorization for the "GET /api/project/{projectId}/plan"… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
