# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 04:19 UTC

New CVEs published between 2026-12-01 03:21 UTC and 2026-12-01 04:19 UTC.

[Full CSV](data/new-cves-2026-12-01T04-19-39-302575Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 04:17:18 | [CVE-2026-119000](https://nvd.nist.gov/vuln/detail/CVE-2026-119000) | Medium | 5.0 | DoS vulnerability in the image codec module. Impact: Successful exploitation of this vulnerability may affect availabil… |
| 2026-12-01 04:17:18 | [CVE-2026-119001](https://nvd.nist.gov/vuln/detail/CVE-2026-119001) | High | 8.4 | OOB write vulnerability in the image processing module. Impact: Successful exploitation of this vulnerability may affec… |
| 2026-12-01 04:17:18 | [CVE-2026-119002](https://nvd.nist.gov/vuln/detail/CVE-2026-119002) | High | 8.4 | OOB read vulnerability in the image processing module. Impact: Successful exploitation of this vulnerability may affect… |
| 2026-12-01 04:17:18 | [CVE-2026-119010](https://nvd.nist.gov/vuln/detail/CVE-2026-119010) | Medium | 5.3 | Race condition vulnerability in the DSoftBus module. Impact: Successful exploitation of this vulnerability will affect… |
| 2026-12-01 04:17:18 | [CVE-2026-121474](https://nvd.nist.gov/vuln/detail/CVE-2026-121474) | Low | 3.3 | A flaw was found in sequoia-net. When inserting a certificate into a Web Key Directory (WKD) or creating a policy file,… |
| 2026-12-01 04:17:19 | [CVE-2026-121475](https://nvd.nist.gov/vuln/detail/CVE-2026-121475) | Low | 3.8 | A flaw was found in openpgp-cert-d. When acquiring a write lock, the application opens and truncates the lock file with… |
| 2026-12-01 04:17:19 | [CVE-2026-121476](https://nvd.nist.gov/vuln/detail/CVE-2026-121476) | Low | 3.8 | A flaw was found in openpgp-cert-d. When updating a certificate, the application opens the certificate file for writing… |
| 2026-12-01 04:17:19 | [CVE-2026-121477](https://nvd.nist.gov/vuln/detail/CVE-2026-121477) | Low | 3.8 | A flaw was found in openpgp-cert-d. When reading a certificate, the component opens and reads the certificate file with… |
| 2026-12-01 04:17:19 | [CVE-2026-139983](https://nvd.nist.gov/vuln/detail/CVE-2026-139983) | Medium | 5.5 | A vulnerability was identified in walinejs Waline up to 1.43.4. This issue affects some unknown processing. Such manipu… |
| 2026-12-01 04:17:20 | [CVE-2026-139984](https://nvd.nist.gov/vuln/detail/CVE-2026-139984) | Medium | 5.5 | A weakness has been identified in walinejs Waline up to 1.43.6. The affected element is an unknown function of the comp… |
| 2026-12-01 04:17:20 | [CVE-2026-140040](https://nvd.nist.gov/vuln/detail/CVE-2026-140040) | High | 8.6 | A vulnerability was detected in WAVLINK WL-WN530BE1-A M30BE1_V251117. The affected element is the function port_forward… |
| 2026-12-01 04:17:20 | [CVE-2026-140041](https://nvd.nist.gov/vuln/detail/CVE-2026-140041) | High | 8.5 | A flaw has been found in WAVLINK WL-WN530BE1-A M30BE1_V251117. The impacted element is the function FUN_0001f94c of the… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
