# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-01 07:18 UTC

New CVEs published between 2027-01-01 06:18 UTC and 2027-01-01 07:18 UTC.

[Full CSV](data/new-cves-2027-01-01T07-18-57-656524Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-01 07:18:04 | [CVE-2026-111857](https://nvd.nist.gov/vuln/detail/CVE-2026-111857) | High | 7.1 | A stack-based buffer overflow in message_guid_decode in Cyrus IMAP 3.0.0 through 3.12.4 allows an authenticated remote… |
| 2027-01-01 07:18:07 | [CVE-2026-111859](https://nvd.nist.gov/vuln/detail/CVE-2026-111859) | Low | 3.5 | The JMAP Mailbox/set shareWith handler in Cyrus IMAP 3.2.0 through 3.12.4 allows an authenticated remote user with whom… |
| 2027-01-01 07:18:07 | [CVE-2026-111860](https://nvd.nist.gov/vuln/detail/CVE-2026-111860) | Medium | 4.3 | Directory traversal in the Sieve script storage of Cyrus IMAP 3.6.0 through 3.12.4 allows an authenticated remote user… |
| 2027-01-01 07:18:08 | [CVE-2026-138584](https://nvd.nist.gov/vuln/detail/CVE-2026-138584) | High | 8.6 | Pexip Infinity before 42.2 is affected by improper input validation that allows a remote attacker to cause a denial of… |
| 2027-01-01 07:18:08 | [CVE-2026-156884](https://nvd.nist.gov/vuln/detail/CVE-2026-156884) | Critical | 9.8 | Pexip Infinity before 41.3, plus 42.0 and 42.1, is affected by improper input validation that allows a remote attacker… |
| 2027-01-01 07:18:10 | [CVE-2026-158615](https://nvd.nist.gov/vuln/detail/CVE-2026-158615) | High | 7.4 | In HAProxy 3.2.5 before 3.2.30, 3.3 before 3.3.21, 3.4 before 3.4.11, and 3.5 before 3.5.2, when data is fast-forwarded… |
| 2027-01-01 07:18:10 | [CVE-2026-61914](https://nvd.nist.gov/vuln/detail/CVE-2026-61914) | Low | 3.1 | An issue was discovered in Cyrus IMAP before 3.12.5. There is a CalendarEvent/set ACL bypass. An authenticated user wit… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
