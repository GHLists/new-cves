# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-06 06:21 UTC

New CVEs published between 2026-12-06 05:22 UTC and 2026-12-06 06:21 UTC.

[Full CSV](data/new-cves-2026-12-06T06-21-27-658331Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-06 06:17:13 | [CVE-2026-104640](https://nvd.nist.gov/vuln/detail/CVE-2026-104640) |  |  | The Gutenberg Block Editor Toolkit WordPress plugin through 1.40.6 does not validate a user-supplied URL before using i… |
| 2026-12-06 06:17:14 | [CVE-2026-111968](https://nvd.nist.gov/vuln/detail/CVE-2026-111968) |  |  | The Mail Subscribe List WordPress plugin through 2.1.10 does not perform CSRF checks when updating its widget configura… |
| 2026-12-06 06:17:14 | [CVE-2026-118419](https://nvd.nist.gov/vuln/detail/CVE-2026-118419) |  |  | The WP Directory Kit WordPress plugin before 1.6.5 does not restrict the URL scheme of its Elementor button widgets' li… |
| 2026-12-06 06:17:15 | [CVE-2026-119041](https://nvd.nist.gov/vuln/detail/CVE-2026-119041) |  |  | The WP Crowdfunding WordPress plugin through 2.2.2 does not verify that a requested user profile is intended to be publ… |
| 2026-12-06 06:17:15 | [CVE-2026-128903](https://nvd.nist.gov/vuln/detail/CVE-2026-128903) |  |  | The Social News Center WordPress plugin through 0.0.8 does not have authorisation and CSRF checks when saving its Insta… |
| 2026-12-06 06:17:15 | [CVE-2026-132060](https://nvd.nist.gov/vuln/detail/CVE-2026-132060) |  |  | The Webcomic WordPress plugin through 5.0.8 does not restrict the post statuses that can be requested through one of it… |
| 2026-12-06 06:17:15 | [CVE-2026-132067](https://nvd.nist.gov/vuln/detail/CVE-2026-132067) |  |  | The Amazon Product in a Post Plugin WordPress plugin through 5.2.2 does not check authorisation or a nonce before delet… |
| 2026-12-06 06:17:15 | [CVE-2026-13141](https://nvd.nist.gov/vuln/detail/CVE-2026-13141) |  |  | The Hostinger Tools WordPress plugin before 3.0.70 does not exclude a cloud authentication configuration file from its… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
