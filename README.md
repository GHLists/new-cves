# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-31 20:20 UTC

New CVEs published between 2026-12-31 19:20 UTC and 2026-12-31 20:20 UTC.

[Full CSV](data/new-cves-2026-12-31T20-20-08-951697Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-31 20:19:11 | [CVE-2026-109880](https://nvd.nist.gov/vuln/detail/CVE-2026-109880) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in Elementor Elementor Website Builder elementor allows Cross Site Requ… |
| 2026-12-31 20:19:12 | [CVE-2026-130881](https://nvd.nist.gov/vuln/detail/CVE-2026-130881) |  |  | Cpanel::JSON::XS versions from 3.0103 before 4.82 for Perl read outside the incremental buffer when the saved parse pos… |
| 2026-12-31 20:19:12 | [CVE-2026-130882](https://nvd.nist.gov/vuln/detail/CVE-2026-130882) |  |  | Cpanel::JSON::XS versions from 4.13 before 4.82 for Perl write past the output buffer when encoding an integer as JSON_… |
| 2026-12-31 20:19:12 | [CVE-2026-130883](https://nvd.nist.gov/vuln/detail/CVE-2026-130883) |  |  | Cpanel::JSON::XS versions from 4.42 before 4.82 for Perl crash when encoding a reference to a scalar other than 0 or 1… |
| 2026-12-31 20:19:12 | [CVE-2026-131931](https://nvd.nist.gov/vuln/detail/CVE-2026-131931) |  |  | Cpanel::JSON::XS versions before 4.82 for Perl negate the most negative integer when decoding it in decode_num. A negat… |
| 2026-12-31 20:19:12 | [CVE-2026-131932](https://nvd.nist.gov/vuln/detail/CVE-2026-131932) |  |  | Cpanel::JSON::XS versions before 4.82 for Perl leak the arrays and hashes enclosing an object when a filter callback di… |
| 2026-12-31 20:19:12 | [CVE-2026-131933](https://nvd.nist.gov/vuln/detail/CVE-2026-131933) |  |  | Cpanel::JSON::XS versions from 4.20 before 4.81 for Perl leak the copied keys of a tied hash when a value croaks during… |
| 2026-12-31 20:19:12 | [CVE-2026-131934](https://nvd.nist.gov/vuln/detail/CVE-2026-131934) |  |  | Cpanel::JSON::XS versions before 4.82 for Perl leak the partial string when a string longer than 16384 bytes fails to d… |
| 2026-12-31 20:19:12 | [CVE-2026-131936](https://nvd.nist.gov/vuln/detail/CVE-2026-131936) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl allow memory exhaustion by encoding exponent notation as full decimal di… |
| 2026-12-31 20:19:12 | [CVE-2026-131937](https://nvd.nist.gov/vuln/detail/CVE-2026-131937) |  |  | Cpanel::JSON::XS versions before 4.82 for Perl stop returning values and buffer all further input after a NUL byte in i… |
| 2026-12-31 20:19:13 | [CVE-2026-134876](https://nvd.nist.gov/vuln/detail/CVE-2026-134876) |  |  | Cpanel::JSON::XS versions from 3.0222 before 4.83 for Perl leak a scalar on every decode of input that starts with a UT… |
| 2026-12-31 20:19:13 | [CVE-2026-134877](https://nvd.nist.gov/vuln/detail/CVE-2026-134877) |  |  | Cpanel::JSON::XS versions from 3.0103 before 4.83 for Perl leak the arrays and hashes enclosing a tagged value when its… |
| 2026-12-31 20:19:13 | [CVE-2026-134878](https://nvd.nist.gov/vuln/detail/CVE-2026-134878) |  |  | Cpanel::JSON::XS versions before 4.83 for Perl leak the key of every enclosing object member when a filter callback or… |
| 2026-12-31 20:19:13 | [CVE-2026-134879](https://nvd.nist.gov/vuln/detail/CVE-2026-134879) |  |  | Cpanel::JSON::XS versions from 4.80 before 4.83 for Perl leak a string copy or an overloaded object when a stringified… |
| 2026-12-31 20:19:13 | [CVE-2026-162945](https://nvd.nist.gov/vuln/detail/CVE-2026-162945) | Medium | 5.5 | A vulnerability was determined in D-Link DIR-868L 2.05WWB02. Affected is an unknown function of the component HNAP1 SOA… |
| 2026-12-31 20:19:13 | [CVE-2026-162946](https://nvd.nist.gov/vuln/detail/CVE-2026-162946) | Medium | 5.5 | A vulnerability was identified in radzevich ffmpeg_mcp up to 461f97a1bca52f5c0805e3ca5df7ddb0e3d5dc2a. Affected by this… |
| 2026-12-31 20:19:14 | [CVE-2026-162947](https://nvd.nist.gov/vuln/detail/CVE-2026-162947) | Medium | 5.5 | A security flaw has been discovered in SourceCodester Patients Waiting Area Queue Management System 1.0. Affected by th… |
| 2026-12-31 20:19:14 | [CVE-2026-163595](https://nvd.nist.gov/vuln/detail/CVE-2026-163595) |  |  | Cpanel::JSON::XS versions from 4.43 before 4.44 for Perl hang and read out of bounds when sorting non-ASCII Latin-1 key… |
| 2026-12-31 20:19:14 | [CVE-2026-163596](https://nvd.nist.gov/vuln/detail/CVE-2026-163596) |  |  | Cpanel::JSON::XS versions from 4.80 before 4.84 for Perl accept a hash or array for a field declared Str in decode_and_… |
| 2026-12-31 20:19:14 | [CVE-2026-163597](https://nvd.nist.gov/vuln/detail/CVE-2026-163597) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl return two values in list context when decoding input with a UTF-16 or U… |
| 2026-12-31 20:19:14 | [CVE-2026-163598](https://nvd.nist.gov/vuln/detail/CVE-2026-163598) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl release attacker-chosen pointers from a forged object in DESTROY. A Cpan… |
| 2026-12-31 20:19:14 | [CVE-2026-163599](https://nvd.nist.gov/vuln/detail/CVE-2026-163599) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl allow memory exhaustion by copying keys on every sort comparison during… |
| 2026-12-31 20:19:14 | [CVE-2026-163600](https://nvd.nist.gov/vuln/detail/CVE-2026-163600) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl leak the tag of a tagged value when decoding its value dies in decode_ta… |
| 2026-12-31 20:19:15 | [CVE-2026-163601](https://nvd.nist.gov/vuln/detail/CVE-2026-163601) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl leave a decoder in utf8 mode after a document with a byte order mark fai… |
| 2026-12-31 20:19:15 | [CVE-2026-163602](https://nvd.nist.gov/vuln/detail/CVE-2026-163602) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl free a buffer twice when appending to incremental text shared with a cop… |
| 2026-12-31 20:19:15 | [CVE-2026-163621](https://nvd.nist.gov/vuln/detail/CVE-2026-163621) |  |  | Cpanel::JSON::XS versions from 3.0206 before 3.0223 for Perl execute text from a JSON document as Perl code under allow… |
| 2026-12-31 20:19:15 | [CVE-2026-163622](https://nvd.nist.gov/vuln/detail/CVE-2026-163622) |  |  | Cpanel::JSON::XS versions before 4.84 for Perl produce malformed UTF-8 from a string mixing byte escapes with non-ASCII… |
| 2026-12-31 20:19:15 | [CVE-2026-163661](https://nvd.nist.gov/vuln/detail/CVE-2026-163661) | High | 8.5 | HDF4 through 4.4.0 contains a stack-based buffer overflow in nssdc_read_cdf() in mfhdf/src/nssdc.c, which reads each CD… |
| 2026-12-31 20:19:15 | [CVE-2026-163662](https://nvd.nist.gov/vuln/detail/CVE-2026-163662) | High | 8.5 | HDF4 through 4.4.0 contains a heap-based buffer overflow in nssdc_read_cdf() in mfhdf/src/nssdc.c, which uses the entry… |
| 2026-12-31 20:19:15 | [CVE-2026-163663](https://nvd.nist.gov/vuln/detail/CVE-2026-163663) | High | 8.5 | HDF4 through 4.4.0 contains a stack-based buffer overflow in GRIget_image_list() in hdf/src/mfgr.c, which reads image d… |
| 2026-12-31 20:19:15 | [CVE-2026-163664](https://nvd.nist.gov/vuln/detail/CVE-2026-163664) | High | 8.5 | HDF4 through 4.4.0 contains an integer overflow in the hdfimport tool in mfhdf/hdfimport/hdfimport.c, which multiplies… |
| 2026-12-31 20:19:15 | [CVE-2026-163665](https://nvd.nist.gov/vuln/detail/CVE-2026-163665) | High | 8.5 | HDF4 through 4.4.0 contains a heap-based buffer overflow in gscale() in mfhdf/hdfimport/hdfimport.c, which reads dimens… |
| 2026-12-31 20:19:16 | [CVE-2026-163672](https://nvd.nist.gov/vuln/detail/CVE-2026-163672) | Critical | 9.8 | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in eanygo SadernT. T… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
