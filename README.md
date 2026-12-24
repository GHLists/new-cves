# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 15:18 UTC

New CVEs published between 2026-12-24 14:20 UTC and 2026-12-24 15:18 UTC.

[Full CSV](data/new-cves-2026-12-24T15-18-57-396091Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 15:18:03 | [CVE-2026-111512](https://nvd.nist.gov/vuln/detail/CVE-2026-111512) | Medium | 5.5 | Dell OpenManage Ansible Modules version prior to 11.0.0, contains an Insertion of Sensitive Information into Log File v… |
| 2026-12-24 15:18:04 | [CVE-2026-128930](https://nvd.nist.gov/vuln/detail/CVE-2026-128930) | High | 8.1 | Dell System Update, versions prior to 2.3.0.2, contains an Improper Verification of Cryptographic Signature vulnerabili… |
| 2026-12-24 15:18:04 | [CVE-2026-128932](https://nvd.nist.gov/vuln/detail/CVE-2026-128932) | High | 8.0 | Dell System Update, versions prior to 2.3.0.2, contains an Incorrect Permission Assignment for Critical Resource vulner… |
| 2026-12-24 15:18:04 | [CVE-2026-128937](https://nvd.nist.gov/vuln/detail/CVE-2026-128937) | Medium | 6.5 | Dell System Update, versions prior to 2.3.0.2, contains a Heap-based Buffer Overflow vulnerability. A low privileged at… |
| 2026-12-24 15:18:05 | [CVE-2026-128940](https://nvd.nist.gov/vuln/detail/CVE-2026-128940) | High | 8.1 | Dell System Update, versions prior to 2.3.0.2, contains an Integer Overflow or Wraparound vulnerability. An unauthentic… |
| 2026-12-24 15:18:05 | [CVE-2026-128946](https://nvd.nist.gov/vuln/detail/CVE-2026-128946) | High | 7.7 | Dell System Update, versions prior to 2.3.0.2, contains a Heap-based Buffer Overflow vulnerability. An unauthenticated… |
| 2026-12-24 15:18:05 | [CVE-2026-143922](https://nvd.nist.gov/vuln/detail/CVE-2026-143922) | High | 7.2 | Dell Unisphere for PowerMax contains a path traversal vulnerability in the performance database backup restore function… |
| 2026-12-24 15:18:05 | [CVE-2026-143923](https://nvd.nist.gov/vuln/detail/CVE-2026-143923) | High | 8.8 | Dell Unisphere for PowerMax contains an SQL injection vulnerability in the system database backup REST API. An authenti… |
| 2026-12-24 15:18:05 | [CVE-2026-152239](https://nvd.nist.gov/vuln/detail/CVE-2026-152239) | High | 7.6 | Dell System Update, versions prior to 2.3.0.2, contains an Improper Neutralization of Special Elements used in an OS Co… |
| 2026-12-24 15:18:06 | [CVE-2026-155451](https://nvd.nist.gov/vuln/detail/CVE-2026-155451) | High | 8.3 | Netskope is notified about the Broken Object Level Authorization (BOLA) issue on Netskope Private Access (NPA) enrollme… |
| 2026-12-24 15:18:06 | [CVE-2026-157950](https://nvd.nist.gov/vuln/detail/CVE-2026-157950) | High | 8.8 | A flaw was found in the Model Context Protocol (MCP) server implementation within the Quarkus MCP extension. The issue… |
| 2026-12-24 15:18:06 | [CVE-2026-159032](https://nvd.nist.gov/vuln/detail/CVE-2026-159032) | Medium | 4.8 | SQLSetPos and SQLBulkOperations update or delete the row that the application shows at a given position in its rowset.… |
| 2026-12-24 15:18:07 | [CVE-2026-159033](https://nvd.nist.gov/vuln/detail/CVE-2026-159033) | Medium | 6.8 | In the cases below the driver dropped or cut a connection setting without an error, or wrote a secret into its debug lo… |
| 2026-12-24 15:18:07 | [CVE-2026-159034](https://nvd.nist.gov/vuln/detail/CVE-2026-159034) | Medium | 6.8 | In the cases below a row referred to a large object other than the one the application sent, or a large object was read… |
| 2026-12-24 15:18:07 | [CVE-2026-159035](https://nvd.nist.gov/vuln/detail/CVE-2026-159035) | Medium | 6.4 | In the cases below a very long or an unexpected input crashed the application, made it hang, filled the disk that holds… |
| 2026-12-24 15:18:07 | [CVE-2026-159036](https://nvd.nist.gov/vuln/detail/CVE-2026-159036) | High | 7.0 | These cases affect Windows. The first group concerns two things: connections enlisted in an MSDTC distributed transacti… |
| 2026-12-24 15:18:07 | [CVE-2026-159037](https://nvd.nist.gov/vuln/detail/CVE-2026-159037) | High | 7.5 | An application that binds a result column as SQL_C_DEFAULT sizes its buffer from the type the driver described for the… |
| 2026-12-24 15:18:08 | [CVE-2026-159038](https://nvd.nist.gov/vuln/detail/CVE-2026-159038) | High | 7.5 | An application may use one connection from several threads, each with its own statement handle. In the cases below the… |
| 2026-12-24 15:18:08 | [CVE-2026-159039](https://nvd.nist.gov/vuln/detail/CVE-2026-159039) | High | 8.1 | The driver keeps the rows and the keys of a scrollable or updatable cursor in caches of its own. In the cases below it… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
