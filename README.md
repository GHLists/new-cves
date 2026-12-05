# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-05 06:19 UTC

New CVEs published between 2026-12-05 05:21 UTC and 2026-12-05 06:19 UTC.

[Full CSV](data/new-cves-2026-12-05T06-19-26-708756Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-05 06:16:41 | [CVE-2026-103328](https://nvd.nist.gov/vuln/detail/CVE-2026-103328) |  |  | The WooCommerce WordPress plugin before 11.3.1 does not remove the plaintext password of newly registered customers fro… |
| 2026-12-05 06:16:42 | [CVE-2026-116527](https://nvd.nist.gov/vuln/detail/CVE-2026-116527) |  |  | The A2Reviews WordPress plugin before 1.3.0 does not properly verify authorization on its bootstrap command, relying on… |
| 2026-12-05 06:16:42 | [CVE-2026-123045](https://nvd.nist.gov/vuln/detail/CVE-2026-123045) |  |  | The Mori Chatbot WordPress plugin before 3.7.4 does not correctly restrict a REST API authentication filter, disabling… |
| 2026-12-05 06:16:42 | [CVE-2026-137773](https://nvd.nist.gov/vuln/detail/CVE-2026-137773) |  |  | The Quick Download Button WordPress plugin before 1.4.1 does not validate a user-supplied URL before redirecting to it… |
| 2026-12-05 06:16:42 | [CVE-2026-144895](https://nvd.nist.gov/vuln/detail/CVE-2026-144895) | Medium | 5.3 | A security flaw has been discovered in vgmstream up to r2117. The affected element is the function decode_key of the fi… |
| 2026-12-05 06:16:43 | [CVE-2026-89272](https://nvd.nist.gov/vuln/detail/CVE-2026-89272) |  |  | The WP-BusinessDirectory WordPress plugin through 4.0.2 does not perform authorization or nonce checks on one of its re… |
| 2026-12-05 06:16:43 | [CVE-2026-89273](https://nvd.nist.gov/vuln/detail/CVE-2026-89273) |  |  | The WP-BusinessDirectory WordPress plugin through 4.0.2 does not sanitise and escape a parameter before using it in a S… |
| 2026-12-05 06:16:43 | [CVE-2026-92988](https://nvd.nist.gov/vuln/detail/CVE-2026-92988) |  |  | The SendPress Newsletters WordPress plugin through 1.26.1.20 does not sanitise a value taken from an unauthenticated re… |
| 2026-12-05 06:16:43 | [CVE-2026-94248](https://nvd.nist.gov/vuln/detail/CVE-2026-94248) |  |  | The Membership For WooCommerce WordPress plugin before 3.1.4 does not validate or restrict the data it deserialises fro… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
