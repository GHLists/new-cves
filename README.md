# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 11:19 UTC

New CVEs published between 2026-12-23 10:18 UTC and 2026-12-23 11:19 UTC.

[Full CSV](data/new-cves-2026-12-23T11-19-15-452615Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 11:18:06 | [CVE-2026-154966](https://nvd.nist.gov/vuln/detail/CVE-2026-154966) | Medium | 6.3 | Joomla Extension - storejextensions.org - Session ID disclosure in page source in GDPR extension 1.0.0-2.31.1 - The Sys… |
| 2026-12-23 11:18:06 | [CVE-2026-158531](https://nvd.nist.gov/vuln/detail/CVE-2026-158531) | Medium | 5.5 | A vulnerability has been found in eosphoros-ai DB-GPT up to 0.8.3. Affected by this vulnerability is the function db_co… |
| 2026-12-23 11:18:07 | [CVE-2026-158671](https://nvd.nist.gov/vuln/detail/CVE-2026-158671) | Medium | 5.3 | Missing Authorization vulnerability in Naked Cat Plugins (by Webdados) Multibanco, MB WAY, Credit card, Apple Pay, Goog… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
