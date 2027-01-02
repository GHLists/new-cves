# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-02 02:20 UTC

New CVEs published between 2027-01-02 01:18 UTC and 2027-01-02 02:20 UTC.

[Full CSV](data/new-cves-2027-01-02T02-20-28-93365Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-02 02:19:16 | [CVE-2026-52059](https://nvd.nist.gov/vuln/detail/CVE-2026-52059) | Low | 3.7 | Cesanta Mongoose before 7.22 has incomplete RSA-PSS signature verification in the builtin TLS stack. The mg_tls_client_… |
| 2027-01-02 02:19:16 | [CVE-2026-52060](https://nvd.nist.gov/vuln/detail/CVE-2026-52060) | Low | 3.7 | Cesanta Mongoose before 7.22 does not check the return value of mg_der_next() when parsing TLS certificate validity fie… |
| 2027-01-02 02:19:16 | [CVE-2026-52061](https://nvd.nist.gov/vuln/detail/CVE-2026-52061) | Low | 3.1 | Cesanta Mongoose before 7.22 does not validate the certificate chain length field against the actual TLS record length… |
| 2027-01-02 02:19:17 | [CVE-2026-52062](https://nvd.nist.gov/vuln/detail/CVE-2026-52062) | Medium | 6.4 | Cesanta Mongoose before 7.22 has an unsigned integer underflow in trim_len() in the builtin TCP/IP stack. The rx_ndp_ra… |
| 2027-01-02 02:19:17 | [CVE-2026-52063](https://nvd.nist.gov/vuln/detail/CVE-2026-52063) | Medium | 5.6 | Cesanta Mongoose before 7.22 has a stack-based buffer overflow in cyw_wifi_connect() and cyw_wifi_ap_start() in the CYW… |
| 2027-01-02 02:19:17 | [CVE-2026-52064](https://nvd.nist.gov/vuln/detail/CVE-2026-52064) | Medium | 5.3 | Cesanta Mongoose before 7.22 uses sequential DNS transaction IDs for concurrent DNS requests. When a DNS request is alr… |
| 2027-01-02 02:19:17 | [CVE-2026-52065](https://nvd.nist.gov/vuln/detail/CVE-2026-52065) | Low | 3.1 | Cesanta Mongoose before 7.22 has an out-of-bounds read in the TLS key_share extension parser in mg_tls_client_recv_hell… |
| 2027-01-02 02:19:17 | [CVE-2026-52066](https://nvd.nist.gov/vuln/detail/CVE-2026-52066) | Low | 2.6 | Cesanta Mongoose before 7.22 validates TLS certificate expiration against a hardcoded 250101000000Z string rather than… |
| 2027-01-02 02:19:17 | [CVE-2026-52067](https://nvd.nist.gov/vuln/detail/CVE-2026-52067) | Medium | 6.1 | Cesanta Mongoose before 7.22 has an unsigned integer underflow in DHCP options parsing when the DHCP server is enabled.… |
| 2027-01-02 02:19:18 | [CVE-2026-52068](https://nvd.nist.gov/vuln/detail/CVE-2026-52068) | Medium | 6.5 | Cesanta Mongoose before 7.22 has an out-of-bounds read in rx_ndp_na() when processing ICMPv6 Neighbor Advertisements. T… |
| 2027-01-02 02:19:18 | [CVE-2026-52069](https://nvd.nist.gov/vuln/detail/CVE-2026-52069) | Medium | 4.8 | Cesanta Mongoose before 7.22 has an integer overflow in rx_dhcp_client() when converting DHCP lease durations to millis… |
| 2027-01-02 02:19:18 | [CVE-2026-52070](https://nvd.nist.gov/vuln/detail/CVE-2026-52070) | Low | 3.1 | Cesanta Mongoose before 7.22 has an insufficient minimum length check in rx_ndp_ns() when processing ICMPv6 Neighbor So… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
