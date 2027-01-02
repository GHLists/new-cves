# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-02 06:18 UTC

New CVEs published between 2027-01-02 05:20 UTC and 2027-01-02 06:18 UTC.

[Full CSV](data/new-cves-2027-01-02T06-18-50-588573Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-02 06:18:03 | [CVE-2026-132052](https://nvd.nist.gov/vuln/detail/CVE-2026-132052) |  |  | The WCFM WordPress plugin before 1.6.4 does not check that an order belongs to the requesting vendor before returning o… |
| 2027-01-02 06:18:04 | [CVE-2026-163813](https://nvd.nist.gov/vuln/detail/CVE-2026-163813) | Low | 2.1 | A security flaw has been discovered in LibRaw up to 0.22.3. Affected by this vulnerability is the function parse_tiff_i… |
| 2027-01-02 06:18:04 | [CVE-2026-163814](https://nvd.nist.gov/vuln/detail/CVE-2026-163814) | High | 8.6 | A weakness has been identified in TRENDnet TEW-752DRU 1.03B01. Affected by this issue is some unknown functionality of… |
| 2027-01-02 06:18:05 | [CVE-2027-26796](https://nvd.nist.gov/vuln/detail/CVE-2027-26796) | Medium | 6.8 | Warden in Overwatch through 2.26.0.1.156318 on Windows has a heap-based buffer overflow in fnAcReceiveWmpContainer. Thi… |
| 2027-01-02 06:18:05 | [CVE-2027-26797](https://nvd.nist.gov/vuln/detail/CVE-2027-26797) | Medium | 6.0 | In Vercel Workflow @workflow/web through 5.6.11, users can sometimes recover live webhook hook tokens from RunUsage spa… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
