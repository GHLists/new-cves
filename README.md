# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-30 03:19 UTC

New CVEs published between 2026-12-30 02:19 UTC and 2026-12-30 03:19 UTC.

[Full CSV](data/new-cves-2026-12-30T03-19-19-829568Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-30 02:20:53 | [CVE-2026-149301](https://nvd.nist.gov/vuln/detail/CVE-2026-149301) | Medium | 6.5 | Foxit PDF Editor for iOS does not adequately obtain user consent for data submissions initiated by PDF JavaScript. A sp… |
| 2026-12-30 02:20:53 | [CVE-2026-149302](https://nvd.nist.gov/vuln/detail/CVE-2026-149302) | Low | 3.7 | A cross-site request forgery (CSRF) vulnerability in Foxit PDF Editor for iOS Wi-Fi Transfer allows a remote attacker t… |
| 2026-12-30 02:20:53 | [CVE-2026-152110](https://nvd.nist.gov/vuln/detail/CVE-2026-152110) | Medium | 6.8 | Foxit PDF Editor for Android contains a path traversal vulnerability in document handling that can allow a malicious ap… |
| 2026-12-30 02:20:54 | [CVE-2026-161587](https://nvd.nist.gov/vuln/detail/CVE-2026-161587) | Medium | 5.3 | A vulnerability has been found in devopspolis secrets-replicator up to 0.6.0. Affected by this vulnerability is an unkn… |
| 2026-12-30 02:20:54 | [CVE-2026-161588](https://nvd.nist.gov/vuln/detail/CVE-2026-161588) | Medium | 5.5 | A vulnerability was found in Dataease SQLBot up to 1.10.1/1.10.2/1.10.3/1.10.4. Affected by this issue is the function… |
| 2026-12-30 02:20:54 | [CVE-2026-161589](https://nvd.nist.gov/vuln/detail/CVE-2026-161589) | Medium | 5.5 | A vulnerability was determined in Dataease SQLBot 1.10.4. This affects the function getApp of the file backend/apps/sys… |
| 2026-12-30 02:20:55 | [CVE-2026-161590](https://nvd.nist.gov/vuln/detail/CVE-2026-161590) | Low | 2.1 | A vulnerability was identified in Dataease SQLBot up to 1.10.4. This vulnerability affects the function option_user of… |
| 2026-12-30 02:20:55 | [CVE-2026-162317](https://nvd.nist.gov/vuln/detail/CVE-2026-162317) | High | 8.2 | The OneAPI has an Inadequate Encryption Strength vulnerability. Unauthenticated remote attackers can capture the networ… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
