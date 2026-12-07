# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-07 23:21 UTC

New CVEs published between 2026-12-07 22:22 UTC and 2026-12-07 23:21 UTC.

[Full CSV](data/new-cves-2026-12-07T23-21-40-556097Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-07 23:17:47 | [CVE-2026-146689](https://nvd.nist.gov/vuln/detail/CVE-2026-146689) | Medium | 5.5 | A flaw has been found in eosphoros-ai DB-GPT up to 0.8.3. The affected element is the function get_compare_run_detail o… |
| 2026-12-07 23:17:47 | [CVE-2026-146690](https://nvd.nist.gov/vuln/detail/CVE-2026-146690) | Medium | 5.5 | A vulnerability has been found in eosphoros-ai DB-GPT 0.8.2. The impacted element is the function feed_back_find of the… |
| 2026-12-07 23:17:47 | [CVE-2026-146739](https://nvd.nist.gov/vuln/detail/CVE-2026-146739) | Medium | 6.1 | A flaw was found in WebKitGTK. Dragging and dropping 'javascript:' URIs onto a target page causes the script to execute… |
| 2026-12-07 23:17:47 | [CVE-2026-146823](https://nvd.nist.gov/vuln/detail/CVE-2026-146823) | Medium | 5.3 | Medusa 2.22.2 before 2.23.2 contains a reflected cross-site scripting vulnerability that allows unauthenticated attacke… |
| 2026-12-07 23:17:48 | [CVE-2026-146824](https://nvd.nist.gov/vuln/detail/CVE-2026-146824) | Medium | 4.8 | libmodplug 0.8.9.1 through 0.8.9.2 contains a heap out-of-bounds read vulnerability in CSoundFile::ReadMT2() in src/loa… |
| 2026-12-07 23:17:48 | [CVE-2026-146825](https://nvd.nist.gov/vuln/detail/CVE-2026-146825) | Medium | 6.8 | GNU libcdio 0.93 through 2.4.0 contains a NULL pointer dereference vulnerability in udf_ff_traverse() that allows attac… |
| 2026-12-07 23:17:48 | [CVE-2026-43954](https://nvd.nist.gov/vuln/detail/CVE-2026-43954) | Medium | 5.5 | A flaw was found in cracklib's Mangle() function. When a password-quality check processes a user or GECOS string longer… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
