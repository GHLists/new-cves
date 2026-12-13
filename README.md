# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-13 14:18 UTC

New CVEs published between 2026-12-13 13:20 UTC and 2026-12-13 14:18 UTC.

[Full CSV](data/new-cves-2026-12-13T14-18-29-567371Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-13 14:17:42 | [CVE-2026-150702](https://nvd.nist.gov/vuln/detail/CVE-2026-150702) | Medium | 5.5 | A vulnerability has been found in Dev-syphax LANserve up to 1.0.2. This vulnerability affects the function handleGet/ha… |
| 2026-12-13 14:17:42 | [CVE-2026-150708](https://nvd.nist.gov/vuln/detail/CVE-2026-150708) | Medium | 5.5 | A vulnerability was found in owntracks recorder up to 1.0.5. This issue affects the function mg_get_var of the file htt… |
| 2026-12-13 14:17:43 | [CVE-2026-150709](https://nvd.nist.gov/vuln/detail/CVE-2026-150709) | Medium | 5.5 | A vulnerability was determined in magicblack MacCMS10. Impacted is the function Submit of the file application/api/cont… |
| 2026-12-13 14:17:43 | [CVE-2026-150710](https://nvd.nist.gov/vuln/detail/CVE-2026-150710) | Low | 1.9 | A vulnerability was identified in Ville Helin WLA DX up to 10.7. The affected element is the function obtain_source_fil… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
