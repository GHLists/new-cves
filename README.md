# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 02:19 UTC

New CVEs published between 2026-12-01 01:22 UTC and 2026-12-01 02:19 UTC.

[Full CSV](data/new-cves-2026-12-01T02-19-10-354396Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 02:18:02 | [CVE-2026-103657](https://nvd.nist.gov/vuln/detail/CVE-2026-103657) | High | 8.2 | A flaw was found in cloud-provider-kubevirt. This vulnerability allows an authenticated tenant administrator to interce… |
| 2026-12-01 02:18:02 | [CVE-2026-109099](https://nvd.nist.gov/vuln/detail/CVE-2026-109099) | Medium | 6.8 | A post-authentication cross-site request forgery (CSRF) vulnerability in the password change CGI program of Zyxel GS120… |
| 2026-12-01 02:18:02 | [CVE-2026-109100](https://nvd.nist.gov/vuln/detail/CVE-2026-109100) | Medium | 4.5 | A post-authentication buffer overflow vulnerability in the system name setting CGI program of Zyxel GS1200-5v3 switch f… |
| 2026-12-01 02:18:03 | [CVE-2026-139894](https://nvd.nist.gov/vuln/detail/CVE-2026-139894) | Medium | 5.3 | A vulnerability was found in davila7 claude-code-templates up to 1.29.6. The affected element is an unknown function of… |
| 2026-12-01 02:18:03 | [CVE-2026-139895](https://nvd.nist.gov/vuln/detail/CVE-2026-139895) | Low | 2.1 | A vulnerability was determined in itsourcecode Stock Management System 1.0. The impacted element is an unknown function… |
| 2026-12-01 02:18:04 | [CVE-2026-139978](https://nvd.nist.gov/vuln/detail/CVE-2026-139978) | Low | 2.1 | A vulnerability was determined in Statamic CMS up to 6.43.1. This issue affects the function Upload of the file src/Htt… |
| 2026-12-01 02:18:04 | [CVE-2026-140094](https://nvd.nist.gov/vuln/detail/CVE-2026-140094) | Critical | 9.9 | A flaw was found in openshift-apiserver. Incomplete authorization checks in the TemplateInstance instantiation mechanis… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
