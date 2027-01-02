# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-02 03:22 UTC

New CVEs published between 2027-01-02 02:20 UTC and 2027-01-02 03:22 UTC.

[Full CSV](data/new-cves-2027-01-02T03-22-32-98906Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-02 03:18:31 | [CVE-2026-52071](https://nvd.nist.gov/vuln/detail/CVE-2026-52071) | Medium | 5.9 | Cesanta Mongoose before 7.22 has an out-of-bounds read in mg_tls_verify_cert_signature() when processing ECDSA signatur… |
| 2027-01-02 03:18:31 | [CVE-2026-52072](https://nvd.nist.gov/vuln/detail/CVE-2026-52072) | Low | 3.1 | Cesanta Mongoose before 7.22 has insufficient length validation in mg_tls_client_recv_hello() in the builtin TLS client… |
| 2027-01-02 03:18:32 | [CVE-2026-52073](https://nvd.nist.gov/vuln/detail/CVE-2026-52073) | Low | 3.1 | Cesanta Mongoose before 7.22 uses an attacker-controlled length field from IPCP packets without validation in ppp_handl… |
| 2027-01-02 03:18:32 | [CVE-2026-52074](https://nvd.nist.gov/vuln/detail/CVE-2026-52074) | High | 7.7 | Cesanta Mongoose before 7.22 has an out-of-bounds write in cyw_sdio_poll() in the CYW Wi-Fi SDIO driver. The SDIO trans… |
| 2027-01-02 03:18:32 | [CVE-2026-52075](https://nvd.nist.gov/vuln/detail/CVE-2026-52075) | Medium | 4.8 | Cesanta Mongoose before 7.22 silently degrades TLS entropy when the cryptographic RNG is unavailable. The mg_mbed_rng()… |
| 2027-01-02 03:18:32 | [CVE-2026-52076](https://nvd.nist.gov/vuln/detail/CVE-2026-52076) | High | 7.0 | Cesanta Mongoose before 7.22 has an out-of-bounds write in cyw_spi_tx() in the CYW Wi-Fi SPI driver. The alignment padd… |
| 2027-01-02 03:18:32 | [CVE-2026-52077](https://nvd.nist.gov/vuln/detail/CVE-2026-52077) | Low | 2.6 | Cesanta Mongoose before 7.22 has an out-of-bounds read in cyw_handle_scan_result() when parsing Wi-Fi Information Eleme… |
| 2027-01-02 03:18:33 | [CVE-2026-52078](https://nvd.nist.gov/vuln/detail/CVE-2026-52078) | Low | 3.1 | Cesanta Mongoose before 7.22 has a stack-based buffer overflow in the Windows implementation of opendir() in fs_posix.c… |
| 2027-01-02 03:18:33 | [CVE-2026-52079](https://nvd.nist.gov/vuln/detail/CVE-2026-52079) | Medium | 5.3 | Cesanta Mongoose before 7.22 has an RX descriptor handling flaw in the RW612 ENET driver. ENET_IRQHandler() does not re… |
| 2027-01-02 03:18:33 | [CVE-2026-52346](https://nvd.nist.gov/vuln/detail/CVE-2026-52346) |  |  | An out-of-bounds read vulnerability exists in MikroTik RouterOS before 7.21.4 and 7.22.x before 7.22.2. It occurs in th… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
