# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 11:18 UTC

New CVEs published between 2026-12-04 10:18 UTC and 2026-12-04 11:18 UTC.

[Full CSV](data/new-cves-2026-12-04T11-18-55-428108Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 11:17:15 | [CVE-2026-113585](https://nvd.nist.gov/vuln/detail/CVE-2026-113585) | Medium | 4.6 | proCertum SmartSign for Windows leaks NTLM credentials because it automatically dereferences untrusted external referen… |
| 2026-12-04 11:17:17 | [CVE-2026-140849](https://nvd.nist.gov/vuln/detail/CVE-2026-140849) |  |  | Multiple malformed-packet handling vulnerabilities exist in a number of Nokia SR OS control-plane protocols (BGP-LS, BG… |
| 2026-12-04 11:17:18 | [CVE-2026-141072](https://nvd.nist.gov/vuln/detail/CVE-2026-141072) |  |  | Rejected reason: Not a valid vulnerability. |
| 2026-12-04 11:17:18 | [CVE-2026-141073](https://nvd.nist.gov/vuln/detail/CVE-2026-141073) |  |  | Rejected reason: Not a valid vulnerability. |
| 2026-12-04 11:17:18 | [CVE-2026-144466](https://nvd.nist.gov/vuln/detail/CVE-2026-144466) | Medium | 5.3 | Dolibarr ERP CRM 21.0.0 before 24.0.0 contains an incorrect authorization vulnerability in Form::selectForFormsList() i… |
| 2026-12-04 11:17:18 | [CVE-2026-144467](https://nvd.nist.gov/vuln/detail/CVE-2026-144467) | High | 8.6 | Dolibarr ERP CRM 6.0.0 before 24.0.0 contains an insecure direct object reference vulnerability in htdocs/user/bank.php… |
| 2026-12-04 11:17:18 | [CVE-2026-144498](https://nvd.nist.gov/vuln/detail/CVE-2026-144498) | Low | 2.3 | Dolibarr ERP CRM 11.0.0 before 24.0.0 contains a stored cross-site scripting vulnerability in showDirectPublicLink() in… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
