# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 09:19 UTC

New CVEs published between 2026-12-01 08:19 UTC and 2026-12-01 09:19 UTC.

[Full CSV](data/new-cves-2026-12-01T09-19-08-132513Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 09:17:37 | [CVE-2026-104616](https://nvd.nist.gov/vuln/detail/CVE-2026-104616) | High | 7.7 | Missing authentication when copying Secrets and ConfigMaps listed in a Bundle's downstreamResources could be used by lo… |
| 2026-12-01 09:17:38 | [CVE-2026-110478](https://nvd.nist.gov/vuln/detail/CVE-2026-110478) | High | 7.7 | In Teltonika Networks RUTOS devices a vulnerability exists that may allow a remote attacker to achieve root-level code… |
| 2026-12-01 09:17:38 | [CVE-2026-118964](https://nvd.nist.gov/vuln/detail/CVE-2026-118964) | Medium | 6.3 | An unauthenticated remote attacker could bypass the need of knowing the username by passing * character as username and… |
| 2026-12-01 09:17:39 | [CVE-2026-122025](https://nvd.nist.gov/vuln/detail/CVE-2026-122025) | Medium | 6.9 | An unauthenticated remote attacker can enumerate the valid local accounts, identify which are locked/disabled or passwo… |
| 2026-12-01 09:17:39 | [CVE-2026-129107](https://nvd.nist.gov/vuln/detail/CVE-2026-129107) | Critical | 9.8 | An unauthenticated remote attacker can obtain hard-coded credentials from exported device data and leverage them to gai… |
| 2026-12-01 09:17:39 | [CVE-2026-140256](https://nvd.nist.gov/vuln/detail/CVE-2026-140256) | Medium | 5.5 | A vulnerability was found in Pharmacy POS Pharmacy System 1.0. This affects the function pq of the file main/deletecust… |
| 2026-12-01 09:17:39 | [CVE-2026-140257](https://nvd.nist.gov/vuln/detail/CVE-2026-140257) | Medium | 5.5 | A vulnerability was determined in Campcodes Online Hotel Reservation System 1.0. This impacts an unknown function of th… |
| 2026-12-01 09:17:39 | [CVE-2026-140260](https://nvd.nist.gov/vuln/detail/CVE-2026-140260) | Low | 2.1 | A vulnerability was identified in SGLang up to 0.5.23. Affected is the function NGRAMWorker of the file python/sglang/s… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
