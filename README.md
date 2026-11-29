# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 17:20 UTC

New CVEs published between 2026-11-29 16:18 UTC and 2026-11-29 17:20 UTC.

[Full CSV](data/new-cves-2026-11-29T17-20-20-864891Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 17:17:27 | [CVE-2026-138286](https://nvd.nist.gov/vuln/detail/CVE-2026-138286) | Critical | 10.0 | A vulnerability was detected in ComputerUseAgent AutoCua up to 0.1.9. The affected element is the function _is_owner_ch… |
| 2026-11-29 17:17:28 | [CVE-2026-138287](https://nvd.nist.gov/vuln/detail/CVE-2026-138287) | Critical | 9.3 | A flaw has been found in D-Link DSL-2640B 3.0.6.0.41. The impacted element is the function cgiPortMapQrySwitch of the f… |
| 2026-11-29 17:17:28 | [CVE-2026-138288](https://nvd.nist.gov/vuln/detail/CVE-2026-138288) | Critical | 9.3 | A vulnerability has been found in D-Link DSL-2640B 3.0.6.0.41. This affects the function cgiWanCfg of the file /wancfg.… |
| 2026-11-29 17:17:28 | [CVE-2026-138289](https://nvd.nist.gov/vuln/detail/CVE-2026-138289) | High | 8.6 | A vulnerability was found in D-Link DSL-2640B 3.0.6.0.41. This impacts the function SecCfgMngr::setDmzHost of the compo… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
