# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 19:20 UTC

New CVEs published between 2026-12-18 18:19 UTC and 2026-12-18 19:20 UTC.

[Full CSV](data/new-cves-2026-12-18T19-20-50-342477Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-18 19:17:46 | [CVE-2026-102528](https://nvd.nist.gov/vuln/detail/CVE-2026-102528) | High | 8.2 | Justniffer is a network TCP packet sniffer and logging tool. Versions prior to 0.6.14 contain a buffer over-read vulner… |
| 2026-12-18 19:17:52 | [CVE-2026-146652](https://nvd.nist.gov/vuln/detail/CVE-2026-146652) | High | 7.0 | In ConnectWise RMM™ scripting plugin versions prior to 1247, the plugin on Windows applied directory permissions that c… |
| 2026-12-18 19:17:54 | [CVE-2026-149359](https://nvd.nist.gov/vuln/detail/CVE-2026-149359) | High | 7.2 | The request decoding engine of WAAP Gateway, applied before the filtering engine, does not decode content encoded using… |
| 2026-12-18 19:17:58 | [CVE-2026-151697](https://nvd.nist.gov/vuln/detail/CVE-2026-151697) | High | 8.8 | A flaw was found in the Ansible Automation Platform (AAP) gateway. When an existing deployment is upgraded in place to… |
| 2026-12-18 19:17:58 | [CVE-2026-152350](https://nvd.nist.gov/vuln/detail/CVE-2026-152350) | Medium | 6.5 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in AyeCode Ltd GeoDi… |
| 2026-12-18 19:18:03 | [CVE-2026-155806](https://nvd.nist.gov/vuln/detail/CVE-2026-155806) | Medium | 6.9 | Instatic before 1.0.0 contains a missing authorization vulnerability in the site bundle export endpoint, where handleEx… |
| 2026-12-18 19:18:04 | [CVE-2026-81183](https://nvd.nist.gov/vuln/detail/CVE-2026-81183) | High | 7.1 | OSP Director Operator Dev Tools provides dev tools for OpenStack Kubernetes Operators. Prior to commit 35a1c6d946fb9de6… |
| 2026-12-18 19:18:04 | [CVE-2026-81184](https://nvd.nist.gov/vuln/detail/CVE-2026-81184) | High | 7.1 | OSP Director Operator Dev Tools provides dev tools for OpenStack Kubernetes Operators. Prior to commit 34d58cf791ec32fe… |
| 2026-12-18 19:18:04 | [CVE-2026-85752](https://nvd.nist.gov/vuln/detail/CVE-2026-85752) | High | 8.8 | Appcircle Git Clone component clones a Git repository to the build agent with the given arguments. Versions prior to 1.… |
| 2026-12-18 19:18:05 | [CVE-2026-93407](https://nvd.nist.gov/vuln/detail/CVE-2026-93407) | High | 7.1 | Shelf is a platform for tracking physical assets. Prior to version 2.0.1, several Shelf booking endpoints enforce works… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
