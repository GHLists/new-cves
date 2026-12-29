# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 06:20 UTC

New CVEs published between 2026-12-29 05:18 UTC and 2026-12-29 06:20 UTC.

[Full CSV](data/new-cves-2026-12-29T06-20-59-555824Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 05:20:00 | [CVE-2026-156987](https://nvd.nist.gov/vuln/detail/CVE-2026-156987) | Medium | 4.9 | Velociraptor allows for managed secrets to be shared with users. Users should not be able to see the content of the sec… |
| 2026-12-29 05:20:00 | [CVE-2026-156988](https://nvd.nist.gov/vuln/detail/CVE-2026-156988) | Medium | 6.5 | The VQL query() plugin allows a user to run a query as another user given they have the impersonation permission. By im… |
| 2026-12-29 05:20:01 | [CVE-2026-156989](https://nvd.nist.gov/vuln/detail/CVE-2026-156989) | Medium | 4.3 | The timeline_add() VQL function writes a child timeline into a notebook’s super timeline. It only requires the READ_RES… |
| 2026-12-29 05:20:03 | [CVE-2026-161408](https://nvd.nist.gov/vuln/detail/CVE-2026-161408) | High | 8.7 | Koillection before 1.9.0 allows stored cross-site scripting (XSS) in lightbox captions on shared item and signature pag… |
| 2026-12-29 05:20:04 | [CVE-2026-161409](https://nvd.nist.gov/vuln/detail/CVE-2026-161409) | High | 7.7 | Koillection before 1.9.0 allows server-side request forgery (SSRF) through redirects in the browser-based item scraper.… |
| 2026-12-29 06:18:35 | [CVE-2026-103103](https://nvd.nist.gov/vuln/detail/CVE-2026-103103) | Medium | 4.1 | A flaw was found in shim. A local attacker with administrative privileges can exploit this vulnerability to achieve arb… |
| 2026-12-29 06:18:36 | [CVE-2026-132050](https://nvd.nist.gov/vuln/detail/CVE-2026-132050) |  |  | The WCFM WordPress plugin through 1.6.3 does not check that a user is a vendor who owns the product before letting them… |
| 2026-12-29 06:18:36 | [CVE-2026-132051](https://nvd.nist.gov/vuln/detail/CVE-2026-132051) |  |  | The WCFM WordPress plugin through 1.6.3 does not check that the user requesting a product enquiry through its REST API… |
| 2026-12-29 06:18:36 | [CVE-2026-132053](https://nvd.nist.gov/vuln/detail/CVE-2026-132053) |  |  | The WCFM WordPress plugin through 1.6.3 does not verify that a product belongs to the requesting vendor before returnin… |
| 2026-12-29 06:18:36 | [CVE-2026-87982](https://nvd.nist.gov/vuln/detail/CVE-2026-87982) |  |  | The Social Login WordPress plugin through 5.10.0 does not validate that its social login callback was initiated by the… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
