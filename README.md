# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 10:18 UTC

New CVEs published between 2026-11-29 09:20 UTC and 2026-11-29 10:18 UTC.

[Full CSV](data/new-cves-2026-11-29T10-18-34-645427Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 10:16:58 | [CVE-2026-138211](https://nvd.nist.gov/vuln/detail/CVE-2026-138211) | Low | 2.1 | A vulnerability was identified in CCExtractor up to 0.96.6. This affects the function process_avc_sample of the file sr… |
| 2026-11-29 10:16:58 | [CVE-2026-138212](https://nvd.nist.gov/vuln/detail/CVE-2026-138212) | Low | 0.9 | A security flaw has been discovered in CCExtractor up to 0.96.6. This impacts the function sei_message of the file src/… |
| 2026-11-29 10:16:58 | [CVE-2026-138213](https://nvd.nist.gov/vuln/detail/CVE-2026-138213) | Low | 2.1 | A weakness has been identified in KhronosGroup KTX-Software up to 5.0.0-rc2. Affected is the function printKTX2Info2/pr… |
| 2026-11-29 10:16:58 | [CVE-2026-138214](https://nvd.nist.gov/vuln/detail/CVE-2026-138214) | Low | 2.1 | A security vulnerability has been detected in OSGeo libgeotiff up to 1.7.4. Affected by this vulnerability is the funct… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
