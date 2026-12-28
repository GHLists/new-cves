# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 12:21 UTC

New CVEs published between 2026-12-28 11:21 UTC and 2026-12-28 12:21 UTC.

[Full CSV](data/new-cves-2026-12-28T12-21-54-650306Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 12:19:42 | [CVE-2026-124632](https://nvd.nist.gov/vuln/detail/CVE-2026-124632) | Low | 0.2 | An information disclosure vulnerability in the Qt Framework font rendering of the Qt GUI module |
| 2026-12-28 12:19:42 | [CVE-2026-136754](https://nvd.nist.gov/vuln/detail/CVE-2026-136754) | Medium | 5.5 | Mattermost Mobile Apps versions <=2.46 2.0.46.0 fail to protect session cookies with Android Keystore encryption, which… |
| 2026-12-28 12:19:43 | [CVE-2026-136757](https://nvd.nist.gov/vuln/detail/CVE-2026-136757) | Medium | 5.5 | Mattermost versions 2.46.-1.x <= 2.46.-1.1 fail to verify that a content URI claiming to originate from Google Photos a… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
