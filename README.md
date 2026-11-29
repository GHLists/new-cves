# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-29 14:18 UTC

New CVEs published between 2026-11-29 13:18 UTC and 2026-11-29 14:18 UTC.

[Full CSV](data/new-cves-2026-11-29T14-18-35-767368Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-29 14:16:58 | [CVE-2025-71475](https://nvd.nist.gov/vuln/detail/CVE-2025-71475) | Medium | 6.8 | FFmpeg 7.1 before 7.1.2 contains a NULL pointer dereference vulnerability in the AAC decoder in libavcodec/aac/aacdec.c… |
| 2026-11-29 14:16:59 | [CVE-2025-71476](https://nvd.nist.gov/vuln/detail/CVE-2025-71476) | Medium | 6.8 | FFmpeg 7.1 before 8.1 contains a NULL pointer dereference vulnerability in decode_slice() in libavcodec/hevc/hevcdec.c… |
| 2026-11-29 14:17:01 | [CVE-2026-138227](https://nvd.nist.gov/vuln/detail/CVE-2026-138227) | Critical | 9.3 | A vulnerability was found in D-Link R95 1.04B04Beta. This affects the function SetTimeSettings of the file /bin/ssi of… |
| 2026-11-29 14:17:02 | [CVE-2026-138274](https://nvd.nist.gov/vuln/detail/CVE-2026-138274) | Critical | 9.3 | A weakness has been identified in Tenda W12 3.0.0.7. The affected element is the function loginCheck of the file /bin/h… |
| 2026-11-29 14:17:02 | [CVE-2026-138275](https://nvd.nist.gov/vuln/detail/CVE-2026-138275) | Low | 2.1 | A security vulnerability has been detected in itsourcecode Sales and Inventory Management System Project In PHP 1.0. Th… |
| 2026-11-29 14:17:02 | [CVE-2026-138276](https://nvd.nist.gov/vuln/detail/CVE-2026-138276) | Low | 2.0 | A vulnerability was detected in ThingsBoard up to 4.4.0. This affects the function getAdminSettings of the file applica… |
| 2026-11-29 14:17:02 | [CVE-2026-138368](https://nvd.nist.gov/vuln/detail/CVE-2026-138368) | Medium | 6.8 | lwext4 through 1.0.0 contains an out-of-bounds read vulnerability in ext4_dir_dx_checksum() in src/ext4_dir_idx.c becau… |
| 2026-11-29 14:17:02 | [CVE-2026-138369](https://nvd.nist.gov/vuln/detail/CVE-2026-138369) | Medium | 6.9 | lwext4 through 1.0.0 contains an out-of-bounds write vulnerability in ext4_fs_init_block_bitmap() in src/ext4_fs.c that… |
| 2026-11-29 14:17:02 | [CVE-2026-138370](https://nvd.nist.gov/vuln/detail/CVE-2026-138370) | Medium | 6.9 | lwext4 through 1.0.0 contains an out-of-bounds write vulnerability in ext4_fs_mark_bitmap_end() in src/ext4_fs.c that a… |
| 2026-11-29 14:17:03 | [CVE-2026-138371](https://nvd.nist.gov/vuln/detail/CVE-2026-138371) | Medium | 6.8 | lwext4 through 1.0.0 contains a divide-by-zero vulnerability in ext4_fs_init_inode_table() in src/ext4_fs.c because ext… |
| 2026-11-29 14:17:03 | [CVE-2026-138372](https://nvd.nist.gov/vuln/detail/CVE-2026-138372) | Medium | 5.1 | Embed Lottie Player before 1.4.0 contains a stored cross-site scripting vulnerability that allows Contributor-level att… |
| 2026-11-29 14:17:03 | [CVE-2026-138373](https://nvd.nist.gov/vuln/detail/CVE-2026-138373) | Medium | 6.9 | Starlink AST before 9.6.0 contains a heap buffer overflow vulnerability in src/frame.c that allows attackers to write o… |
| 2026-11-29 14:17:03 | [CVE-2026-138374](https://nvd.nist.gov/vuln/detail/CVE-2026-138374) | High | 7.7 | AsyncSSH 2.7.0 before 2.24.2 contains an argument injection vulnerability that allows attackers supplying host or user… |
| 2026-11-29 14:17:03 | [CVE-2026-138375](https://nvd.nist.gov/vuln/detail/CVE-2026-138375) | Low | 2.3 | AsyncSSH 2.20.0 before 2.24.2 contains an information disclosure vulnerability in SSHConfig._expand_val that expands ${… |
| 2026-11-29 14:17:03 | [CVE-2026-138376](https://nvd.nist.gov/vuln/detail/CVE-2026-138376) | High | 7.4 | AsyncSSH 1.13.1 before 2.24.2 contains an improper authentication vulnerability in SSHConnection._match_known_hosts tha… |
| 2026-11-29 14:17:04 | [CVE-2026-138377](https://nvd.nist.gov/vuln/detail/CVE-2026-138377) | High | 7.6 | AsyncSSH 1.13.1 before 2.24.2 contains an improper certificate validation vulnerability that allows remote clients to a… |
| 2026-11-29 14:17:04 | [CVE-2026-138378](https://nvd.nist.gov/vuln/detail/CVE-2026-138378) | Critical | 9.1 | react-native-pure-jwt before 3.1.1 on Android contains a signature verification bypass vulnerability that allows unauth… |
| 2026-11-29 14:17:04 | [CVE-2026-138379](https://nvd.nist.gov/vuln/detail/CVE-2026-138379) | Medium | 6.9 | flare-redact before 1.13.1 contains a redaction bypass vulnerability that leaks secrets because the redact() object wal… |
| 2026-11-29 14:17:04 | [CVE-2026-138380](https://nvd.nist.gov/vuln/detail/CVE-2026-138380) | Medium | 6.9 | MediaInfoLib before 26.10 contains a heap-based buffer over-read vulnerability in File_Ogg::Data_Parse() that allows at… |
| 2026-11-29 14:17:04 | [CVE-2026-138381](https://nvd.nist.gov/vuln/detail/CVE-2026-138381) | Medium | 6.9 | GNU LibreDWG 0.14 before 0.15 contains a heap use-after-free vulnerability in in_dxf.c new_object() where the OLE2FRAME… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
