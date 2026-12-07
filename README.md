# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-07 05:20 UTC

New CVEs published between 2026-12-07 04:21 UTC and 2026-12-07 05:20 UTC.

[Full CSV](data/new-cves-2026-12-07T05-20-40-474987Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-07 05:18:56 | [CVE-2026-118892](https://nvd.nist.gov/vuln/detail/CVE-2026-118892) | High | 7.1 | Allocation of Resources Without Limits or Throttling vulnerability in the HTTP transport of ScriptKittyOS beam_mcp allo… |
| 2026-12-07 05:19:00 | [CVE-2026-125657](https://nvd.nist.gov/vuln/detail/CVE-2026-125657) | High | 8.7 | Allocation of Resources Without Limits or Throttling vulnerability in ash-project ash_graphql allows a client that can… |
| 2026-12-07 05:19:01 | [CVE-2026-129345](https://nvd.nist.gov/vuln/detail/CVE-2026-129345) | Medium | 6.0 | Allocation of Resources Without Limits or Throttling vulnerability in BeamMCP.Schema in ScriptKittyOS beam_mcp allows a… |
| 2026-12-07 05:19:01 | [CVE-2026-130415](https://nvd.nist.gov/vuln/detail/CVE-2026-130415) | High | 8.2 | Inefficient Algorithmic Complexity vulnerability in Absinthe.Relay.Connection in absinthe-graphql absinthe_relay allows… |
| 2026-12-07 05:19:02 | [CVE-2026-137446](https://nvd.nist.gov/vuln/detail/CVE-2026-137446) | Low | 2.1 | Incorrect Authorization vulnerability in ash-project ash allows an actor whom the policies deny a generic action to mak… |
| 2026-12-07 05:19:02 | [CVE-2026-145860](https://nvd.nist.gov/vuln/detail/CVE-2026-145860) | High | 8.5 | A vulnerability was found in Edimax BR-6288ACL 1.12. This vulnerability affects the function formWlSiteSurvey of the fi… |
| 2026-12-07 05:19:03 | [CVE-2026-145861](https://nvd.nist.gov/vuln/detail/CVE-2026-145861) | High | 8.6 | A vulnerability was determined in Edimax BR-6288ACL 1.12. This issue affects some unknown processing of the file /gofor… |
| 2026-12-07 05:19:03 | [CVE-2026-145862](https://nvd.nist.gov/vuln/detail/CVE-2026-145862) | Low | 2.0 | A vulnerability was identified in Edimax BR-6288ACL 1.12. Impacted is an unknown function of the file /goform/formFilte… |
| 2026-12-07 05:19:04 | [CVE-2026-145863](https://nvd.nist.gov/vuln/detail/CVE-2026-145863) | Medium | 5.5 | A security flaw has been discovered in itsourcecode Restaurant Management System 1.0. The affected element is an unknow… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
