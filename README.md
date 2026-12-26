# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-26 13:20 UTC

New CVEs published between 2026-12-26 12:18 UTC and 2026-12-26 13:20 UTC.

[Full CSV](data/new-cves-2026-12-26T13-20-39-771805Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-26 13:18:00 | [CVE-2026-159325](https://nvd.nist.gov/vuln/detail/CVE-2026-159325) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in BdThemes Smart Admin Assistant smart-admin-assistant allows Cross Si… |
| 2026-12-26 13:18:01 | [CVE-2026-160203](https://nvd.nist.gov/vuln/detail/CVE-2026-160203) | High | 8.7 | The Indie Stone Project Zomboid before Build 42.23 contains a path traversal vulnerability in ServerSettings.saveSpawnP… |
| 2026-12-26 13:18:02 | [CVE-2026-160204](https://nvd.nist.gov/vuln/detail/CVE-2026-160204) | High | 8.5 | Muse Group MuseHub for Windows before 3.4.0 (2335) contains a local privilege escalation vulnerability in MuseHubUpdate… |
| 2026-12-26 13:18:02 | [CVE-2026-160205](https://nvd.nist.gov/vuln/detail/CVE-2026-160205) | Critical | 9.3 | dots.ocr through commit 36d7248 contains a code injection vulnerability in demo/demo_gradio_batch.py that allows unauth… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
