# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-12 06:20 UTC

New CVEs published between 2026-12-12 05:20 UTC and 2026-12-12 06:20 UTC.

[Full CSV](data/new-cves-2026-12-12T06-20-36-465214Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-12 06:18:53 | [CVE-2026-121384](https://nvd.nist.gov/vuln/detail/CVE-2026-121384) |  |  | The ExpressTechSoftwares Discord Add-on for Paid Memberships Pro WordPress plugin through 2.0.1 does not verify that th… |
| 2026-12-12 06:18:53 | [CVE-2026-121855](https://nvd.nist.gov/vuln/detail/CVE-2026-121855) |  |  | The Tích hợp Thanh Toán Quét Mã QR Code WordPress plugin through 1.0.2 does not authenticate payment notifications on a… |
| 2026-12-12 06:18:53 | [CVE-2026-121856](https://nvd.nist.gov/vuln/detail/CVE-2026-121856) |  |  | The Tích hợp Thanh Toán Quét Mã QR Code WordPress plugin through 1.0.2 does not verify that the requester owns an order… |
| 2026-12-12 06:18:54 | [CVE-2026-125872](https://nvd.nist.gov/vuln/detail/CVE-2026-125872) |  |  | The Quick Quiz WordPress plugin through 1.1 does not have proper authorisation checks on several of its quiz management… |
| 2026-12-12 06:18:54 | [CVE-2026-144398](https://nvd.nist.gov/vuln/detail/CVE-2026-144398) | High | 7.2 | The 워드프레스 결제 심플페이 – 우커머스 결제 플러그인 plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'refund_bank… |
| 2026-12-12 06:18:55 | [CVE-2026-146735](https://nvd.nist.gov/vuln/detail/CVE-2026-146735) | Medium | 5.4 | The WP Photo Album Plus plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'data.comment (JSON f… |
| 2026-12-12 06:18:55 | [CVE-2026-147718](https://nvd.nist.gov/vuln/detail/CVE-2026-147718) | Medium | 6.4 | The WP Photo Album Plus plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wppa-user-desc' para… |
| 2026-12-12 06:18:58 | [CVE-2026-149593](https://nvd.nist.gov/vuln/detail/CVE-2026-149593) | High | 7.5 | The Location Weather – WordPress Weather Forecast, Air Quality & Weather Widget plugin for WordPress is vulnerable to L… |
| 2026-12-12 06:18:59 | [CVE-2026-41435](https://nvd.nist.gov/vuln/detail/CVE-2026-41435) | Medium | 6.5 | A heap buffer overflow was found in QEMU's UEFI variable service. The buffer size checks in GetVariable, GetNextVariabl… |
| 2026-12-12 06:18:59 | [CVE-2026-41436](https://nvd.nist.gov/vuln/detail/CVE-2026-41436) | Low | 3.8 | An out-of-bounds read was found in QEMU's UEFI variable service. The pio_xfer_offset is not revalidated after a buffer… |
| 2026-12-12 06:18:59 | [CVE-2026-41437](https://nvd.nist.gov/vuln/detail/CVE-2026-41437) | Medium | 5.2 | An out-of-bounds read was found in QEMU's UEFI variable service UTF-16 string helpers. The length parameter is in bytes… |
| 2026-12-12 06:18:59 | [CVE-2026-41438](https://nvd.nist.gov/vuln/detail/CVE-2026-41438) | Medium | 5.2 | An integer truncation vulnerability was found in QEMU's UEFI variable service. The variable policy entry size field is… |
| 2026-12-12 06:18:59 | [CVE-2026-41439](https://nvd.nist.gov/vuln/detail/CVE-2026-41439) | Medium | 5.2 | An out-of-bounds read was found in QEMU's UEFI variable service PKCS7 handling. The code accesses data at fixed offsets… |
| 2026-12-12 06:19:00 | [CVE-2026-41440](https://nvd.nist.gov/vuln/detail/CVE-2026-41440) | Low | 3.8 | A misaligned pointer cast was found in QEMU's UEFI variable service authentication path. A pointer from a shared buffer… |
| 2026-12-12 06:19:01 | [CVE-2026-5744](https://nvd.nist.gov/vuln/detail/CVE-2026-5744) | Medium | 6.5 | A heap buffer overflow was found in QEMU's UEFI variable service emulation. When writing back an MM command response vi… |
| 2026-12-12 06:19:01 | [CVE-2026-6425](https://nvd.nist.gov/vuln/detail/CVE-2026-6425) | Medium | 5.6 | A stack buffer overflow was found in QEMU's libvhost-user and libvduse libraries. When an indirect descriptor table cro… |
| 2026-12-12 06:19:01 | [CVE-2026-6502](https://nvd.nist.gov/vuln/detail/CVE-2026-6502) | Medium | 6.5 | A use-after-free vulnerability was found in QEMU's virtio-gpu virgl device. When a guest submits a duplicate resource_i… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
