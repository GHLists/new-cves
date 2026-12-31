# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 00:18 UTC

New CVEs published between 2026-12-30 23:18 UTC and 2026-12-31 00:18 UTC.

[Full CSV](data/new-cves-2026-12-31T00-18-51-488212Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-30 23:21:05 | [CVE-2026-162413](https://nvd.nist.gov/vuln/detail/CVE-2026-162413) | Medium | 5.5 | A vulnerability was found in SourceCodester Comment System Using PHP 1.0. The affected element is an unknown function o… |
| 2026-12-30 23:21:05 | [CVE-2026-162414](https://nvd.nist.gov/vuln/detail/CVE-2026-162414) | Medium | 6.9 | A vulnerability was determined in b4rtaz distributed-llama up to 0.17.1. The impacted element is the function NnNetwork… |
| 2026-12-30 23:21:05 | [CVE-2026-162415](https://nvd.nist.gov/vuln/detail/CVE-2026-162415) | High | 7.7 | A security flaw has been discovered in Tenda AC18 15.03.05.19(6318). This impacts the function formGetDhcpServer of the… |
| 2026-12-30 23:21:05 | [CVE-2026-162416](https://nvd.nist.gov/vuln/detail/CVE-2026-162416) | High | 7.7 | A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200_B20190524. This affects the function setWiFiRepeaterConfig… |
| 2026-12-30 23:21:06 | [CVE-2026-162783](https://nvd.nist.gov/vuln/detail/CVE-2026-162783) | Medium | 6.9 | Puma is a Ruby/Rack web server built for parallelism. Prior to 7.2.3, 8.0.4, and 8.1.2, Puma's MRI MiniSSL extension ch… |
| 2026-12-30 23:21:06 | [CVE-2026-162785](https://nvd.nist.gov/vuln/detail/CVE-2026-162785) | Medium | 6.3 | Puma is a Ruby/Rack web server built for parallelism. From 8.0.0 until 8.0.4 and 8.1.2, Puma's JRuby HTTP parser matche… |
| 2026-12-30 23:21:07 | [CVE-2026-162791](https://nvd.nist.gov/vuln/detail/CVE-2026-162791) | High | 8.7 | Puma is a Ruby/Rack web server built for parallelism. Prior to 7.2.2 and 8.0.3, Puma immediately retries accept after E… |
| 2026-12-30 23:21:07 | [CVE-2026-162792](https://nvd.nist.gov/vuln/detail/CVE-2026-162792) | Medium | 6.3 | Puma is a Ruby/Rack web server built for parallelism. From 3.12.0 until 7.2.2 and 8.0.3, Puma decodes SSL bind query va… |
| 2026-12-30 23:21:07 | [CVE-2026-162793](https://nvd.nist.gov/vuln/detail/CVE-2026-162793) | High | 7.1 | Faveo Helpdesk is an open source ticketing system. Prior to version 2.0.4.B.1, the `close` handler in the agent `Ticket… |
| 2026-12-30 23:21:07 | [CVE-2026-162794](https://nvd.nist.gov/vuln/detail/CVE-2026-162794) | High | 8.2 | Puma is a Ruby/Rack web server built for parallelism. From 3.8.0 until 7.2.2 and 8.0.3, Puma can perform blocking, time… |
| 2026-12-30 23:21:07 | [CVE-2026-162795](https://nvd.nist.gov/vuln/detail/CVE-2026-162795) | Medium | 6.9 | Puma is a Ruby/Rack web server built for parallelism. From 5.0.3 until 7.2.2 and 8.0.3, Puma sorts the reactor’s waitin… |
| 2026-12-30 23:21:07 | [CVE-2026-162797](https://nvd.nist.gov/vuln/detail/CVE-2026-162797) | Medium | 6.9 | Puma is a Ruby/Rack web server built for parallelism. From 5.0.0 until 7.2.2 and 8.0.3, single-mode Puma with the defau… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
