# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 00:18 UTC

New CVEs published between 2026-12-14 23:20 UTC and 2026-12-15 00:18 UTC.

[Full CSV](data/new-cves-2026-12-15T00-18-43-261731Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 00:18:11 | [CVE-2026-138572](https://nvd.nist.gov/vuln/detail/CVE-2026-138572) | High | 8.7 | Cybozu Remote Service 4.1.0 through 4.1.5 contains a vulnerability where authentication is missing for critical functio… |
| 2026-12-15 00:18:15 | [CVE-2026-151411](https://nvd.nist.gov/vuln/detail/CVE-2026-151411) | Low | 2.1 | A vulnerability was identified in yii2mod yii2-editable up to 1.5. This impacts the function findModelOrCreate of the f… |
| 2026-12-15 00:18:15 | [CVE-2026-151412](https://nvd.nist.gov/vuln/detail/CVE-2026-151412) | Low | 2.1 | A security flaw has been discovered in weison-tech yii2-cms up to 1.0.2. Affected is the function behaviors of the file… |
| 2026-12-15 00:18:16 | [CVE-2026-151413](https://nvd.nist.gov/vuln/detail/CVE-2026-151413) | Low | 2.1 | A weakness has been identified in weison-tech yii2-cms up to 1.0.2. Affected by this vulnerability is the function chec… |
| 2026-12-15 00:18:16 | [CVE-2026-151807](https://nvd.nist.gov/vuln/detail/CVE-2026-151807) | Medium | 5.3 | FreshRSS is a free, self-hostable RSS aggregator. Its feed-fetch IP guard did not block RFC 8215 local-use NAT64 addres… |
| 2026-12-15 00:18:16 | [CVE-2026-65978](https://nvd.nist.gov/vuln/detail/CVE-2026-65978) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: CVE-2026-65875. Reason: This candidate is a… |
| 2026-12-15 00:18:16 | [CVE-2026-92710](https://nvd.nist.gov/vuln/detail/CVE-2026-92710) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: CVE-2026-19654. Reason: This candidate is a… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
