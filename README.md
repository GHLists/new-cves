# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-25 16:21 UTC

New CVEs published between 2026-12-25 15:18 UTC and 2026-12-25 16:21 UTC.

[Full CSV](data/new-cves-2026-12-25T16-21-34-045896Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-25 16:18:29 | [CVE-2026-160020](https://nvd.nist.gov/vuln/detail/CVE-2026-160020) | High | 8.6 | ai-jail 3.8.0 before 3.10.2 contains a protection mechanism failure in --protect-git-metadata that allows sandboxed pro… |
| 2026-12-25 16:18:29 | [CVE-2026-160021](https://nvd.nist.gov/vuln/detail/CVE-2026-160021) | High | 8.7 | Taskosaur before 0.1.4 contains an authorization bypass vulnerability in JiraSyncService that allows authenticated user… |
| 2026-12-25 16:18:29 | [CVE-2026-160022](https://nvd.nist.gov/vuln/detail/CVE-2026-160022) | High | 7.2 | Taskosaur before 0.1.4 contains an incorrect authorization vulnerability in RolesGuard that allows authenticated users… |
| 2026-12-25 16:18:29 | [CVE-2026-160023](https://nvd.nist.gov/vuln/detail/CVE-2026-160023) | High | 8.7 | Magnitude CLI before 0.1.4 contains a permissive cross-domain policy vulnerability in isAllowedCorsOrigin() of the ACN… |
| 2026-12-25 16:18:30 | [CVE-2026-160024](https://nvd.nist.gov/vuln/detail/CVE-2026-160024) | High | 8.7 | Websoft9 before 2.4.7 contains a missing authentication vulnerability in the apphub control-plane API that skips API ke… |
| 2026-12-25 16:18:30 | [CVE-2026-160025](https://nvd.nist.gov/vuln/detail/CVE-2026-160025) | High | 8.7 | Websoft9 before 2.4.7 contains a hard-coded credential vulnerability that allows attackers to authenticate to the apphu… |
| 2026-12-25 16:18:30 | [CVE-2026-160026](https://nvd.nist.gov/vuln/detail/CVE-2026-160026) | Medium | 6.0 | IoTSharp through 3.6.1 contains an authorization bypass vulnerability in RulesController.SaveDiagram and SaveDiagramV t… |
| 2026-12-25 16:18:30 | [CVE-2026-160027](https://nvd.nist.gov/vuln/detail/CVE-2026-160027) | High | 7.1 | FastapiAdmin before 3.5.3 contains an authorization bypass vulnerability in CRUDBase.delete that omits the role data_sc… |
| 2026-12-25 16:18:30 | [CVE-2026-160028](https://nvd.nist.gov/vuln/detail/CVE-2026-160028) | High | 7.0 | barebox before 2026.04.3 and 2026.05.0 before 2026.11.0 contains an out-of-bounds write vulnerability in usb_parse_conf… |
| 2026-12-25 16:18:30 | [CVE-2026-160029](https://nvd.nist.gov/vuln/detail/CVE-2026-160029) | Medium | 6.9 | Arcjet Python SDK before 1.1.0 contains an uncontrolled recursion vulnerability in its WebAssembly sensitive informatio… |
| 2026-12-25 16:18:31 | [CVE-2026-160030](https://nvd.nist.gov/vuln/detail/CVE-2026-160030) | Medium | 6.9 | Arcjet Go SDK before 1.0.0-rc.2 contains an incomplete redaction vulnerability in redact.Redact() that applies incorrec… |
| 2026-12-25 16:18:31 | [CVE-2026-160031](https://nvd.nist.gov/vuln/detail/CVE-2026-160031) | Medium | 6.9 | Arcjet Go SDK before 1.0.0-rc.2 contains an uncontrolled recursion vulnerability in the bundled WebAssembly sensitive i… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
