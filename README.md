# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 19:18 UTC

New CVEs published between 2026-12-15 18:18 UTC and 2026-12-15 19:18 UTC.

[Full CSV](data/new-cves-2026-12-15T19-18-42-97222Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 19:18:10 | [CVE-2026-104323](https://nvd.nist.gov/vuln/detail/CVE-2026-104323) | Medium | 4.0 | A flaw was found in realmd. An unprivileged local user can send a high volume of unique domain discovery requests over… |
| 2026-12-15 19:18:11 | [CVE-2026-104325](https://nvd.nist.gov/vuln/detail/CVE-2026-104325) | Low | 3.3 | A flaw was found in realmd. A local user can exploit this vulnerability by sending a specially crafted message missing… |
| 2026-12-15 19:18:11 | [CVE-2026-104326](https://nvd.nist.gov/vuln/detail/CVE-2026-104326) | Low | 3.3 | A flaw was found in realmd. A local attacker can trigger improper error handling during domain discovery by submitting… |
| 2026-12-15 19:18:13 | [CVE-2026-124958](https://nvd.nist.gov/vuln/detail/CVE-2026-124958) | Medium | 6.5 | A flaw was found in forklift-controller. The mutating admission webhook fails to verify whether a user has permission t… |
| 2026-12-15 19:18:14 | [CVE-2026-127239](https://nvd.nist.gov/vuln/detail/CVE-2026-127239) | Medium | 6.5 | SolarWinds Observability command line interface was affected by a conditional token exfiltration vulnerability. Tokens… |
| 2026-12-15 19:18:14 | [CVE-2026-127241](https://nvd.nist.gov/vuln/detail/CVE-2026-127241) | High | 7.7 | SolarWinds Observability Kubernetes collector was affected by an information disclosure vulnerability. A specific pod c… |
| 2026-12-15 19:18:17 | [CVE-2026-137038](https://nvd.nist.gov/vuln/detail/CVE-2026-137038) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: CVE-2026-136610. Reason: This candidate is… |
| 2026-12-15 19:18:17 | [CVE-2026-142015](https://nvd.nist.gov/vuln/detail/CVE-2026-142015) | Medium | 5.6 | A heap buffer overflow vulnerability was found in QEMU's TDX panic message parsing logic. When a TD guest terminates wi… |
| 2026-12-15 19:18:18 | [CVE-2026-142127](https://nvd.nist.gov/vuln/detail/CVE-2026-142127) | Medium | 5.3 | A flaw was found in QEMU's KVM coalesced-MMIO ring buffer consumer. The kvm_flush_coalesced_mmio_buffer() function does… |
| 2026-12-15 19:18:21 | [CVE-2026-147404](https://nvd.nist.gov/vuln/detail/CVE-2026-147404) | Low | 2.3 | `io.netty.handler.ssl.PemReader` locates PEM blocks using fixed regular expressions (`CERT_HEADER`, `CERT_FOOTER`, `KEY… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
