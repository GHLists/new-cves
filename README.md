# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 16:18 UTC

New CVEs published between 2026-12-02 15:19 UTC and 2026-12-02 16:18 UTC.

[Full CSV](data/new-cves-2026-12-02T16-18-59-968275Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 16:17:47 | [CVE-2026-135496](https://nvd.nist.gov/vuln/detail/CVE-2026-135496) | Low | 2.1 | VS Event List plugin for WordPress before 20.6 contains a stored cross-site scripting vulnerability in the event-summar… |
| 2026-12-02 16:17:52 | [CVE-2026-142009](https://nvd.nist.gov/vuln/detail/CVE-2026-142009) | Low | 1.9 | A flaw has been found in OpenCart up to 4.1.0.4. The impacted element is the function index of the file upload/catalog/… |
| 2026-12-02 16:17:52 | [CVE-2026-142083](https://nvd.nist.gov/vuln/detail/CVE-2026-142083) | High | 7.1 | Netatalk 4.0.0 before 4.6.1 contains a NULL pointer dereference vulnerability in getstatus() in etc/papd/main.c, which… |
| 2026-12-02 16:17:52 | [CVE-2026-142084](https://nvd.nist.gov/vuln/detail/CVE-2026-142084) | Medium | 5.3 | Netatalk 4.0.0 before 4.6.1 contains a stack-based out-of-bounds write vulnerability in cq_font_answer() in etc/papd/qu… |
| 2026-12-02 16:17:53 | [CVE-2026-142085](https://nvd.nist.gov/vuln/detail/CVE-2026-142085) | High | 7.1 | Netatalk 4.0.0 before 4.6.1 contains an out-of-bounds write vulnerability in the pap client (bin/pap/pap.c), which uses… |
| 2026-12-02 16:17:53 | [CVE-2026-142086](https://nvd.nist.gov/vuln/detail/CVE-2026-142086) | Medium | 6.3 | Netatalk 3.1.2 before 4.6.1 contains an improper link resolution vulnerability in delete_vetoed_files() in etc/afpd/fil… |
| 2026-12-02 16:17:53 | [CVE-2026-142087](https://nvd.nist.gov/vuln/detail/CVE-2026-142087) | High | 7.3 | Netatalk 4.5.0 before 4.6.1 contains an improper link resolution vulnerability in cnid_sqlite_open() in libatalk/cnid/s… |
| 2026-12-02 16:17:53 | [CVE-2026-142088](https://nvd.nist.gov/vuln/detail/CVE-2026-142088) | Medium | 6.0 | Netatalk 4.0.0 before 4.6.1 contains a stack-based buffer overflow vulnerability in atalkd, where the ZIP GNIREPLY hand… |
| 2026-12-02 16:17:53 | [CVE-2026-142089](https://nvd.nist.gov/vuln/detail/CVE-2026-142089) | Low | 2.3 | Netatalk 4.0.0 before 4.6.1 contains an out-of-bounds read vulnerability in nbp_parse() in libatalk/nbp/nbp_util.c, whi… |
| 2026-12-02 16:17:53 | [CVE-2026-142090](https://nvd.nist.gov/vuln/detail/CVE-2026-142090) | Medium | 6.0 | Netatalk 4.0.0 before 4.6.1 contains a stack-based buffer overflow vulnerability in add_zones() in contrib/macipgw/maci… |
| 2026-12-02 16:17:54 | [CVE-2026-142136](https://nvd.nist.gov/vuln/detail/CVE-2026-142136) | High | 8.1 | A flaw was found in the Keycloak Operator, which is used to manage Keycloak instances on Kubernetes and OpenShift. The… |
| 2026-12-02 16:17:54 | [CVE-2026-58267](https://nvd.nist.gov/vuln/detail/CVE-2026-58267) | Medium | 6.5 | ShellHub is an SSH gateway. Prior to version 0.26.0-rc.1, UpdateNamespaceMember in api/services/member.go checks whethe… |
| 2026-12-02 16:17:56 | [CVE-2026-61657](https://nvd.nist.gov/vuln/detail/CVE-2026-61657) | High | 7.5 | Zserio is a framework for serializing structured data with a compact and efficient way with low overhead. The fix for G… |
| 2026-12-02 16:17:56 | [CVE-2026-75519](https://nvd.nist.gov/vuln/detail/CVE-2026-75519) | High | 8.8 | anymd is a Model Context Protocol server for reading PDF documents. Prior to version 2.4.1, the read_pdf tool accepted… |
| 2026-12-02 16:17:56 | [CVE-2026-75527](https://nvd.nist.gov/vuln/detail/CVE-2026-75527) | Medium | 6.9 | lettersanitizer is a DOM-based HTML email sanitizer for in-browser email rendering. Prior to version 1.0.8, there is a… |
| 2026-12-02 16:17:57 | [CVE-2026-75611](https://nvd.nist.gov/vuln/detail/CVE-2026-75611) | Medium | 6.5 | Ghostwriter is the SpecterOps project management and reporting engine. Prior to 7.2.1, OplogEntryConsumer.connect() in… |
| 2026-12-02 16:17:57 | [CVE-2026-76091](https://nvd.nist.gov/vuln/detail/CVE-2026-76091) | Medium | 6.5 | go-base is a Go RESTful API Boilerplate template with JWT Authentication, backed by PostgreSQL. Prior to version 2026-0… |
| 2026-12-02 16:17:57 | [CVE-2026-76092](https://nvd.nist.gov/vuln/detail/CVE-2026-76092) | Critical | 9.2 | MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.25.0 to before version 0.43.1,… |
| 2026-12-02 16:17:57 | [CVE-2026-76093](https://nvd.nist.gov/vuln/detail/CVE-2026-76093) | Low | 2.3 | MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.13.0 to before version 0.43.1,… |
| 2026-12-02 16:17:57 | [CVE-2026-76094](https://nvd.nist.gov/vuln/detail/CVE-2026-76094) | High | 7.7 | MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.4.1 to before version 0.43.1,… |
| 2026-12-02 16:17:57 | [CVE-2026-76095](https://nvd.nist.gov/vuln/detail/CVE-2026-76095) | Medium | 6.8 | MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.35.0 to before version 0.43.1,… |
| 2026-12-02 16:17:57 | [CVE-2026-76097](https://nvd.nist.gov/vuln/detail/CVE-2026-76097) | Medium | 5.7 | MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.25.0 to before version 0.43.1,… |
| 2026-12-02 16:17:58 | [CVE-2026-76099](https://nvd.nist.gov/vuln/detail/CVE-2026-76099) | Critical | 9.0 | MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.9.3 to before version 0.43.1,… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
