# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 10:21 UTC

New CVEs published between 2026-12-28 09:18 UTC and 2026-12-28 10:21 UTC.

[Full CSV](data/new-cves-2026-12-28T10-21-54-722084Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 10:18:02 | [CVE-2026-157148](https://nvd.nist.gov/vuln/detail/CVE-2026-157148) | Medium | 5.3 | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Brainstorm Force SureFor… |
| 2026-12-28 10:18:02 | [CVE-2026-160041](https://nvd.nist.gov/vuln/detail/CVE-2026-160041) | Medium | 5.3 | A flaw has been found in jamebal jmal-cloud-server up to 2.16.10. This impacts the function MultipartUpload.resumeCache… |
| 2026-12-28 10:18:02 | [CVE-2026-61393](https://nvd.nist.gov/vuln/detail/CVE-2026-61393) |  |  | An improper privilege management vulnerability was discovered in CMM versions prior to 26.3.0.3 / 25.7.0.14. Successful… |
| 2026-12-28 10:18:02 | [CVE-2026-61394](https://nvd.nist.gov/vuln/detail/CVE-2026-61394) |  |  | An insufficiently protected credential vulnerability was discovered in CMM versions prior to 25.7.0.14 / CMM26.3.0.6. S… |
| 2026-12-28 10:18:02 | [CVE-2026-61395](https://nvd.nist.gov/vuln/detail/CVE-2026-61395) |  |  | A Key management weakness vulnerability discovered in CMM versions prior to CMM25.7.0.15/ CMM26.7.0.4. Successful explo… |
| 2026-12-28 10:18:03 | [CVE-2026-89170](https://nvd.nist.gov/vuln/detail/CVE-2026-89170) |  |  | A remote code execution vulnerability was discovered in NCOM version NCOM 24 FP3. A user with low privileges could pote… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
