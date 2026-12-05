# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-05 23:19 UTC

New CVEs published between 2026-12-05 22:19 UTC and 2026-12-05 23:19 UTC.

[Full CSV](data/new-cves-2026-12-05T23-19-26-954926Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-05 23:18:27 | [CVE-2026-107442](https://nvd.nist.gov/vuln/detail/CVE-2026-107442) |  |  | Crypt::OpenPGP versions before 1.22 for Perl allow memory exhaustion via unbounded inflation of compressed data packets… |
| 2026-12-05 23:18:30 | [CVE-2026-125429](https://nvd.nist.gov/vuln/detail/CVE-2026-125429) |  |  | Crypt::OpenPGP versions before 1.22 for Perl accept any signature type as a document signature in verify. The signature… |
| 2026-12-05 23:18:32 | [CVE-2026-134622](https://nvd.nist.gov/vuln/detail/CVE-2026-134622) |  |  | Crypt::OpenPGP versions before 1.22 for Perl let a key with a colliding short key ID stand in for the intended key in e… |
| 2026-12-05 23:18:32 | [CVE-2026-134727](https://nvd.nist.gov/vuln/detail/CVE-2026-134727) |  |  | Crypt::OpenPGP versions before 1.22 for Perl decrypt messages that carry no modification detection code, so changes an… |
| 2026-12-05 23:18:32 | [CVE-2026-134728](https://nvd.nist.gov/vuln/detail/CVE-2026-134728) |  |  | Crypt::OpenPGP versions before 1.22 for Perl use a subkey without checking its binding signature, so a signature by a s… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
