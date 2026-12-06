# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-06 00:22 UTC

New CVEs published between 2026-12-05 23:19 UTC and 2026-12-06 00:22 UTC.

[Full CSV](data/new-cves-2026-12-06T00-22-22-517229Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-06 00:17:23 | [CVE-2026-134725](https://nvd.nist.gov/vuln/detail/CVE-2026-134725) |  |  | Crypt::OpenPGP versions before 1.22 for Perl die on malformed messages in verify and decrypt instead of returning an er… |
| 2026-12-06 00:17:24 | [CVE-2026-134729](https://nvd.nist.gov/vuln/detail/CVE-2026-134729) |  |  | Crypt::OpenPGP versions before 1.22 for Perl accept a signature over text to which trailing whitespace has been added,… |
| 2026-12-06 00:17:24 | [CVE-2026-134760](https://nvd.nist.gov/vuln/detail/CVE-2026-134760) |  |  | Crypt::OpenPGP versions before 1.22 for Perl report a valid signature for data the signer did not sign when the input t… |
| 2026-12-06 00:17:24 | [CVE-2026-134869](https://nvd.nist.gov/vuln/detail/CVE-2026-134869) |  |  | Crypt::OpenPGP versions before 1.22 for Perl exit pgplet --decrypt with status 0 and no warning when the signature on a… |
| 2026-12-06 00:17:24 | [CVE-2026-137701](https://nvd.nist.gov/vuln/detail/CVE-2026-137701) |  |  | Crypt::OpenPGP versions before 1.22 for Perl report a user ID as the signer without checking its self-certification, so… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
