# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 14:23 UTC

New CVEs published between 2026-12-31 13:20 UTC and 2026-12-31 14:23 UTC.

[Full CSV](data/new-cves-2026-12-31T14-23-23-423179Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-31 14:19:16 | [CVE-2026-130643](https://nvd.nist.gov/vuln/detail/CVE-2026-130643) | High | 7.7 | Missing Authorization vulnerability in Logo Yazılım Sanayi ve Ticaret A.Ş. Logo Pera allows Accessing Functionality Not… |
| 2026-12-31 14:19:16 | [CVE-2026-132120](https://nvd.nist.gov/vuln/detail/CVE-2026-132120) | High | 7.7 | Missing Authorization vulnerability in Logo Yazılım Sanayi ve Ticaret A.Ş. Logo Pera allows Accessing Functionality Not… |
| 2026-12-31 14:19:17 | [CVE-2026-160970](https://nvd.nist.gov/vuln/detail/CVE-2026-160970) | Medium | 5.3 | OATH Toolkit libpskc: values in a signed PSKC file can be changed without breaking the signature in 2.0.1-2.6.15 |
| 2026-12-31 14:19:17 | [CVE-2026-162426](https://nvd.nist.gov/vuln/detail/CVE-2026-162426) |  |  | Data::Dig versions before 1.001 for Perl allow a step that names a package to call any loaded function or CORE builtin… |
| 2026-12-31 14:19:17 | [CVE-2026-162488](https://nvd.nist.gov/vuln/detail/CVE-2026-162488) |  |  | Time::Local versions before 1.37 for Perl return a wrong epoch for a valid date after a call with an out-of-range or fr… |
| 2026-12-31 14:19:17 | [CVE-2026-162762](https://nvd.nist.gov/vuln/detail/CVE-2026-162762) | Medium | 5.5 | A vulnerability has been found in astro node-oembed up to 0.1.2. This issue affects the function fetch/discover/httpGet… |
| 2026-12-31 14:19:17 | [CVE-2026-162763](https://nvd.nist.gov/vuln/detail/CVE-2026-162763) | Medium | 5.5 | A vulnerability was found in gabceb node-metainspector up to 2.0.0. Impacted is the function fetch of the file index.js… |
| 2026-12-31 14:19:18 | [CVE-2026-162764](https://nvd.nist.gov/vuln/detail/CVE-2026-162764) | Medium | 5.5 | A vulnerability was determined in Dataelement Bisheng 2.6.0/2.6.0-fix/2.6.0-fix2/2.6.0-fix3. The affected element is an… |
| 2026-12-31 14:19:18 | [CVE-2026-162765](https://nvd.nist.gov/vuln/detail/CVE-2026-162765) | Low | 2.1 | A vulnerability was identified in Dataelement BiSheng 2.6.0-fix2/2.6.0-fix3/3.0.0/3.0.1/3.0.2. The impacted element is… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
