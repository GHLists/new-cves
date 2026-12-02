# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 11:21 UTC

New CVEs published between 2026-12-02 10:20 UTC and 2026-12-02 11:21 UTC.

[Full CSV](data/new-cves-2026-12-02T11-21-01-861885Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 11:17:35 | [CVE-2026-125666](https://nvd.nist.gov/vuln/detail/CVE-2026-125666) | High | 8.1 | Zohocorp ManageEngine ADManager Plus version below 8050 was affected by a missing authorization vulnerability in the AD… |
| 2026-12-02 11:17:36 | [CVE-2026-125670](https://nvd.nist.gov/vuln/detail/CVE-2026-125670) | High | 8.8 | Zohocorp ManageEngine ADManager Plus version below 8050 was affected by an authorization bypass vulnerability in the Mo… |
| 2026-12-02 11:17:36 | [CVE-2026-125682](https://nvd.nist.gov/vuln/detail/CVE-2026-125682) | High | 8.8 | Zohocorp ManageEngine ADManager Plus version below 8043 was affected by an authenticated PowerShell command injection v… |
| 2026-12-02 11:17:36 | [CVE-2026-125684](https://nvd.nist.gov/vuln/detail/CVE-2026-125684) | High | 8.8 | Zohocorp ManageEngine ADManager Plus version below 8043 was affected by authenticated XML External Entity (XXE) injecti… |
| 2026-12-02 11:17:36 | [CVE-2026-125692](https://nvd.nist.gov/vuln/detail/CVE-2026-125692) | High | 8.5 | Zohocorp ManageEngine ADManager Plus version below 8043 was affected by a privilege escalation vulnerability that allow… |
| 2026-12-02 11:17:36 | [CVE-2026-125693](https://nvd.nist.gov/vuln/detail/CVE-2026-125693) | High | 8.0 | Zohocorp ManageEngine ADManager Plus version below 8050 was affected by high-privilege arbitrary code execution vulnera… |
| 2026-12-02 11:17:36 | [CVE-2026-125737](https://nvd.nist.gov/vuln/detail/CVE-2026-125737) | High | 7.5 | Zohocorp ManageEngine ADManager Plus version below 8043 was affected by a authorization vulnerability in the Custom Fun… |
| 2026-12-02 11:17:37 | [CVE-2026-129729](https://nvd.nist.gov/vuln/detail/CVE-2026-129729) | Medium | 6.8 | Out-of-bounds read in the scdemu.sys driver of PowerISO for Windows. The driver does not verify that the ValueLength fi… |
| 2026-12-02 11:17:37 | [CVE-2026-129730](https://nvd.nist.gov/vuln/detail/CVE-2026-129730) | Medium | 6.8 | Heap-based buffer overflow in the scdemu.sys driver of PowerISO for Windows. When building the table of contents of a d… |
| 2026-12-02 11:17:37 | [CVE-2026-129732](https://nvd.nist.gov/vuln/detail/CVE-2026-129732) | Medium | 6.8 | Divide-by-zero in the scdemu.sys driver of PowerISO for Windows. When mounting an image via IOCTL 0x80002000, the drive… |
| 2026-12-02 11:17:37 | [CVE-2026-140990](https://nvd.nist.gov/vuln/detail/CVE-2026-140990) | Low | 2.3 | In Eclipse BaSyx Go Components versions up to and including 1.1.5, ABAC-enabled deployments evaluate casts and comparis… |
| 2026-12-02 11:17:37 | [CVE-2026-141092](https://nvd.nist.gov/vuln/detail/CVE-2026-141092) | Medium | 6.0 | In Eclipse BaSyx Go Components versions up to and including 1.1.5, ABAC-enabled deployments evaluate the `$contains`, `… |
| 2026-12-02 11:17:37 | [CVE-2026-142005](https://nvd.nist.gov/vuln/detail/CVE-2026-142005) | Critical | 9.8 | Wren:AM up to and including 15.3.0 deserializes the jato.clientSession request parameter of the legacy JATO user interf… |
| 2026-12-02 11:17:37 | [CVE-2026-18764](https://nvd.nist.gov/vuln/detail/CVE-2026-18764) | High | 8.2 | Zohocorp ManageEngine ADManager Plus version below 8042 was affected by an authenticated command injection vulnerabilit… |
| 2026-12-02 11:17:37 | [CVE-2026-129728](https://nvd.nist.gov/vuln/detail/CVE-2026-129728) | High | 8.5 | Missing authorization checks in the scdemu.sys driver of PowerISO for Windows. The driver accepts user-controlled Windo… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
