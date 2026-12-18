# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 03:18 UTC

New CVEs published between 2026-12-18 02:19 UTC and 2026-12-18 03:18 UTC.

[Full CSV](data/new-cves-2026-12-18T03-18-54-720322Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-18 03:17:47 | [CVE-2026-137347](https://nvd.nist.gov/vuln/detail/CVE-2026-137347) | High | 7.3 | Insecure temporary file handling in the self-update mechanism of Flexera Snow Inventory Agent for Linux, Unix, and macO… |
| 2026-12-18 03:17:47 | [CVE-2026-137348](https://nvd.nist.gov/vuln/detail/CVE-2026-137348) | High | 7.3 | Insecure temporary file handling in the snowcron script of Flexera Snow Inventory Agent for Linux allows a locally auth… |
| 2026-12-18 03:17:47 | [CVE-2026-155189](https://nvd.nist.gov/vuln/detail/CVE-2026-155189) | Low | 1.9 | A vulnerability was determined in meihao1203 Student-Information-Manage-System up to bbfa41c4002d0cc7052bdf463152a7c164… |
| 2026-12-18 03:17:47 | [CVE-2026-155190](https://nvd.nist.gov/vuln/detail/CVE-2026-155190) | Medium | 5.5 | A vulnerability was identified in Hippyll StaffManagementSystem up to e86f42664ccfff9bcc515503ae68de28d811b74f. This vu… |
| 2026-12-18 03:17:48 | [CVE-2026-155191](https://nvd.nist.gov/vuln/detail/CVE-2026-155191) | Low | 2.1 | A security flaw has been discovered in Hippyll StaffManagementSystem up to e86f42664ccfff9bcc515503ae68de28d811b74f. Th… |
| 2026-12-18 03:17:48 | [CVE-2026-155192](https://nvd.nist.gov/vuln/detail/CVE-2026-155192) | Low | 2.1 | A weakness has been identified in Hippyll StaffManagementSystem up to e86f42664ccfff9bcc515503ae68de28d811b74f. Impacte… |
| 2026-12-18 03:17:48 | [CVE-2026-155420](https://nvd.nist.gov/vuln/detail/CVE-2026-155420) | Medium | 6.3 | Pingvin Share v1.13.0 and prior contains a missing authorization vulnerability in FileSecurityGuard (backend/src/file/g… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
