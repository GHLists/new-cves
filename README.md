# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-17 23:19 UTC

New CVEs published between 2026-12-17 22:19 UTC and 2026-12-17 23:19 UTC.

[Full CSV](data/new-cves-2026-12-17T23-19-28-615711Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-17 23:18:21 | [CVE-2026-109489](https://nvd.nist.gov/vuln/detail/CVE-2026-109489) | High | 8.1 | Reliance on untrusted inputs in a security decision in Microsoft Entra ID allows an authorized attacker to elevate priv… |
| 2026-12-17 23:18:22 | [CVE-2026-116716](https://nvd.nist.gov/vuln/detail/CVE-2026-116716) | High | 8.6 | Missing authorization in Azure AI Foundry allows an unauthorized attacker to disclose information over a network. |
| 2026-12-17 23:18:24 | [CVE-2026-122186](https://nvd.nist.gov/vuln/detail/CVE-2026-122186) | Critical | 9.3 | Improper neutralization of special elements used in an sql command ('sql injection') in Microsoft Dataverse allows an u… |
| 2026-12-17 23:19:06 | [CVE-2026-124115](https://nvd.nist.gov/vuln/detail/CVE-2026-124115) | High | 8.6 | Improper neutralization of special elements in M365 Copilot allows an unauthorized attacker to disclose information ove… |
| 2026-12-17 23:19:08 | [CVE-2026-124132](https://nvd.nist.gov/vuln/detail/CVE-2026-124132) | High | 8.2 | Improper neutralization of special elements used in a command ('command injection') in M365 Copilot allows an unauthori… |
| 2026-12-17 23:19:14 | [CVE-2026-125148](https://nvd.nist.gov/vuln/detail/CVE-2026-125148) | Critical | 9.8 | Authentication bypass by spoofing in Microsoft Purview allows an unauthorized attacker to elevate privileges over a net… |
| 2026-12-17 23:19:14 | [CVE-2026-125457](https://nvd.nist.gov/vuln/detail/CVE-2026-125457) | High | 8.1 | Exposure of sensitive information to an unauthorized actor in M365 Copilot allows an unauthorized attacker to disclose… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
