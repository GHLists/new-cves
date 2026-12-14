# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 20:23 UTC

New CVEs published between 2026-12-14 19:20 UTC and 2026-12-14 20:23 UTC.

[Full CSV](data/new-cves-2026-12-14T20-23-19-399445Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 20:18:33 | [CVE-2026-107101](https://nvd.nist.gov/vuln/detail/CVE-2026-107101) | Critical | 9.2 | An authentication bypass via host header injection vulnerability, exists in HX version 10.0.5. It leads to the attacker… |
| 2026-12-14 20:18:33 | [CVE-2026-107105](https://nvd.nist.gov/vuln/detail/CVE-2026-107105) | Critical | 9.2 | An unauthenticated remote attacker with access to an HX Console 10.0.5, may send specially-crafted data to the HX conso… |
| 2026-12-14 20:18:34 | [CVE-2026-13403](https://nvd.nist.gov/vuln/detail/CVE-2026-13403) | Critical | 10.0 | An unauthenticated user executes arbitrary commands on the Trellix HX Console 10.0.5, it exposes a PDF generation endpo… |
| 2026-12-14 20:18:39 | [CVE-2026-150227](https://nvd.nist.gov/vuln/detail/CVE-2026-150227) | High | 8.7 | OpenClaw before 2026.10.1 contains an arbitrary code execution vulnerability in skill install flows, where the workspac… |
| 2026-12-14 20:18:46 | [CVE-2026-151244](https://nvd.nist.gov/vuln/detail/CVE-2026-151244) | Medium | 5.5 | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.3. The impacted element is the function delete of the f… |
| 2026-12-14 20:18:46 | [CVE-2026-151245](https://nvd.nist.gov/vuln/detail/CVE-2026-151245) | Medium | 5.5 | A vulnerability was identified in vllm-project vLLM up to 0.35.0. This affects the function fused_moe_int8_impl of the… |
| 2026-12-14 20:18:46 | [CVE-2026-151243](https://nvd.nist.gov/vuln/detail/CVE-2026-151243) | Medium | 5.5 | A vulnerability was found in eosphoros-ai DB-GPT up to 0.8.3. The affected element is the function delete of the file p… |
| 2026-12-14 20:18:47 | [CVE-2026-151246](https://nvd.nist.gov/vuln/detail/CVE-2026-151246) | Low | 2.1 | A security flaw has been discovered in razorpay razorpay-prestashop up to 2.5.9. This impacts the function RazorpayVali… |
| 2026-12-14 20:18:47 | [CVE-2026-151658](https://nvd.nist.gov/vuln/detail/CVE-2026-151658) | Medium | 4.7 | A flaw was found in rsyslog. A local user with write access to a monitored directory can cause a Denial of Service (DoS… |
| 2026-12-14 20:18:47 | [CVE-2026-151792](https://nvd.nist.gov/vuln/detail/CVE-2026-151792) | Medium | 5.6 | Improper firmware compatibility validation in certain Solidigm data center SSD products may result in the device becomi… |
| 2026-12-14 20:18:48 | [CVE-2026-151798](https://nvd.nist.gov/vuln/detail/CVE-2026-151798) | Medium | 6.7 | Improper namespace configuration validation in certain Solidigm data center SSD products may allow unsupported namespac… |
| 2026-12-14 20:18:48 | [CVE-2026-79062](https://nvd.nist.gov/vuln/detail/CVE-2026-79062) | Medium | 6.4 | MediaTek MT7613, MT7615, MT7629, MT7915, MT7916, MT7981, MT7986, MT7990, MT7992, and MT7996 devices have a heap-based b… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
