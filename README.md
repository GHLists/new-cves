# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 05:20 UTC

New CVEs published between 2026-12-31 04:20 UTC and 2026-12-31 05:20 UTC.

[Full CSV](data/new-cves-2026-12-31T05-20-09-124034Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-31 05:19:37 | [CVE-2026-162626](https://nvd.nist.gov/vuln/detail/CVE-2026-162626) | Low | 2.1 | A vulnerability has been found in vgmstream r2117/r2168. Affected by this vulnerability is the function get_ea_stream_m… |
| 2026-12-31 05:19:37 | [CVE-2026-162627](https://nvd.nist.gov/vuln/detail/CVE-2026-162627) | Low | 2.1 | A vulnerability was found in vgmstream up to r2168. Affected by this issue is the function block_update_mul of the file… |
| 2026-12-31 05:19:37 | [CVE-2026-162632](https://nvd.nist.gov/vuln/detail/CVE-2026-162632) | Low | 2.9 | A vulnerability was determined in Flix KuaiChuan up to 2.4.5. This affects an unknown part of the component LAN Device… |
| 2026-12-31 05:19:38 | [CVE-2026-162918](https://nvd.nist.gov/vuln/detail/CVE-2026-162918) | Critical | 9.2 | OpenSID before 2607.0.1 exposes the PlaywrightController test-support endpoints (/playwright/artisan, /playwright/query… |
| 2026-12-31 05:19:38 | [CVE-2026-162919](https://nvd.nist.gov/vuln/detail/CVE-2026-162919) | Low | 3.7 | rustypaste before 0.18.2 allows directory traversal. A flaw in util::safe_path_join (src/util.rs) and a sibling path tr… |
| 2026-12-31 05:19:38 | [CVE-2026-162920](https://nvd.nist.gov/vuln/detail/CVE-2026-162920) | Critical | 9.8 | Kroki Server before 0.37.1 has an unauthenticated remote command execution vulnerability in the default TikZ rendering… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
