# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 08:19 UTC

New CVEs published between 2026-12-01 07:19 UTC and 2026-12-01 08:19 UTC.

[Full CSV](data/new-cves-2026-12-01T08-19-04-300337Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 08:17:13 | [CVE-2026-115837](https://nvd.nist.gov/vuln/detail/CVE-2026-115837) | Medium | 4.3 | A flaw was found in sequoia-openpgp. Argon2 string-to-key parameters supplied by the sender are used without a cost lim… |
| 2026-12-01 08:17:13 | [CVE-2026-115838](https://nvd.nist.gov/vuln/detail/CVE-2026-115838) | Medium | 5.3 | A flaw was found in sequoia-openpgp. Ed25519 signature verification accepts the identity public key and other low-order… |
| 2026-12-01 08:17:13 | [CVE-2026-125615](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) | Critical | 9.3 | Movable Type contains an OS command injection vulnerability. Arbitrary OS commands may be executed by sending a special… |
| 2026-12-01 08:17:13 | [CVE-2026-140132](https://nvd.nist.gov/vuln/detail/CVE-2026-140132) | Low | 2.0 | A vulnerability was found in engigu baihu-panel up to 1.6.2. Affected is the function restoreScriptsDir of the file int… |
| 2026-12-01 08:17:13 | [CVE-2026-140133](https://nvd.nist.gov/vuln/detail/CVE-2026-140133) | Medium | 5.5 | A vulnerability was determined in mcp-use up to 1.7.1. Affected by this vulnerability is the function _build_namespace… |
| 2026-12-01 08:17:13 | [CVE-2026-140254](https://nvd.nist.gov/vuln/detail/CVE-2026-140254) | Low | 2.1 | A flaw has been found in itsourcecode Stock Management System 1.0. The affected element is an unknown function of the f… |
| 2026-12-01 08:17:14 | [CVE-2026-140255](https://nvd.nist.gov/vuln/detail/CVE-2026-140255) | Medium | 5.5 | A vulnerability has been found in code-projects POS Pharmacy System 1.0. The impacted element is an unknown function of… |
| 2026-12-01 08:17:14 | [CVE-2026-79702](https://nvd.nist.gov/vuln/detail/CVE-2026-79702) | Low | 2.1 | In Teltonika Networks RUTOS devices a vulnerability exists whereby a lower privilege user can view Site Manager wireles… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
