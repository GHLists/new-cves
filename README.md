# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 20:21 UTC

New CVEs published between 2026-12-02 19:19 UTC and 2026-12-02 20:21 UTC.

[Full CSV](data/new-cves-2026-12-02T20-21-44-91078Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 20:19:07 | [CVE-2026-104371](https://nvd.nist.gov/vuln/detail/CVE-2026-104371) | Low | 2.1 | The application shell loads Bootstrap 3.3.7 CSS from `maxcdn.bootstrapcdn.com` without an `integrity` attribute:\n\n```… |
| 2026-12-02 20:19:08 | [CVE-2026-104372](https://nvd.nist.gov/vuln/detail/CVE-2026-104372) | Low | 2.1 | The repository declares 38 devDependencies and 41 runtime dependencies pinned to 2016-2017 versions and commits no `pac… |
| 2026-12-02 20:19:08 | [CVE-2026-104373](https://nvd.nist.gov/vuln/detail/CVE-2026-104373) | Medium | 6.3 | The gulp build script hardcodes the internal SSA SMB/UNC share used as the development deployment target:\n\n```js\nvar… |
| 2026-12-02 20:19:08 | [CVE-2026-104374](https://nvd.nist.gov/vuln/detail/CVE-2026-104374) | None | 0.0 | The repository is SSA's 2018 fork of GitHub Inc.'s `github/government.github.com` marketing site, created solely to con… |
| 2026-12-02 20:19:08 | [CVE-2026-104375](https://nvd.nist.gov/vuln/detail/CVE-2026-104375) | Medium | 5.3 | The Genesys demo page — deployed publicly at `https://ssagov.github.io/genesys/demo/genesys-demo.html` and linked from… |
| 2026-12-02 20:20:31 | [CVE-2026-133304](https://nvd.nist.gov/vuln/detail/CVE-2026-133304) | Medium | 5.7 | Docker Desktop versions before 4.101.0 insufficiently restricted internal network addresses, allowing a malicious conta… |
| 2026-12-02 20:20:39 | [CVE-2026-141517](https://nvd.nist.gov/vuln/detail/CVE-2026-141517) | High | 7.2 | Improper resolution of path equivalence in the private state protection of Strands Box before 0.2.0 on macOS might allo… |
| 2026-12-02 20:20:39 | [CVE-2026-141548](https://nvd.nist.gov/vuln/detail/CVE-2026-141548) | Low | 3.3 | pymonocypher uses cython to wrap the Monocypher C library. From 4.0.2.4 until 4.0.3.6, argon2i_32 in c_monocypher.pyx m… |
| 2026-12-02 20:20:40 | [CVE-2026-141554](https://nvd.nist.gov/vuln/detail/CVE-2026-141554) | Low | 3.1 | AG2 is an open-source AgentOS. From 0.13.3 until 1.3.4, SandboxShellTool configured with readonly=True and ignore can r… |
| 2026-12-02 20:20:40 | [CVE-2026-141553](https://nvd.nist.gov/vuln/detail/CVE-2026-141553) | Medium | 5.5 | termux-sync is an open source tool for backing up and restoring a Termux environment across devices. Prior to 1.3.8, te… |
| 2026-12-02 20:20:45 | [CVE-2026-142441](https://nvd.nist.gov/vuln/detail/CVE-2026-142441) | High | 7.5 | A flaw was found in netty-handler. When processing IP (Internet Protocol) access control rules, the filter improperly d… |
| 2026-12-02 20:20:46 | [CVE-2026-142446](https://nvd.nist.gov/vuln/detail/CVE-2026-142446) | Medium | 6.5 | A flaw was found in netty-handler. An unauthenticated remote attacker can exploit this vulnerability by sending a Trans… |
| 2026-12-02 20:20:48 | [CVE-2026-142541](https://nvd.nist.gov/vuln/detail/CVE-2026-142541) | Medium | 6.3 | Improper Neutralization of Argument Delimiters in a Command (CWE-88) in add-and-commit from 5.0.0 before 11.0.0 allows… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
