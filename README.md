# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 09:19 UTC

New CVEs published between 2026-12-03 08:21 UTC and 2026-12-03 09:19 UTC.

[Full CSV](data/new-cves-2026-12-03T09-19-02-402893Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 09:18:26 | [CVE-2026-111586](https://nvd.nist.gov/vuln/detail/CVE-2026-111586) | High | 7.5 | Improper limitation of a pathname to a restricted directory in the remote file transfer functionality of TeamViewer Ful… |
| 2026-12-03 09:18:27 | [CVE-2026-118469](https://nvd.nist.gov/vuln/detail/CVE-2026-118469) | High | 7.5 | A flaw was found in 389 Directory Server. The Virtual List View (VLV) request control's beforeCount field is not valida… |
| 2026-12-03 09:18:27 | [CVE-2026-125686](https://nvd.nist.gov/vuln/detail/CVE-2026-125686) | High | 7.8 | Improper validation of user-supplied pointers and uninitialized output data in the TeamViewer Audio kernel driver (TV_A… |
| 2026-12-03 09:18:27 | [CVE-2026-125687](https://nvd.nist.gov/vuln/detail/CVE-2026-125687) | High | 7.0 | Improper access control in the local inter-process communication (IPC) interface of the TeamViewer Service (TeamViewer_… |
| 2026-12-03 09:18:27 | [CVE-2026-125688](https://nvd.nist.gov/vuln/detail/CVE-2026-125688) | High | 8.8 | An out-of-bounds write in the screen-image decoder of TeamViewer Full Client for Linux prior to version 15.84 allows a… |
| 2026-12-03 09:18:27 | [CVE-2026-125689](https://nvd.nist.gov/vuln/detail/CVE-2026-125689) | High | 8.8 | An out-of-bounds write vulnerability in TeamViewer Full Client prior to version 15.84 has been identified in the viewer… |
| 2026-12-03 09:18:27 | [CVE-2026-133635](https://nvd.nist.gov/vuln/detail/CVE-2026-133635) | Medium | 6.8 | Danfoss Icon2 App versions up to and including 1.3.15 contain a hard-coded, Base64-encoded credential for the Danfoss o… |
| 2026-12-03 09:18:28 | [CVE-2026-142711](https://nvd.nist.gov/vuln/detail/CVE-2026-142711) | Low | 1.9 | A vulnerability was determined in YouPin898 UURent 3.2.39.232. This impacts an unknown function in the library usafe.sy… |
| 2026-12-03 09:18:28 | [CVE-2026-67168](https://nvd.nist.gov/vuln/detail/CVE-2026-67168) | Medium | 4.6 | HCL BigFix UI is affected by an HTML injection vulnerability where the Fixlet description field does not sanitize user-… |
| 2026-12-03 09:18:30 | [CVE-2026-92373](https://nvd.nist.gov/vuln/detail/CVE-2026-92373) | High | 7.5 | Improper access control in the local inter-process communication (IPC) interface of TeamViewer Remote Management Backup… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
