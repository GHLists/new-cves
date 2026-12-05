# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-05 01:19 UTC

New CVEs published between 2026-12-05 00:20 UTC and 2026-12-05 01:19 UTC.

[Full CSV](data/new-cves-2026-12-05T01-19-29-669128Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-05 01:16:40 | [CVE-2026-144497](https://nvd.nist.gov/vuln/detail/CVE-2026-144497) | High | 7.7 | Chaptarr before 0.9.999 contains an authentication bypass vulnerability that allows remote attackers to access the UI b… |
| 2026-12-05 01:16:40 | [CVE-2026-145483](https://nvd.nist.gov/vuln/detail/CVE-2026-145483) | Medium | 6.8 | GPAC through 26.07.0 contains a type confusion vulnerability in ils2d_check_changes() that allows attackers to trigger… |
| 2026-12-05 01:16:41 | [CVE-2026-145484](https://nvd.nist.gov/vuln/detail/CVE-2026-145484) | Medium | 6.8 | GPAC through 26.07.0 contains a heap buffer overflow vulnerability in stbl_AddCTS() that allows attackers to corrupt he… |
| 2026-12-05 01:16:41 | [CVE-2026-145485](https://nvd.nist.gov/vuln/detail/CVE-2026-145485) | Medium | 6.8 | GPAC through 26.07.0 contains a type confusion vulnerability in PointSet2D_Draw() that allows attackers to crash the ap… |
| 2026-12-05 01:16:41 | [CVE-2026-145486](https://nvd.nist.gov/vuln/detail/CVE-2026-145486) | Medium | 6.8 | GPAC through 26.07.0 contains a NULL pointer dereference vulnerability in gf_vrml_node_clone() that allows attackers to… |
| 2026-12-05 01:16:41 | [CVE-2026-145487](https://nvd.nist.gov/vuln/detail/CVE-2026-145487) | Medium | 6.8 | GPAC through 26.07.0 contains a heap use-after-free vulnerability in xmt_find_node() in loader_xmt.c that allows attack… |
| 2026-12-05 01:16:41 | [CVE-2026-145488](https://nvd.nist.gov/vuln/detail/CVE-2026-145488) | High | 7.1 | GPAC through 26.07.0 contains a NULL pointer dereference vulnerability that allows attackers to crash the process by su… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
