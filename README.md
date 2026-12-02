# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 06:20 UTC

New CVEs published between 2026-12-02 05:22 UTC and 2026-12-02 06:20 UTC.

[Full CSV](data/new-cves-2026-12-02T06-20-33-111838Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 06:17:21 | [CVE-2026-105418](https://nvd.nist.gov/vuln/detail/CVE-2026-105418) | Medium | 5.5 | The SocketCAN socket layer in subsys/net/lib/sockets/sockets_can.c dereferences a NULL device pointer when a NET_SOL_CA… |
| 2026-12-02 06:17:24 | [CVE-2026-129346](https://nvd.nist.gov/vuln/detail/CVE-2026-129346) | Medium | 5.3 | EasyCTF Improved provided by pmakino contains a missing authorization vulnerability. The questions may be leaked before… |
| 2026-12-02 06:17:25 | [CVE-2026-131965](https://nvd.nist.gov/vuln/detail/CVE-2026-131965) |  |  | The ActivityPub WordPress plugin before 9.4.4 does not properly validate the remote media it caches when displaying com… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
