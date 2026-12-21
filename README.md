# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-21 21:18 UTC

New CVEs published between 2026-12-21 20:18 UTC and 2026-12-21 21:18 UTC.

[Full CSV](data/new-cves-2026-12-21T21-18-49-429007Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-21 20:18:51 | [CVE-2026-156899](https://nvd.nist.gov/vuln/detail/CVE-2026-156899) | Medium | 5.1 | In NTFS-3G before 2026.11.23, several error messages include pointer values, for example in ntfs_rl_pread(). A local us… |
| 2026-12-21 20:18:51 | [CVE-2026-156904](https://nvd.nist.gov/vuln/detail/CVE-2026-156904) | Medium | 5.1 | In NTFS-3G before 2026.11.23, there is an Out-of-bounds Read vulnerability associated with ntfs_need_ea(). Setting an e… |
| 2026-12-21 20:18:51 | [CVE-2026-156906](https://nvd.nist.gov/vuln/detail/CVE-2026-156906) | High | 7.5 | In NTFS-3G before 2026.11.23, there is a Numeric Truncation Error associated with ntfs_bitmap_set_bits_in_run(). An att… |
| 2026-12-21 20:18:51 | [CVE-2026-156908](https://nvd.nist.gov/vuln/detail/CVE-2026-156908) | High | 7.5 | In NTFS-3G before 2026.11.23, there is an Integer Overflow associated with ntfs_mapping_pairs_decompress_i(). An attack… |
| 2026-12-21 20:19:41 | [CVE-2026-94552](https://nvd.nist.gov/vuln/detail/CVE-2026-94552) | High | 7.5 | nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network device… |
| 2026-12-21 21:18:01 | [CVE-2026-114015](https://nvd.nist.gov/vuln/detail/CVE-2026-114015) | High | 8.1 | A certificate validation issue was addressed with improved certificate validation. This issue is fixed in HomePod Softw… |
| 2026-12-21 21:18:01 | [CVE-2026-119752](https://nvd.nist.gov/vuln/detail/CVE-2026-119752) | High | 8.2 | NASA Trick through 25.2.0 contains a stack-based buffer overflow vulnerability in the JSON Variable Server, where Trick… |
| 2026-12-21 21:18:02 | [CVE-2026-144748](https://nvd.nist.gov/vuln/detail/CVE-2026-144748) | High | 7.8 | A flaw was found in dnf5. The dnf5daemon-server D-Bus service, used by GNOME Software, performs no authorization when o… |
| 2026-12-21 21:18:02 | [CVE-2026-144981](https://nvd.nist.gov/vuln/detail/CVE-2026-144981) | High | 7.8 | A flaw was found in dnf5. The dnf5daemon-server do_transaction D-Bus method skips authorization checks when the transac… |
| 2026-12-21 21:18:02 | [CVE-2026-145443](https://nvd.nist.gov/vuln/detail/CVE-2026-145443) | Medium | 6.5 | An information disclosure issue was addressed with improved state management. This issue is fixed in HomeView Software… |
| 2026-12-21 21:18:02 | [CVE-2026-145459](https://nvd.nist.gov/vuln/detail/CVE-2026-145459) | High | 7.0 | The issue was addressed by restricting folders where SQLite databases are processed during backup. This issue is fixed… |
| 2026-12-21 21:18:05 | [CVE-2026-156518](https://nvd.nist.gov/vuln/detail/CVE-2026-156518) | Low | 2.1 | A vulnerability was determined in Zalando postgres-operator up to 2.0.3. Affected is the function execCreateOrAlterExte… |
| 2026-12-21 21:18:05 | [CVE-2026-156519](https://nvd.nist.gov/vuln/detail/CVE-2026-156519) | Medium | 5.5 | A vulnerability was identified in NASA Core Flight System 7.0.0/7.0.1/7.0.2-rc1/7.0.2-rc2-oss. Affected by this vulnera… |
| 2026-12-21 21:18:11 | [CVE-2026-70625](https://nvd.nist.gov/vuln/detail/CVE-2026-70625) | Critical | 9.2 | Teable self-hosted 1.7.0 through 1.10.0, including release build release.2026-12-19T13-35-10Z.4428, contains an insecur… |
| 2026-12-21 21:18:12 | [CVE-2026-75585](https://nvd.nist.gov/vuln/detail/CVE-2026-75585) | High | 8.2 | NASA CryptoLib 1.4.3 through 1.5.2 contains a heap-based buffer overflow vulnerability in base64Decode() in the KMC cry… |
| 2026-12-21 21:18:12 | [CVE-2026-76064](https://nvd.nist.gov/vuln/detail/CVE-2026-76064) | High | 8.2 | NASA CryptoLib 1.2.2 through 1.5.2 contains a heap-based buffer overflow vulnerability in base64urlDecode() in the KMC… |
| 2026-12-21 21:18:13 | [CVE-2026-97695](https://nvd.nist.gov/vuln/detail/CVE-2026-97695) | High | 8.1 | Scrumboy is self-hosted project management software for tracking work on boards, collaborating with teams, and automati… |
| 2026-12-21 21:18:13 | [CVE-2026-97704](https://nvd.nist.gov/vuln/detail/CVE-2026-97704) | Medium | 5.4 | Alchemy is an open source content management system engine written in Ruby on Rails. In versions prior to 8.0.16, 8.1.1… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
