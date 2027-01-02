# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-02 01:18 UTC

New CVEs published between 2027-01-02 00:18 UTC and 2027-01-02 01:18 UTC.

[Full CSV](data/new-cves-2027-01-02T01-18-55-343194Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-02 00:19:14 | [CVE-2025-70291](https://nvd.nist.gov/vuln/detail/CVE-2025-70291) | High | 7.5 | An issue was discovered in Denx U-Boot before 2026.04. An integer overflow and resultant heap-based buffer overflow vul… |
| 2027-01-02 00:19:14 | [CVE-2025-70292](https://nvd.nist.gov/vuln/detail/CVE-2025-70292) | Medium | 6.3 | An issue was discovered in Denx U-Boot before 2026.04. An integer overflow in sqfs_get_tokens_length() allows an attack… |
| 2027-01-02 00:19:15 | [CVE-2026-43923](https://nvd.nist.gov/vuln/detail/CVE-2026-43923) | High | 7.0 | The Hare standard library runtime before 0.26.0.1 on Linux does not ensure that file descriptors 0, 1, and 2 were open… |
| 2027-01-02 01:18:03 | [CVE-2026-52047](https://nvd.nist.gov/vuln/detail/CVE-2026-52047) | Medium | 4.8 | A heap-based buffer overflow in Cesanta Mongoose before 7.22 occurs in w5100_rx() in src/drivers/w5100.c. When the W510… |
| 2027-01-02 01:18:04 | [CVE-2026-52048](https://nvd.nist.gov/vuln/detail/CVE-2026-52048) | Medium | 4.8 | Cesanta Mongoose before 7.22 allows an out-of-bounds read in mg_mqtt_next_prop() in src/mqtt.c when parsing MQTT v5 pro… |
| 2027-01-02 01:18:04 | [CVE-2026-52049](https://nvd.nist.gov/vuln/detail/CVE-2026-52049) | Medium | 5.9 | Cesanta Mongoose before 7.22 uses unbounded alloca() in mg_iotest() for epoll/poll event buffers, sized proportionally… |
| 2027-01-02 01:18:04 | [CVE-2026-52050](https://nvd.nist.gov/vuln/detail/CVE-2026-52050) | Medium | 5.9 | Cesanta Mongoose before 7.22 has a built-in TLS RSA bigint subsystem that sometimes omits a check for allocation failur… |
| 2027-01-02 01:18:04 | [CVE-2026-52051](https://nvd.nist.gov/vuln/detail/CVE-2026-52051) | Medium | 5.3 | Cesanta Mongoose before 7.22 reads cipher suite data at an attacker-controlled offset in mg_tls_server_recv_hello() bef… |
| 2027-01-02 01:18:04 | [CVE-2026-52052](https://nvd.nist.gov/vuln/detail/CVE-2026-52052) | Medium | 5.9 | Cesanta Mongoose before 7.22 has an unsigned integer underflow in mg_tls_parse_cert_der() when processing certificate p… |
| 2027-01-02 01:18:04 | [CVE-2026-52053](https://nvd.nist.gov/vuln/detail/CVE-2026-52053) | Medium | 5.9 | Cesanta Mongoose before 7.22 has an out-of-bounds read in rx_ip6() when parsing IPv6 extension headers. The parsing loo… |
| 2027-01-02 01:18:05 | [CVE-2026-52054](https://nvd.nist.gov/vuln/detail/CVE-2026-52054) | Medium | 5.3 | Cesanta Mongoose before 7.22 has an infinite loop in find_opt() in the PPP implementation. The option parser does not r… |
| 2027-01-02 01:18:05 | [CVE-2026-52055](https://nvd.nist.gov/vuln/detail/CVE-2026-52055) | Medium | 6.5 | Cesanta Mongoose before 7.22 has an integer overflow in mg_der_parse() when validating DER-encoded data lengths. On 32-… |
| 2027-01-02 01:18:05 | [CVE-2026-52056](https://nvd.nist.gov/vuln/detail/CVE-2026-52056) | Medium | 4.8 | Cesanta Mongoose before 7.22 has an off-by-one out-of-bounds read in skip_chunk() when parsing chunked HTTP transfer en… |
| 2027-01-02 01:18:05 | [CVE-2026-52057](https://nvd.nist.gov/vuln/detail/CVE-2026-52057) | High | 7.5 | Cesanta Mongoose before 7.22 has unbounded recursion in mg_der_find_oid() in the builtin TLS stack. The function recurs… |
| 2027-01-02 01:18:05 | [CVE-2026-52058](https://nvd.nist.gov/vuln/detail/CVE-2026-52058) |  |  | Cesanta Mongoose before 7.22 has an out-of-bounds read in mg_der_to_tlv() when parsing long-form DER length fields. The… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
