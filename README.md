# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 02:22 UTC

New CVEs published between 2026-12-02 01:20 UTC and 2026-12-02 02:22 UTC.

[Full CSV](data/new-cves-2026-12-02T02-22-16-308239Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 02:17:39 | [CVE-2026-122995](https://nvd.nist.gov/vuln/detail/CVE-2026-122995) | Medium | 6.9 | Use of hard-coded cryptographic key in ASUS Tinker Board 3N firmware: cryptographic key material used for the device’s… |
| 2026-12-02 02:17:41 | [CVE-2026-122998](https://nvd.nist.gov/vuln/detail/CVE-2026-122998) | High | 8.5 | An improper verification of source of a communication channel vulnerability in ASUS System Control Interface v3 and Sys… |
| 2026-12-02 02:17:41 | [CVE-2026-124614](https://nvd.nist.gov/vuln/detail/CVE-2026-124614) | High | 7.1 | Stack-based Buffer Overflow in ASUS Router firmware allows an unauthenticated user on the adjacent network to cause a d… |
| 2026-12-02 02:17:41 | [CVE-2026-141590](https://nvd.nist.gov/vuln/detail/CVE-2026-141590) | High | 8.6 | LimeSurvey 6.16.0 before 7.10.0 contains an authorization bypass vulnerability in the participant table restore functio… |
| 2026-12-02 02:17:42 | [CVE-2026-141591](https://nvd.nist.gov/vuln/detail/CVE-2026-141591) | Critical | 9.2 | mcp-fetch-server 1.1.0 before 1.2.0 contains a server-side request forgery vulnerability in validateUrl and validateRes… |
| 2026-12-02 02:17:42 | [CVE-2026-141592](https://nvd.nist.gov/vuln/detail/CVE-2026-141592) | High | 8.5 | Kangas before 2.4.12 contains an eval injection vulnerability that allows attackers to execute Python code by embedding… |
| 2026-12-02 02:17:42 | [CVE-2026-141593](https://nvd.nist.gov/vuln/detail/CVE-2026-141593) | High | 8.5 | HENDRICS 6.0 through 8.5.1 contains an eval injection vulnerability in read_from_netcdf() in hendrics/io.py that passes… |
| 2026-12-02 02:17:42 | [CVE-2026-141594](https://nvd.nist.gov/vuln/detail/CVE-2026-141594) | High | 8.5 | kafe2 through 2.11.0 contains an unsafe deserialization vulnerability in YamlReaderMixin that allows attackers to execu… |
| 2026-12-02 02:17:42 | [CVE-2026-141595](https://nvd.nist.gov/vuln/detail/CVE-2026-141595) | High | 8.7 | libexpat through 2.11.0 contains a denial of service vulnerability in storeAtts() in lib/xmlparse.c that scans valueles… |
| 2026-12-02 02:17:42 | [CVE-2026-141596](https://nvd.nist.gov/vuln/detail/CVE-2026-141596) | High | 8.2 | libexpat through 2.11.0 contains a NULL pointer dereference vulnerability in doContent() in lib/xmlparse.c that mishand… |
| 2026-12-02 02:17:43 | [CVE-2026-141597](https://nvd.nist.gov/vuln/detail/CVE-2026-141597) | Medium | 4.8 | Typemill 2.24.0 before 2.28.1 contains a stored cross-site scripting vulnerability that allows users with the manager r… |
| 2026-12-02 02:17:43 | [CVE-2026-141598](https://nvd.nist.gov/vuln/detail/CVE-2026-141598) | High | 8.2 | wcmatch before 13.0 contains a regular expression denial of service vulnerability that allows attackers to exhaust CPU… |
| 2026-12-02 02:17:43 | [CVE-2026-141599](https://nvd.nist.gov/vuln/detail/CVE-2026-141599) | High | 8.7 | Trigger.dev 4.5.1 before 4.8.10 contains an improper authorization vulnerability in the /resources/taskruns/:runParam/d… |
| 2026-12-02 02:17:43 | [CVE-2026-141600](https://nvd.nist.gov/vuln/detail/CVE-2026-141600) | High | 8.6 | CyberPanel 2.4.2 before 3.0.12 contains an OS command injection vulnerability in the AI Scanner worker file API in aiSc… |
| 2026-12-02 02:17:43 | [CVE-2026-141601](https://nvd.nist.gov/vuln/detail/CVE-2026-141601) | Medium | 6.9 | Snarkdown through 2.0.0 contains a denial of service vulnerability in parse() in src/index.js that rescans the entire a… |
| 2026-12-02 02:17:43 | [CVE-2026-16688](https://nvd.nist.gov/vuln/detail/CVE-2026-16688) | Medium | 5.3 | Missing Authentication for Critical Function in certain ASUS router firmware allows an unauthenticated adjacent attacke… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
