# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 04:19 UTC

New CVEs published between 2026-12-02 03:19 UTC and 2026-12-02 04:19 UTC.

[Full CSV](data/new-cves-2026-12-02T04-19-49-268202Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 04:17:20 | [CVE-2026-110709](https://nvd.nist.gov/vuln/detail/CVE-2026-110709) | Medium | 5.4 | The Contact Form 7 Connector plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'name / email (a… |
| 2026-12-02 04:17:20 | [CVE-2026-111319](https://nvd.nist.gov/vuln/detail/CVE-2026-111319) | High | 7.2 | The AForms — Form Builder for Price Calculator & Cost Estimation plugin for WordPress is vulnerable to Stored Cross-Sit… |
| 2026-12-02 04:17:20 | [CVE-2026-120036](https://nvd.nist.gov/vuln/detail/CVE-2026-120036) | Medium | 6.4 | The Twenty Eleven Theme Extensions plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'custom-cs… |
| 2026-12-02 04:17:21 | [CVE-2026-123449](https://nvd.nist.gov/vuln/detail/CVE-2026-123449) | Medium | 6.5 | Velociraptor uses a DOM sanitizer to protect against XSS attacks. Vulnerable versions of Velociraptor used a weaker reg… |
| 2026-12-02 04:17:21 | [CVE-2026-130319](https://nvd.nist.gov/vuln/detail/CVE-2026-130319) | High | 8.8 | Velociraptor users usually need various permissions to call VQL plugins on the server from VQL notebooks. However sever… |
| 2026-12-02 04:17:21 | [CVE-2026-131841](https://nvd.nist.gov/vuln/detail/CVE-2026-131841) | High | 7.5 | The Blog Floating Button plugin for WordPress is vulnerable to time-based SQL Injection via the 'data (array keys)' par… |
| 2026-12-02 04:17:21 | [CVE-2026-132201](https://nvd.nist.gov/vuln/detail/CVE-2026-132201) | Medium | 5.4 | The Tooltips for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'author' parameter… |
| 2026-12-02 04:17:21 | [CVE-2026-132797](https://nvd.nist.gov/vuln/detail/CVE-2026-132797) | Medium | 4.9 | Velociraptor uses managed secrets to allow VQL queries to share credentials without revealing those credentials to user… |
| 2026-12-02 04:17:22 | [CVE-2026-135643](https://nvd.nist.gov/vuln/detail/CVE-2026-135643) | High | 7.5 | The Video Gallery – Vimeo and YouTube Gallery plugin for WordPress is vulnerable to time-based SQL Injection via the 'H… |
| 2026-12-02 04:17:22 | [CVE-2026-136486](https://nvd.nist.gov/vuln/detail/CVE-2026-136486) | High | 7.2 | The Widgetize Pages Light plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'sbm_title' paramet… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
