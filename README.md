# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-29 00:21 UTC

New CVEs published between 2026-12-28 23:18 UTC and 2026-12-29 00:21 UTC.

[Full CSV](data/new-cves-2026-12-29T00-21-34-502198Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-29 00:18:43 | [CVE-2026-147839](https://nvd.nist.gov/vuln/detail/CVE-2026-147839) | High | 8.8 | The GUI TLS listener requires a client certificate. It trusts Client.CaCertificate and also every CA in Client.Crypto.R… |
| 2026-12-29 00:18:44 | [CVE-2026-148113](https://nvd.nist.gov/vuln/detail/CVE-2026-148113) | Medium | 6.5 | SearchFile converts the caller’s uint64 offset to int64, so a value of 2^63 or more, such as 18446744073709551615, beco… |
| 2026-12-29 00:18:44 | [CVE-2026-150054](https://nvd.nist.gov/vuln/detail/CVE-2026-150054) | Medium | 6.3 | An authentication token is generated without sufficient randomness, and relies on client-supplied authorization attribu… |
| 2026-12-29 00:18:44 | [CVE-2026-155410](https://nvd.nist.gov/vuln/detail/CVE-2026-155410) | Medium | 4.3 | The starl() VQL function compiles and runs user-supplied Starlark code with the qri-io/starlib module loader, which inc… |
| 2026-12-29 00:18:45 | [CVE-2026-155411](https://nvd.nist.gov/vuln/detail/CVE-2026-155411) | Medium | 4.3 | The trace() VQL function builds a zip with the server's goroutine and allocation profiles, the in-memory logs of every… |
| 2026-12-29 00:18:45 | [CVE-2026-160616](https://nvd.nist.gov/vuln/detail/CVE-2026-160616) | High | 7.1 | An external API in PaperCut MF/NG doesn’t enforce all permission checks. This can allow an authenticated, non-privilege… |
| 2026-12-29 00:18:45 | [CVE-2026-160617](https://nvd.nist.gov/vuln/detail/CVE-2026-160617) | High | 7.1 | An external API in PaperCut MF uses an incomplete deny list to restrict which configuration values can be read, and app… |
| 2026-12-29 00:18:45 | [CVE-2026-160618](https://nvd.nist.gov/vuln/detail/CVE-2026-160618) | Medium | 5.9 | PaperCut MF does not adequately validate the destination folder supplied with scan jobs submitted through an external A… |
| 2026-12-29 00:18:45 | [CVE-2026-160619](https://nvd.nist.gov/vuln/detail/CVE-2026-160619) | Critical | 9.2 | Under some circumstances, a PaperCut MF device integration will deserialize untrusted data. This allows an unauthentica… |
| 2026-12-29 00:18:45 | [CVE-2026-160620](https://nvd.nist.gov/vuln/detail/CVE-2026-160620) | Critical | 9.2 | PaperCut MF/NG determines a user's access rights from a normalized form of their username rather than from the authenti… |
| 2026-12-29 00:18:46 | [CVE-2026-160621](https://nvd.nist.gov/vuln/detail/CVE-2026-160621) | High | 7.5 | Installations upgraded from versions earlier than 22.1.1 may retain a legacy configuration that allows card number conv… |
| 2026-12-29 00:18:46 | [CVE-2026-161324](https://nvd.nist.gov/vuln/detail/CVE-2026-161324) | Medium | 5.9 | Exim before 4.100.4 allows attackers to trigger an invalid state and daemon crash in the SMTP command state machine for… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
