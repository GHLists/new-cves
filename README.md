# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-01 14:19 UTC

New CVEs published between 2027-01-01 13:18 UTC and 2027-01-01 14:19 UTC.

[Full CSV](data/new-cves-2027-01-01T14-19-20-334386Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-01 14:18:34 | [CVE-2026-148694](https://nvd.nist.gov/vuln/detail/CVE-2026-148694) | Medium | 5.3 | This vulnerability exists in the eMudhra emBridge due to improper validation of the Origin and Host headers. An unauthe… |
| 2027-01-01 14:18:35 | [CVE-2026-148695](https://nvd.nist.gov/vuln/detail/CVE-2026-148695) | Medium | 5.3 | This vulnerability exists in the eMudhra emBridge due to improper validation of the certificate Subject Common Name (CN… |
| 2027-01-01 14:18:35 | [CVE-2026-148696](https://nvd.nist.gov/vuln/detail/CVE-2026-148696) | High | 7.6 | This vulnerability exists in the eMudhra emBridge due to the presence of a hard-coded credentials, TLS server certifica… |
| 2027-01-01 14:18:42 | [CVE-2026-160013](https://nvd.nist.gov/vuln/detail/CVE-2026-160013) | Critical | 9.9 | Improper Control of Generation of Code ('Code Injection') vulnerability in Wasiliy Strecker Contest Gallery contest-gal… |
| 2027-01-01 14:18:48 | [CVE-2026-163877](https://nvd.nist.gov/vuln/detail/CVE-2026-163877) | High | 7.0 | Lunalytics through 0.10.23 contains an incorrect authorization vulnerability in server/middleware/user/permission/updat… |
| 2027-01-01 14:18:49 | [CVE-2026-163878](https://nvd.nist.gov/vuln/detail/CVE-2026-163878) | Medium | 5.3 | GNOME Evolution from 3.35.1 through 3.62.2 contains a NULL pointer dereference vulnerability in mail_part_vcard_save_cl… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
