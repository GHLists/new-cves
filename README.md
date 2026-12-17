# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-17 00:18 UTC

New CVEs published between 2026-12-16 23:18 UTC and 2026-12-17 00:18 UTC.

[Full CSV](data/new-cves-2026-12-17T00-18-43-541924Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-17 00:18:33 | [CVE-2026-132405](https://nvd.nist.gov/vuln/detail/CVE-2026-132405) |  |  | A memory initialization issue was addressed with improved memory handling. This issue is fixed in iPadOS 26.7.4, macOS… |
| 2026-12-17 00:18:39 | [CVE-2026-145394](https://nvd.nist.gov/vuln/detail/CVE-2026-145394) |  |  | A logic issue was addressed with improved checks. This issue is fixed in iPadOS 26.7.4. An attacker in physical proximi… |
| 2026-12-17 00:18:41 | [CVE-2026-149332](https://nvd.nist.gov/vuln/detail/CVE-2026-149332) | High | 7.2 | Joomla Extension - joomboost.com - Path traversal and unrestricted file upload in documents in JoomCRM extension 1.0.0-… |
| 2026-12-17 00:18:41 | [CVE-2026-149333](https://nvd.nist.gov/vuln/detail/CVE-2026-149333) | Medium | 6.9 | Joomla Extension - joomboost.com - Improper validation of lead form submissions in JoomCRM extension 1.0.0-6.4.9 - Lead… |
| 2026-12-17 00:18:41 | [CVE-2026-149334](https://nvd.nist.gov/vuln/detail/CVE-2026-149334) | Critical | 9.2 | Joomla Extension - joomboost.com - SQL injection in lead notifier in JoomCRM extension 1.0.0-6.4.9 - The lead notifier… |
| 2026-12-17 00:18:41 | [CVE-2026-149338](https://nvd.nist.gov/vuln/detail/CVE-2026-149338) | Medium | 5.3 | Joomla Extension - joomboost.com - CSRF in data changing tasks in JoomCRM extension 1.0.0-6.4.9 - Tasks changing data i… |
| 2026-12-17 00:18:41 | [CVE-2026-149339](https://nvd.nist.gov/vuln/detail/CVE-2026-149339) | High | 8.6 | Joomla Extension - joomboost.com - Stored XSS in names, descriptions, social links and custom fields in JoomCRM extensi… |
| 2026-12-17 00:18:41 | [CVE-2026-14473](https://nvd.nist.gov/vuln/detail/CVE-2026-14473) | Medium | 4.8 | Baserow 2.2.2 contains a stored cross-site scripting vulnerability in the Application Builder Text element when configu… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
