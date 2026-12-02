# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 14:20 UTC

New CVEs published between 2026-12-02 13:21 UTC and 2026-12-02 14:20 UTC.

[Full CSV](data/new-cves-2026-12-02T14-20-15-27151Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 14:17:08 | [CVE-2026-103154](https://nvd.nist.gov/vuln/detail/CVE-2026-103154) | High | 7.7 | HCL BigFix Service Management is affected by a Server-Side Request Forgery (SSRF) vulnerability in the api parameter of… |
| 2026-12-02 14:17:09 | [CVE-2026-104695](https://nvd.nist.gov/vuln/detail/CVE-2026-104695) | Critical | 9.8 | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in 3K Yazılım ve Bil… |
| 2026-12-02 14:17:10 | [CVE-2026-115868](https://nvd.nist.gov/vuln/detail/CVE-2026-115868) | Medium | 5.1 | An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. The `truncatechars_html`… |
| 2026-12-02 14:17:10 | [CVE-2026-119642](https://nvd.nist.gov/vuln/detail/CVE-2026-119642) | Medium | 5.1 | An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. The admin changelist allo… |
| 2026-12-02 14:17:10 | [CVE-2026-120369](https://nvd.nist.gov/vuln/detail/CVE-2026-120369) |  |  | Rejected reason: This CVE has been rejected at Upstream. Ref: https://bugzilla.samba.org/show_bug.cgi?id=16161#c10 |
| 2026-12-02 14:17:10 | [CVE-2026-120377](https://nvd.nist.gov/vuln/detail/CVE-2026-120377) |  |  | Rejected reason: This CVE has been rejected at Upstream. Ref: https://bugzilla.samba.org/show_bug.cgi?id=16169#c6 |
| 2026-12-02 14:17:11 | [CVE-2026-124827](https://nvd.nist.gov/vuln/detail/CVE-2026-124827) | High | 8.7 | An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. `django.contrib.gis.db.mo… |
| 2026-12-02 14:17:11 | [CVE-2026-125673](https://nvd.nist.gov/vuln/detail/CVE-2026-125673) | Medium | 6.3 | An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. `django.middleware.cache.… |
| 2026-12-02 14:17:11 | [CVE-2026-127929](https://nvd.nist.gov/vuln/detail/CVE-2026-127929) | Medium | 5.1 | An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. The admin changelist allo… |
| 2026-12-02 14:17:12 | [CVE-2026-132092](https://nvd.nist.gov/vuln/detail/CVE-2026-132092) | Critical | 9.3 | An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. The `range` and `in` look… |
| 2026-12-02 14:17:12 | [CVE-2026-132809](https://nvd.nist.gov/vuln/detail/CVE-2026-132809) | Medium | 6.9 | An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. `django.contrib.gis.gdal.… |
| 2026-12-02 14:17:12 | [CVE-2026-135114](https://nvd.nist.gov/vuln/detail/CVE-2026-135114) |  |  | Rejected reason: This CVE has been rejected at Upstream. Ref: https://bugzilla.samba.org/show_bug.cgi?id=16403#c12 |
| 2026-12-02 14:17:13 | [CVE-2026-136335](https://nvd.nist.gov/vuln/detail/CVE-2026-136335) | Medium | 6.3 | Joomla / WordPress Extension - acymailing.com - Subscriber account takeover via user synchronization in AcyMailing 6.1.… |
| 2026-12-02 14:17:15 | [CVE-2026-141982](https://nvd.nist.gov/vuln/detail/CVE-2026-141982) | Low | 2.1 | A security vulnerability has been detected in 1Panel-dev CordysCRM up to 1.9.7. This affects the function resetPassword… |
| 2026-12-02 14:17:15 | [CVE-2026-67095](https://nvd.nist.gov/vuln/detail/CVE-2026-67095) | Medium | 6.5 | HCL BigFix Service Management is affected by a Missing Email Verification vulnerability during account registration, wh… |
| 2026-12-02 14:17:16 | [CVE-2026-67108](https://nvd.nist.gov/vuln/detail/CVE-2026-67108) | Medium | 6.5 | HCL BigFix Service Management is affected by Weak Password Generation and Cleartext Transmission of Sensitive Informati… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
