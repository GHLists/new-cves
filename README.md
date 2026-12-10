# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-10 14:18 UTC

New CVEs published between 2026-12-10 13:18 UTC and 2026-12-10 14:18 UTC.

[Full CSV](data/new-cves-2026-12-10T14-18-58-102898Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-10 14:18:18 | [CVE-2026-131172](https://nvd.nist.gov/vuln/detail/CVE-2026-131172) | Low | 1.3 | The team management interface in the backend allowed to request the removal of users from a team even if they were not… |
| 2026-12-10 14:18:21 | [CVE-2026-141126](https://nvd.nist.gov/vuln/detail/CVE-2026-141126) | Critical | 9.5 | In Eclipse Hono versions 2.0.0 through 2.7.0, the JDBC based Device Registry does not enforce authentication for its HT… |
| 2026-12-10 14:18:21 | [CVE-2026-142340](https://nvd.nist.gov/vuln/detail/CVE-2026-142340) | High | 8.6 | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerabili… |
| 2026-12-10 14:18:21 | [CVE-2026-143855](https://nvd.nist.gov/vuln/detail/CVE-2026-143855) | High | 8.2 | Inefficient Algorithmic Complexity vulnerability in dashbitco nimble_csv allows an attacker to exhaust CPU via a CSV ro… |
| 2026-12-10 14:18:23 | [CVE-2026-148586](https://nvd.nist.gov/vuln/detail/CVE-2026-148586) | Low | 1.2 | A feature in the backend allows to bulk-revert many selected check-ins. Before the action is completed, a preview is sh… |
| 2026-12-10 14:18:23 | [CVE-2026-148588](https://nvd.nist.gov/vuln/detail/CVE-2026-148588) | Medium | 5.9 | When authorizing an OAuth app, users can select which organizers the app should have access to. This restriction was no… |
| 2026-12-10 14:18:23 | [CVE-2026-148589](https://nvd.nist.gov/vuln/detail/CVE-2026-148589) | Low | 0.5 | When creating vouchers through the API, the system did not correctly verify that the selected date belongs to the corre… |
| 2026-12-10 14:18:24 | [CVE-2026-148590](https://nvd.nist.gov/vuln/detail/CVE-2026-148590) | Medium | 5.9 | OAuth access tokens minted from a user remained active even after that user is disabled. |
| 2026-12-10 14:18:24 | [CVE-2026-148668](https://nvd.nist.gov/vuln/detail/CVE-2026-148668) | Low | 2.1 | When an OAuth app is authorized for read-only access, it was still able to see the initialization tokens of devices. Th… |
| 2026-12-10 14:18:24 | [CVE-2026-149304](https://nvd.nist.gov/vuln/detail/CVE-2026-149304) | Low | 0.9 | A vulnerability was detected in Fangcun-AI SkillWard up to 7e406b78dcc18a1cb95cd6a616c3b9f5928d4345. Affected by this i… |
| 2026-12-10 14:18:25 | [CVE-2026-93632](https://nvd.nist.gov/vuln/detail/CVE-2026-93632) | Medium | 5.0 | An authenticated server-side request forgery vulnerability in the data-source testing functionality of Zimbra Collabora… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
