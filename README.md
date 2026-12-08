# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-08 04:18 UTC

New CVEs published between 2026-12-08 03:19 UTC and 2026-12-08 04:18 UTC.

[Full CSV](data/new-cves-2026-12-08T04-18-37-711976Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-08 04:17:42 | [CVE-2026-111361](https://nvd.nist.gov/vuln/detail/CVE-2026-111361) | Low | 3.9 | A flaw was found in the containers/image library. This flaw allows a remote attacker operating a malicious or compromis… |
| 2026-12-08 04:17:44 | [CVE-2026-141127](https://nvd.nist.gov/vuln/detail/CVE-2026-141127) | Medium | 5.9 | Incorrect Authorization vulnerability in ash-project ash allows an actor to update, and with return_records?: true to r… |
| 2026-12-08 04:17:44 | [CVE-2026-145737](https://nvd.nist.gov/vuln/detail/CVE-2026-145737) | Critical | 9.9 | In Solace Event Brokers before 10.26.11.15216, a stack-based buffer overflow in the SMF XA transaction control request… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
