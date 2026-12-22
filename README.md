# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 01:18 UTC

New CVEs published between 2026-12-22 00:18 UTC and 2026-12-22 01:18 UTC.

[Full CSV](data/new-cves-2026-12-22T01-18-49-447971Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 00:20:12 | [CVE-2026-102679](https://nvd.nist.gov/vuln/detail/CVE-2026-102679) | Medium | 6.5 | Kite is a Kubernetes dashboard. In versions from 0.6.9 through 0.14.0, Kite checks access to the pod or service named i… |
| 2026-12-22 00:20:13 | [CVE-2026-156581](https://nvd.nist.gov/vuln/detail/CVE-2026-156581) | High | 8.6 | A vulnerability was detected in TOTOLINK A3700R 9.1.2u.6322_20220609. This issue affects the function main of the file… |
| 2026-12-22 00:20:13 | [CVE-2026-156583](https://nvd.nist.gov/vuln/detail/CVE-2026-156583) | High | 8.5 | A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Impacted is the function setStaticDhcpRules of the file… |
| 2026-12-22 00:20:13 | [CVE-2026-156584](https://nvd.nist.gov/vuln/detail/CVE-2026-156584) | High | 8.6 | A vulnerability has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. The affected element is the function mac_del_sp… |
| 2026-12-22 00:20:14 | [CVE-2026-156585](https://nvd.nist.gov/vuln/detail/CVE-2026-156585) | Medium | 5.5 | A vulnerability was found in TOTOLINK A3700R 9.1.2u.6322_20220609. The impacted element is the function getCrpcConfig o… |
| 2026-12-22 01:18:07 | [CVE-2026-138610](https://nvd.nist.gov/vuln/detail/CVE-2026-138610) | High | 8.7 | An arbitrary file read vulnerability in the resource-serving servlets of openEQUELLA before 2026.2.0 allows unauthentic… |
| 2026-12-22 01:18:07 | [CVE-2026-138611](https://nvd.nist.gov/vuln/detail/CVE-2026-138611) | Medium | 5.1 | A missing authorization vulnerability in the file and thumbnail serving endpoints of openEQUELLA before 2026.2.0 allows… |
| 2026-12-22 01:18:07 | [CVE-2026-156586](https://nvd.nist.gov/vuln/detail/CVE-2026-156586) | High | 8.6 | A vulnerability was determined in TOTOLINK A3700R 9.1.2u.6322_20220609. This affects the function setWiFiScheduleCfg of… |
| 2026-12-22 01:18:08 | [CVE-2026-156587](https://nvd.nist.gov/vuln/detail/CVE-2026-156587) | Critical | 9.3 | A vulnerability was identified in TRENDnet TV-IP121W 1.1.1 Build 36. This impacts an unknown function. Such manipulatio… |
| 2026-12-22 01:18:08 | [CVE-2026-156588](https://nvd.nist.gov/vuln/detail/CVE-2026-156588) | Critical | 9.3 | A security flaw has been discovered in TRENDnet TEW-751DR 1.03B03. Affected is the function genacgi_main of the file /h… |
| 2026-12-22 01:18:08 | [CVE-2026-156589](https://nvd.nist.gov/vuln/detail/CVE-2026-156589) | Critical | 9.3 | A weakness has been identified in TRENDnet TV-IP751WIC 1.03.03. Affected by this vulnerability is the function landap_a… |
| 2026-12-22 01:18:09 | [CVE-2026-157019](https://nvd.nist.gov/vuln/detail/CVE-2026-157019) | Low | 2.1 | On the pages of a comment and of a bundle, Vulnerability-Lookup links the vulnerability identifiers (CVE, GHSA, PYSEC)… |
| 2026-12-22 01:18:09 | [CVE-2026-157021](https://nvd.nist.gov/vuln/detail/CVE-2026-157021) | Low | 2.3 | Vulnerability-Lookup renders the description of JVNDB records as HTML without sanitizing it. The JVNDB feeder stores th… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
