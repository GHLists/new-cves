# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 04:20 UTC

New CVEs published between 2026-12-31 03:20 UTC and 2026-12-31 04:20 UTC.

[Full CSV](data/new-cves-2026-12-31T04-20-17-453084Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-31 04:18:03 | [CVE-2026-162624](https://nvd.nist.gov/vuln/detail/CVE-2026-162624) | Low | 2.1 | A vulnerability was detected in vgmstream r2117/r2168. This impacts the function init_vgmstream_dic1 of the file src/me… |
| 2026-12-31 04:18:03 | [CVE-2026-162625](https://nvd.nist.gov/vuln/detail/CVE-2026-162625) | Low | 2.1 | A flaw has been found in vgmstream r2117/r2168. Affected is the function setup_adx_keytest of the file src/meta/adx.c o… |
| 2026-12-31 04:18:03 | [CVE-2026-162910](https://nvd.nist.gov/vuln/detail/CVE-2026-162910) | Critical | 9.4 | MikoPBX 2026.1.223 before 2026.12.32 contains a stored cross-site scripting vulnerability that allows attackers with SI… |
| 2026-12-31 04:18:03 | [CVE-2026-162623](https://nvd.nist.gov/vuln/detail/CVE-2026-162623) | Low | 2.1 | A security vulnerability has been detected in vgmstream r2117. This affects the function init_vgmstream_ghs of the file… |
| 2026-12-31 04:18:04 | [CVE-2026-162911](https://nvd.nist.gov/vuln/detail/CVE-2026-162911) | Critical | 9.3 | MikoPBX 2021.1.54 before 2026.12.32 contains a dialplan injection vulnerability that allows unauthenticated attackers t… |
| 2026-12-31 04:18:04 | [CVE-2026-162913](https://nvd.nist.gov/vuln/detail/CVE-2026-162913) | High | 7.4 | PoDoFo before 1.1.3 has an integer overflow in PdfImage::getBufferSize() in src/podofo/main/PdfImage.cpp. The function… |
| 2026-12-31 04:18:04 | [CVE-2026-162914](https://nvd.nist.gov/vuln/detail/CVE-2026-162914) | Medium | 5.6 | The json gem before 2.19.7 for Ruby allows the input string passed to JSON.parse to be mutated while the native parser… |
| 2026-12-31 04:18:04 | [CVE-2026-162915](https://nvd.nist.gov/vuln/detail/CVE-2026-162915) | Medium | 5.6 | The json gem before 2.19.7 for Ruby misses Ruby garbage collector write barriers when duplicating JSON::State objects.… |
| 2026-12-31 04:18:04 | [CVE-2026-52351](https://nvd.nist.gov/vuln/detail/CVE-2026-52351) | Critical | 9.3 | ILIAS before 9.20, 10 before 10.8 and 11 before 11.1 allows SQL injection in the MyStaff lists. ilTable2GUI::determineO… |
| 2026-12-31 04:18:04 | [CVE-2026-52352](https://nvd.nist.gov/vuln/detail/CVE-2026-52352) | High | 8.7 | Casdoor before 3.128.0 serves files uploaded through POST /api/upload-resource from the public /files static path witho… |
| 2026-12-31 04:18:05 | [CVE-2027-21409](https://nvd.nist.gov/vuln/detail/CVE-2027-21409) | High | 8.7 | CyberPanel before 3.0.9 contains an OS command injection vulnerability in submitDomainCreation() that allows authentica… |
| 2026-12-31 04:18:05 | [CVE-2027-21410](https://nvd.nist.gov/vuln/detail/CVE-2027-21410) | High | 8.7 | CyberPanel before 3.0.9 contains an OS command injection vulnerability in submitWebsiteCreation() that allows authentic… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
