# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 22:19 UTC

New CVEs published between 2026-12-01 21:19 UTC and 2026-12-01 22:19 UTC.

[Full CSV](data/new-cves-2026-12-01T22-19-53-977742Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 22:17:52 | [CVE-2026-118062](https://nvd.nist.gov/vuln/detail/CVE-2026-118062) | High | 7.3 | A relative path traversal vulnerability was identified in Kibana. A low-privileged attacker with permissions to manage… |
| 2026-12-01 22:17:52 | [CVE-2026-118499](https://nvd.nist.gov/vuln/detail/CVE-2026-118499) | High | 7.3 | A relative path traversal vulnerability was identified in Kibana's Fleet output management functionality. An attacker w… |
| 2026-12-01 22:17:52 | [CVE-2026-119150](https://nvd.nist.gov/vuln/detail/CVE-2026-119150) | Medium | 6.5 | An issue was discovered in Elasticsearch where a specially crafted search query can drive uncontrolled recursion in a s… |
| 2026-12-01 22:17:53 | [CVE-2026-119256](https://nvd.nist.gov/vuln/detail/CVE-2026-119256) | Medium | 6.5 | An issue was discovered in Kibana where a specially crafted request can lead to a denial of service (DoS). An authentic… |
| 2026-12-01 22:17:57 | [CVE-2026-139854](https://nvd.nist.gov/vuln/detail/CVE-2026-139854) | Medium | 4.3 | Missing Authorization (CWE-862) in Kibana can lead to unauthorized cross-space data modification via Accessing Function… |
| 2026-12-01 22:17:57 | [CVE-2026-139864](https://nvd.nist.gov/vuln/detail/CVE-2026-139864) | Medium | 4.3 | A query construction issue was identified in Kibana's Fleet agent CSV report generation feature that could allow an att… |
| 2026-12-01 22:17:58 | [CVE-2026-139938](https://nvd.nist.gov/vuln/detail/CVE-2026-139938) |  |  | In HHVM prior to 69cfc9f046a3ac4720e9790686c5cc6adc04a3d9, SplDoublyLinkedList implemented Serializable and provided a… |
| 2026-12-01 22:18:02 | [CVE-2026-141144](https://nvd.nist.gov/vuln/detail/CVE-2026-141144) | Medium | 6.5 | An integer overflow vulnerability in Elasticsearch SQL INSERT string processing can bypass the result-size limit and le… |
| 2026-12-01 22:18:02 | [CVE-2026-141147](https://nvd.nist.gov/vuln/detail/CVE-2026-141147) | Medium | 4.3 | A missing authorization vulnerability in Kibana allows a user with Stack Rules All privileges in one space to mark acti… |
| 2026-12-01 22:18:03 | [CVE-2026-141530](https://nvd.nist.gov/vuln/detail/CVE-2026-141530) | Low | 3.1 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:03 | [CVE-2026-141531](https://nvd.nist.gov/vuln/detail/CVE-2026-141531) | Low | 3.1 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:03 | [CVE-2026-141532](https://nvd.nist.gov/vuln/detail/CVE-2026-141532) | Low | 3.7 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:03 | [CVE-2026-141535](https://nvd.nist.gov/vuln/detail/CVE-2026-141535) | Low | 3.7 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:03 | [CVE-2026-141536](https://nvd.nist.gov/vuln/detail/CVE-2026-141536) | Low | 3.7 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:03 | [CVE-2026-141537](https://nvd.nist.gov/vuln/detail/CVE-2026-141537) | Low | 3.7 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:04 | [CVE-2026-141538](https://nvd.nist.gov/vuln/detail/CVE-2026-141538) | Medium | 4.8 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:04 | [CVE-2026-141539](https://nvd.nist.gov/vuln/detail/CVE-2026-141539) | Medium | 4.8 | Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.… |
| 2026-12-01 22:18:04 | [CVE-2026-141540](https://nvd.nist.gov/vuln/detail/CVE-2026-141540) | High | 7.0 | External control of file path in trino-storage plugin for trinodb by ebyhr versions through 477 allows remote authentic… |
| 2026-12-01 22:18:12 | [CVE-2026-76629](https://nvd.nist.gov/vuln/detail/CVE-2026-76629) | Medium | 5.3 | STACKIT Workflows prior to 2026-08-19 contained a server-side request forgery vulnerability in the DAG repository valid… |
| 2026-12-01 22:18:12 | [CVE-2026-76630](https://nvd.nist.gov/vuln/detail/CVE-2026-76630) | Medium | 5.3 | STACKIT Workflows prior to 2026-08-19 contained an information disclosure vulnerability in the DAG repository validatio… |
| 2026-12-01 22:18:12 | [CVE-2026-76631](https://nvd.nist.gov/vuln/detail/CVE-2026-76631) | Medium | 5.3 | STACKIT Workflows prior to 2026-08-19 contained an uncaught exception vulnerability in the Workflows API instance creat… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
